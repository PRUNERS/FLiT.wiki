## Digging into the results

In order to make any sense out of this data and put it to use for us, we need to be able
to classify the behavior of the compilers and hardware the tests are running on.  To do this,
we can group test results into equivalence classes.  In this case, an equivalence class will
simply be a group of test results that have the same score.

### About the organization of the tests

Here are the components of the tests:

* The actual test suite, that consists of 8 different tests:
** DoHariGSBasic -- an implementation of the Gram-Schmidt algorithm
** DoHariGSImproved -- a less naive implementation of Gram-Schmidt
** DoMatrixMultSanity -- a simple arbitrary matrix multiplied with an identity
** DoOrthoPerturbTest -- this test, beginning with two known orthogonal vectors,
   incrementally 'fuzzes' one element of vector 'A'
   (at a time), by one ULP,  and checks for orthgonality (score is dot product
   of 
** DoSimpleRotate90 -- this test rotates [1 1 1] PI/2 radians and checks the
   L1 and LInf distances from expected
** DoSkewSymCPRotationTest -- takes two random 3d vectors and attempts to align them
   using 'skew symmetric cross product' rotation -- the scores are the L1 and LInf
   distances from the product and the expected
   
** RotateAndUnrotate -- this tests takes a random 3d vector, rotates PI radians,
   rotates again -PI radians, and generates scores from L1 and LInf distance from
   starting vector
** RotateFullCircle -- this test interatively rotates a random 3d vector
   by 2*Pi/n, n rotations and scores by the L1 and LInf distances from
   the starting vector


### Identifying equivalence classes

An obvious starting point for identifying discrepancies in floating point results
in the test set is to count the equivalence classes (or the number of different
scores per test).  We can start by looking at 
this list, and from there we'll choose a test to dig into further.

We made the decision that the first thing we'd explore would be the differences between compilers,
so we'll begin by looking at the variability on a single host.  For this, we'll choose the host 
'kingspeak1':

```
qfp=# select count(distinct score0), name from tests where host = 
      'kingspeak1' and run = (select max(index) from runs) group by 
       name order by name;

 count |          name           
-------+-------------------------
     5 | DoHariGSBasic
     3 | DoHariGSImproved
     1 | DoMatrixMultSanity
    16 | DoOrthoPerturbTest
     3 | DoSimpleRotate90
    18 | DoSkewSymCPRotationTest
     8 | RotateAndUnrotate
    23 | RotateFullCircle
(8 rows)
```

We're seeing the most variability in 'RotateFullCircle' (before I corrected an error in my reduction routine, which was truncating floating point vectors to integers! -- this is a long story, but it comes down to that ''std::inner_product'' was inferring the type from the second parameter, which is the initial value -- anyway, was 'DoOrthoPerturbTest').  However, we're going to stick with 'DoOrthoPerturbTest' because it doesn't have the complication of relying on transcendental functions, so it should be fairly simple to see where the difference is occuring in the compiler generated code.

### DoOrthoPerturbTest

BTW, 'score0' is the floating point hexadecimal representation of the first test score,
  which is either L1 distance from the correct answer or the dot product (where the
  test is comparing orthogonality).  Also, there is a 'score0d' which is the
  result of the score0 to decimal (as performed by std::cout).  Anyway, this means
  that a perfect score is 0.

Also, a note on the analysis of the compiler output: the variability in this test should
primarily be caused by the dot product that is used after each vector 'fuzzing' operation.
We'll focus on that when analyzing the disassembly of this test.

```
qfp=#  select count(score0) as c, score0, trunc(score0d, 25) as d
       from tests where name = 'DoOrthoPerturbTest' and host =
       'kingspeak1' and run = (select max(index) from runs) group
       by score0, d order by d;
       
 c  |        score0        |              d               
----+----------------------+------------------------------
 57 | 3fce8018000000000000 |  0.0000000000000017776578820
 29 | 3fd98018000000000000 |  0.0000000000036406433423508
 85 | 3fdb845a4c0000000000 |  0.0000000000150467624471239
 29 | 3fdb846b604000000000 |  0.0000000000150543470918418
 57 | 3fdb8476db4000000000 |  0.0000000000150594454441377
 28 | 3fe3dfa6ba0000000000 |  0.0000000065091088075064362
 28 | 3fe5a464468000000000 |  0.0000000191377127478631336
 28 | 3fe5b64a768000000000 |  0.0000000212214503747532035
 28 | 3fe5cede868000000000 |  0.0000000240827491282402661
 58 | 3fe6845a4c0000000000 |  0.0000000308157694917099433
 29 | 3fe68476db4000000000 |  0.0000000308417442695940735
 56 | 3ff68018000000000000 |  0.0019545555114746093750000
  1 | 4001a9949d0000000000 |  5.2993912696838378906250000
 29 | 40028045e68000000000 |  8.0170655250549316406250000
 85 | 4003845a4c0000000000 | 16.5440902709960937500000000
 57 | 40038476db4000000000 | 16.5580353736877441406250000
(16 rows)
```
So we have 16 different scores.  The goal is to characterize the different results
that are obtained by the different compilers and flags.  It is interesting that
accuracy really drops off at c=1 (an absolute error of ~5.3 vs best score of 1.777
x 10^-15).

Let's go through and attempt to characterize these results, by first examining
which parameters are set for each one (which consist of precision, sort, compiler
and compiler flag).  We'll go through the list, from most accurate to least
accurate.


##### 3fce8018000000000000
```
qfp=# select compiler, switches, sort, precision from tests where
      score0='3fce8018000000000000' and host = 'kingspeak1' and name
      = 'DoOrthoPerturbTest' and run = (select max(index) from runs)
      order by compiler, switches;

        compiler         |          switches           | sort | precision 
-------------------------+-----------------------------+------+-----------
 "g++"                   |                             | gt   | e
 "g++"                   |                             | gt   | e
 "g++"                   | -fassociative-math          | gt   | e
 "g++"                   | -fcx-fortran-rules          | gt   | e
 "g++"                   | -fcx-limited-range          | gt   | e
 "g++"                   | -fexcess-precision=fast     | gt   | e
 "g++"                   | -ffast-math                 | gt   | e
 "g++"                   | -ffinite-math-only          | gt   | e
 "g++"                   | -ffloat-store               | gt   | e
 "g++"                   | -ffp-contract=on            | gt   | e
 "g++"                   | -fmerge-all-constants       | gt   | e
 "g++"                   | -fno-trapping-math          | gt   | e
 "g++"                   | -freciprocal-math           | gt   | e
 "g++"                   | -frounding-math             | gt   | e
 "g++"                   | -fsignaling-nans            | gt   | e
 "g++"                   | -funsafe-math-optimizations | gt   | e
 "g++"                   | -mavx                       | gt   | e
 "g++"                   | -mfpmath=sse -mtune=native  | gt   | e
 "g++"                   | -O0                         | gt   | e
 "g++"                   | -O1                         | gt   | e
 "g++"                   | -O2                         | gt   | e
 "g++"                   | -O3                         | gt   | e
 "icpc -mlong-double-80" |                             | gt   | e
 "icpc -mlong-double-80" |                             | gt   | e
 "icpc -mlong-double-80" | -fassociative-math          | gt   | e
 "icpc -mlong-double-80" | -fcx-fortran-rules          | gt   | e
 "icpc -mlong-double-80" | -fcx-limited-range          | gt   | e
 "icpc -mlong-double-80" | -fexcess-precision=fast     | gt   | e
 "icpc -mlong-double-80" | -fexcess-precision=standard | gt   | e
 "icpc -mlong-double-80" | -ffast-math                 | gt   | e
 "icpc -mlong-double-80" | -ffinite-math-only          | gt   | e
 "icpc -mlong-double-80" | -ffloat-store               | gt   | e
 "icpc -mlong-double-80" | -ffp-contract=on            | gt   | e
 "icpc -mlong-double-80" | -fma                        | gt   | e
 "icpc -mlong-double-80" | -fmerge-all-constants       | gt   | e
 "icpc -mlong-double-80" | -fno-trapping-math          | gt   | e
 "icpc -mlong-double-80" | -fp-model=extended          | gt   | e
 "icpc -mlong-double-80" | -fp-model=precise           | gt   | e
 "icpc -mlong-double-80" | -fp-model=strict            | gt   | e
 "icpc -mlong-double-80" | -fp-port                    | gt   | e
 "icpc -mlong-double-80" | -fp-trap=common             | gt   | e
 "icpc -mlong-double-80" | -freciprocal-math           | gt   | e
 "icpc -mlong-double-80" | -frounding-math             | gt   | e
 "icpc -mlong-double-80" | -fsignaling-nans            | gt   | e
 "icpc -mlong-double-80" | -ftz                        | gt   | e
 "icpc -mlong-double-80" | -funsafe-math-optimizations | gt   | e
 "icpc -mlong-double-80" | -mavx                       | gt   | e
 "icpc -mlong-double-80" | -mfpmath=sse -mtune=native  | gt   | e
 "icpc -mlong-double-80" | -mp1                        | gt   | e
 "icpc -mlong-double-80" | -no-fma                     | gt   | e
 "icpc -mlong-double-80" | -no-ftz                     | gt   | e
 "icpc -mlong-double-80" | -no-prec-div                | gt   | e
 "icpc -mlong-double-80" | -O0                         | gt   | e
 "icpc -mlong-double-80" | -O1                         | gt   | e
 "icpc -mlong-double-80" | -O2                         | gt   | e
 "icpc -mlong-double-80" | -O3                         | gt   | e
 "icpc -mlong-double-80" | -prec-div                   | gt   | e
(57 rows)
```

So it's no surprise that the most accurate equivalence class is all extended (long double, the most accurate) precision, and
that the reduction sort is 'gt' (such that the smaller values are accumulated first, avoiding some 'loss of significance' [or loss of information when
adding or subtracting values with different magnitudes]).  This would
affect the test of orthogonality.

It turns out that the the flags had no effect on this test with 'gt' sort and 'e'
precision, as confirmed by this query:

```
qfp=# select count(*)  from tests where sort='gt' and
      precision = 'e' and host = 'kingspeak1' and name
      = 'DoOrthoPerturbTest' and run = (select max(index)
      from runs);
      
 count 
-------
    57
```

This shows that compiler and switches didn't affect the results for this eq class.

* Let's take a quick look at the dot product assembly for one of each of the compilers:
** Intel
```
```
** GCC
```
```

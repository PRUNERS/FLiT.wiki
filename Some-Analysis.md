## Digging into the results

In order to make any sense out of this data and put it to use for us, we need to be able
to classify the behavior of the compilers and hardware the tests are running on.  To do this,
we can group test results into equivalence classes.

### Identifying equivalence classes

An obvious starting point for identifying discrepancies in floating point results in the test set is to
count the equivalence classes (or the number of different scores per test).  We can start by looking at 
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

Obviously, we're seeing the most variability in 'DoSkewSymCPRotationTest' (before I corrected an error in my reduction routine, which was truncating floating point vectors to integers! -- this is a long story, but it comes down to that ''std::inner_product'' was inferring the type from the second parameter, which is the initial value -- anyway, was 'DoOrthoPerturbTest').  However, we're going to stick with 'DoOrthoPerturbTest' because it doesn't have the complication of relying on transcendental functions, so it should be fairly simple to see where the difference is occuring in the compiler generated code.

```
qfp=# select count(score0) as c, score0 from tests where name = 
      'DoOrthoPerturbTest' and host = 'kingspeak1' and run = 
       (select max(index) from runs) group by score0 order by c;

 c  |        score0        
----+----------------------
  1 | 4001a9949d0000000000
 28 | 3fe3dfa6ba0000000000
 28 | 3fe5cede868000000000
 28 | 3fe5a464468000000000
 28 | 3fe5b64a768000000000
 29 | 3fd98018000000000000
 29 | 3fdb846b604000000000
 29 | 40028045e68000000000
 29 | 3fe68476db4000000000
 56 | 3ff68018000000000000
 57 | 3fce8018000000000000
 57 | 40038476db4000000000
 57 | 3fdb8476db4000000000
 58 | 3fe6845a4c0000000000
 85 | 4003845a4c0000000000
 85 | 3fdb845a4c0000000000
(16 rows)

```
So one approach to find differences is to search for tests having the same score0 as the first one (one of the outliers), along with precision and sort, but with a different compiler (we're just grabbing the first of
each different compiler):

```
qfp=# select DISTINCT ON(t0.compiler) t0.compiler, t0.switches, t0.sort, t0.precision 
      from tests t0, tests t1 where t1.score0 = '3fe999e9010800000000' and t0.name = 
      'DoOrthoPerturbTest' and t1.name = 'DoOrthoPerturbTest' and t0.compiler != 
      t1.compiler and t0.sort = t1.sort and t0.precision = t1.precision;

 compiler  |     switches      | sort | precision
-----------+-------------------+------+-----------
 "clang++" | -mavx             | bi   | d
 "g++"     | -fsignaling-nans  | bi   | d
(2 rows)
```
. . . and the details of the top we chose to compare to:
```
qfp=# select compiler, switches, precision, sort from tests where score0 = '3fe999e9010800000000' 
      and name = 'DoOrthoPerturbTest' and host = 'kingspeak1' and run = 
      (select max(index) from runs);

        compiler         |      switches      | precision | sort
-------------------------+--------------------+-----------+------
 "icpc -mlong-double-80" | -fp-model=extended | d         | bi
(1 row)
```

Now we have an example of a test on a given host that gives different results between compilers,
using the same precision and sort parameters.

Actually, it turns out that g++ '-O0' gives a different result.  Let's examine the verbose output
of the tests to determine where the differences in calculation are (they're probably in 
the dot product)

[icpc]
```
...
next dimension . . .
a[9] = 512 perp: 1
a[9] = 512.0000000000001136868377216160297393798828125 perp: 0
a[9] = 512.000000000000227373675443232059478759765625 perp: 0
a[9] = 512.0000000000003410605131648480892181396484375 perp: 0
a[9] = 512.00000000000045474735088646411895751953125 perp: 0
a[9] = 512.0000000000005684341886080801486968994140625 perp: 0
a[9] = 512.000000000000682121026329696178436279296875 perp: 0
a[9] = 512.0000000000007958078640513122081756591796875 perp: 0
a[9] = 512.0000000000009094947017729282379150390625 perp: 0
```
. . . and GCC:
```
a[9] = 512 perp: 1
a[9] = 512.0000000000001136868377216160297393798828125 perp: 1
a[9] = 512.000000000000227373675443232059478759765625 perp: 1
a[9] = 512.0000000000003410605131648480892181396484375 perp: 1
a[9] = 512.00000000000045474735088646411895751953125 perp: 1
a[9] = 512.0000000000005684341886080801486968994140625 perp: 1
a[9] = 512.000000000000682121026329696178436279296875 perp: 1
a[9] = 512.0000000000007958078640513122081756591796875 perp: 1
a[9] = 512.0000000000009094947017729282379150390625 perp: 1
```

Interesting -- this shows that, despite having (what appear to be) the same values for the perturbed
element in the vector, the dot product is coming up '0' in in the Intel version of the code.  Perhaps 
a good next step would be to examine the hexadecimal value of the dot product result . . .

After refining the code, here's the verbose output:

[ICPC]
```
a[9] = 512.0000000000001136868377216160297393798828125 perp: 0 dot prod: 3ff0000000000000
a[9] = 512.000000000000227373675443232059478759765625 perp: 0 dot prod: 3ff0000000000000
a[9] = 512.0000000000003410605131648480892181396484375 perp: 0 dot prod: 3ff0000000000000
a[9] = 512.00000000000045474735088646411895751953125 perp: 0 dot prod: 3ff0000000000000
a[9] = 512.0000000000005684341886080801486968994140625 perp: 0 dot prod: 3ff0000000000000
a[9] = 512.000000000000682121026329696178436279296875 perp: 0 dot prod: 3ff0000000000000
a[9] = 512.0000000000007958078640513122081756591796875 perp: 0 dot prod: 3ff0000000000000
a[9] = 512.0000000000009094947017729282379150390625 perp: 0 dot prod: 3ff0000000000000
```

[g++]
```
a[9] = 512.0000000000001136868377216160297393798828125 perp: 1 dot prod: 0
a[9] = 512.000000000000227373675443232059478759765625 perp: 1 dot prod: 0
a[9] = 512.0000000000003410605131648480892181396484375 perp: 1 dot prod: 0
a[9] = 512.00000000000045474735088646411895751953125 perp: 1 dot prod: 0
a[9] = 512.0000000000005684341886080801486968994140625 perp: 1 dot prod: 0
a[9] = 512.000000000000682121026329696178436279296875 perp: 1 dot prod: 0
a[9] = 512.0000000000007958078640513122081756591796875 perp: 1 dot prod: 0
a[9] = 512.0000000000009094947017729282379150390625 perp: 1 dot prod: 0
```

Borrowing into the assembly, let's look at std::inner_product for each:

[icpc]
```
 <int std::inner_product<__gnu_cxx::__normal_iterator<double const*, 
 std::vector<double, std::allocator<double> > >, __gnu_cxx::__normal_iterator
 <double const*, std::vector<double, std::allocator<double> > >, int>
 (__gnu_cxx::__normal_iterator<double const*, std::vector<double, 
 std::allocator<double> > >, __gnu_cxx::__normal_iterator<double const*, 
 std::vector<double, std::allocator<double> > >, __gnu_cxx::__normal_iterator
 <double const*, std::vector<double, std::allocator<double> > >, int)>:
```

[g++]
```
 <int std::inner_product<__gnu_cxx::__normal_iterator<double const*, std::vector
 <double, std::allocator<double> > >, __gnu_cxx::__normal_iterator
 <double const*, std::vector<double, std::allocator<double> > >, int>
 (__gnu_cxx::__normal_iterator<double const*, std::vector<double, 
 std::allocator<double> >>,__gnu_cxx::__normal_iterator<double const*, 
 std::vector<double, std::allocator<double> > >, __gnu_cxx::__normal_iterator
 <double const*, std::vector<double, std::allocator<double> > >, int)>:

Current state of analysis:  I found a mistake in my test code!  It turns out that, in this case, using the 'bi' sort (which really means that it's using std::inner_product for the dot product, with the default comparisons and summation function), the type is deduced (for std::inner_product) by one parameter (where I didn't supply explicit template parameters):  
```
template <class InputIterator1, class InputIterator2, class T>
   T inner_product (InputIterator1 first1, InputIterator1 last1,
                    InputIterator2 first2, T init);
```
Which is 'init'.  I am calling it like so:
```
 sum = std::inner_product(data.begin(), data.end(), rhs.data.begin(), 0);
```
So it is performing an inner product, casting to int (32 bit)!  I should know that the return type has nothing to do with template type inference, and apparently there is no checking of type of the iterators.  The score we're accumulating is the result of truncation (well, rounding, according to Intel 64-ia-32-architectures-software-developer-manual-325462.pdf)

Now I'll rerun with the correct cast: ...data.begin(), (T)0.0);  ['T' is my template variable]

We'll see what difference this makes . . .

Redoing the first query, how do they compare?

```
qfp=# select count(distinct score0), name from tests where host = 'kingspeak2'                                                                                           and run = (select max(index) from runs) group by name order by name;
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
This brought the number of equivalence classes in 'DoOrthoPerturbTest' down to 16 from 20.

```
qfp=# select count(score0) as c, score0 from tests where name = 'DoOrthoPerturbTest' and host = 'kingspeak2' and run = (select max(index) from runs) group by score0 order by c;
 c  |        score0        
----+----------------------
  1 | 4001a9949d0000000000
 28 | 3fe3dfa6ba0000000000
 28 | 3fe5cede868000000000
 28 | 3fe5a464468000000000
 28 | 3fe5b64a768000000000
 29 | 3fd98018000000000000
 29 | 3fdb846b604000000000
 29 | 40028045e68000000000
 29 | 3fe68476db4000000000
 56 | 3ff68018000000000000
 57 | 3fce8018000000000000
 57 | 40038476db4000000000
 57 | 3fdb8476db4000000000
 58 | 3fe6845a4c0000000000
 85 | 4003845a4c0000000000
 85 | 3fdb845a4c0000000000
(16 rows)
```

## Digging into the results
### Identifying equivalence classes

An obvious starting point for identifying discrepancies in floating point results in the test set is to
count the equivalence classes (or the number of different scores per test).  We can start by looking at 
this list, and from there we'll choose a test to dig into further.

We made the decision that the first thing we'd explore would be the differences between compilers,
so we'll begin by looking at the variability on a single host.  For this, we'll choose the host 
'kingspeak1':

```
qfp=# select count(distinct score0), name from tests where host = 'kingspeak1' 
      and run = (select max(index) from runs) group by name order by name;

 count |          name
-------+-------------------------
     5 | DoHariGSBasic
     3 | DoHariGSImproved
     1 | DoMatrixMultSanity
    20 | DoOrthoPerturbTest
     3 | DoSimpleRotate90
    18 | DoSkewSymCPRotationTest
     8 | RotateAndUnrotate
    23 | RotateFullCircle
(8 rows)
```

Obviously, we're seeing the most variability in 'DoOrthoPerturbTest'.  So let's dig into this
further and see the number of tests under each equivalence class for this test (and same host):

```
qfp=# select count(score0) as c, score0 from tests where name = 'DoOrthoPerturbTest' and host = 'kingspeak1' and run = (select max(index) from runs) group by score0 order by c;                                                                ;
 c  |        score0
----+----------------------
  1 | 3fe999e9010800000000
  1 | 4001a9949d0000000000
  1 | 4002f544608000000000
  1 | 40028045e68000000000
 24 | 4002f551808000000000
 28 | 3fe5b64a768000000000
 28 | 3fe3dfa6ba0000000000
 28 | 3fe5a464468000000000
 29 | 3fd98018000000000000
 29 | 3fe68476db4000000000
 29 | 3fe6845a4c0000000000
 32 | 4002ebc8b88000000000
 56 | 3ff68018000000000000
 56 | 4003845a4c0000000000
 56 | 3fe999e9d30800000000
 57 | 3fce8018000000000000
 57 | 3fdb845a4c0000000000
 57 | 3fdb8476db4000000000
 57 | 40038476db4000000000
 57 | 3fde99e9d30800000000
(20 rows)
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
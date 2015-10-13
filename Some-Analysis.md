## Digging into the results
### Identifying equivalence classes

An obvious starting point for identifying discrepancies in floating point results in the test set is to
count the equivalence classes (or the number of different scores per test).  We can start by looking at 
this list, and from there we'll choose a test to dig into further.

We made the decision that the first thing we'd explore would be the differences between compilers,
so we'll begin by looking at the variability on a single host.  For this, we'll choose the host 
'kingspeak1':

```
qfp=# select count(distinct score0), name from tests where host = 'kingspeak1' and run = (select max(index) from runs) group by name order by name;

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

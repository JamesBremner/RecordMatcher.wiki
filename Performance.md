Finds ~6,200,000 pairs in 100,000 records in 45 seconds on a modest laptop.

```
>matcher --rows 100000 -- seed 571 --trans 10000
unit tests passed

Found 6280364 pairs in 100000 records

First 2 pairs found:

7 20 19 18 18
20 6 6 18 18

7 20 19 18 18
15 5 10 18 18

raven::set::cRunWatch code timing profile
Calls           Mean (secs)     Total           Scope
       1        44.0857 44.0857 findPairs
```
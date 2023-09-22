Finds ~3,000,000 pairs in 100,000 records in 110 seconds on a modest laptop.

```
C:\Users\James\code\RecordMatcher\bin>matcher 100000

Found 3000534 pairs in 100000 records

First 2 pairs found:

20 12 20 3 17
20 1 20 15 9

20 12 20 3 17
20 8 20 5 15

raven::set::cRunWatch code timing profile
Calls           Mean (secs)     Total           Scope
       1        109.016 109.016 findPairs
```
For two records to qualify as a matched record pair, they must have 4 cells containing the exact same value in the same two columns.  The values in other columns are irrelevant

Example:


| row | A | B | C | D |
| - | - | - | - | - |
| 0 | 1 | 1 | 1 | 2 |
| 1 | 2 | 1 | 1 | 7 |
| 2 | 3 | 1 | 2 | 9 |
| 3 | 4 | 1 | 3 | 8 |
| 4 | 5 | 2 | 3 | 4 |

Here, rows 0 and 1 have 2 same values in columns B and C. 

Note: In the stackoverflow question ( https://stackoverflow.com/q/77143973/16582 ) these records are called 'duplicates'.  This is confusing because duplicate records are normally expected to have the same, possibly different, values in all columns.  So in this repo, these records are called **pairs**.
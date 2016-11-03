# wheel-timer
## About
This project is an implementation of the famous wheel timer. I will not explain how it is working as it is already documented on google.<BR>
See [here](http://lwn.net/Articles/156329/) for more details.<BR>
## Benchmark
### Specificity
I launch 1 000 000 commands per second during 10 seconds.<BR>
Each command must timeout after 2 seconds.<BR>
### 1st test
Core I7-3770 CPU @3.40CHz<BR>
16GB RAM<BR>
Windows 7 Enterprise<BR>
<BR>
```Result
-------------------------------- SUMMARY (end to end)------------------------------------------------------------
Percentile   run1         run2         run3         run4         run5      % Variation
50:       3154116.61   2214592.51   2214592.51   2214592.51   2113929.22         3.08
90:       4093640.70   2348810.24   2348810.24   2214592.51   2214592.51         3.88
99:       4429185.02   2348810.24   2483027.97   2348810.24   2214592.51         7.48
99.9:     4429185.02   2348810.24   2483027.97   2348810.24   2214592.51         7.48
99.99:    4429185.02   2348810.24   2483027.97   2348810.24   2214592.51         7.48
99.999:   4429185.02   2348810.24   2483027.97   2348810.24   2214592.51         7.48
worst:    4429185.02   2348810.24   2483027.97   2348810.24   2214592.51         7.48
-------------------------------------------------------------------------------------------------------------------
Min: 1998255033
Max: 4299644306
```
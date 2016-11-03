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
#### Study the worst
It is really important to consider the worst. You can't just tell: "Hmm this is a worst so it will never append or just one time".<BR>
No ! You have to understand why you get this value.<BR>
Mine is due to a full GC:
```GC
2016-11-03T17:08:57.941+0100: 6.405: [Full GC (Ergonomics) [PSYoungGen: 10722K->0K(178176K)] [ParOldGen: 271165K->238009K(582144K)] 281888K->238009K(760320K), [Metaspace: 5155K->5155K(1056768K)], 0.9597951 secs] [Times: user=4.85 sys=0.00, real=0.96 secs] 
2016-11-03T17:08:58.901+0100: 7.365: Total time for which application threads were stopped: 1.0283348 seconds
```
So it took 1 second of pause in order to allocate more memory for running.<BR>
So I will add -Xms2g -Xmx2g in order to prevent this full GC.<BR>
```Result
-------------------------------- SUMMARY (end to end)------------------------------------------------------------
Percentile   run1         run2         run3         run4         run5      % Variation
50:       2046820.35   2046820.35   2214592.51   2113929.22   2113929.22         5.18
90:       2214592.51   2214592.51   2214592.51   2214592.51   2214592.51         0.00
99:       2214592.51   2214592.51   2214592.51   2214592.51   2214592.51         0.00
99.9:     2214592.51   2214592.51   2483027.97   2214592.51   2214592.51         7.48
99.99:    2214592.51   2214592.51   2483027.97   2214592.51   2214592.51         7.48
99.999:   2214592.51   2214592.51   2483027.97   2214592.51   2214592.51         7.48
worst:    2214592.51   2214592.51   2483027.97   2214592.51   2214592.51         7.48
-------------------------------------------------------------------------------------------------------------------
Min: 2000620292
Max: 2429894372
```
Looks better! But I still have this 186 ms pause:
```GC
[PSYoungGen: 611819K->87037K(320000K)] 1192603K->798843K(1718272K), 0.1863217 secs] [Times: user=1.25 sys=0.02, real=0.19 secs] 
2016-11-03T17:20:53.563+0100: 33.021: Total time for which application threads were stopped: 0.1865659 seconds
```
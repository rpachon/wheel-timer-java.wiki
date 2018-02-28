# wheel-timer
## About
This project is an implementation of the famous wheel timer. I will not explain how it is working as it is already documented on google.<BR>
See [here](http://lwn.net/Articles/156329/) for more details.<BR>
## Benchmark
### Specificity
I use [JLBH](http://www.rationaljava.com/2016/04/jlbh-introducing-java-latency.html) with following parameters:<BR>
I launch 1 000 000 commands per second during 10 seconds.<BR>
Each command must timeout after 2 seconds.<BR>
Times are in microsecond (µs) except Min and Max in nanosecond (ns).<BR>
### System
core I7 920 24GB RAM (tribands), linux mint 18 4.4.0-38-generic x86_64 x86_64 x86_64 GNU/Linux <BR>
java version "1.8.0_102"<BR>
Java(TM) SE Runtime Environment (build 1.8.0_102-b14)<BR>
Java HotSpot(TM) 64-Bit Server VM (build 25.102-b14, mixed mode)<BR>
### First run
<BR>
`Result`
`-------------------------------- SUMMARY (end to end)------------------------------------------------------------`
`Percentile   run1         run2         run3         run4         run5      % Variation`
`50:       3690987,52   2483027,97   2348810,24   2348810,24   2348810,24         3,67`
`90:       4966055,94   2483027,97   2483027,97   2483027,97   2483027,97         0,00`
`99:       5502926,85   2483027,97   2483027,97   2483027,97   2483027,97         0,00`
`99.9:     5502926,85   2483027,97   2483027,97   2483027,97   2483027,97         0,00`
`99.99:    5502926,85   2483027,97   2483027,97   2483027,97   2483027,97         0,00`
`99.999:   5502926,85   2483027,97   2483027,97   2483027,97   2483027,97         0,00`
`worst:    5502926,85   2483027,97   2483027,97   2483027,97   2483027,97         0,00`
`-------------------------------------------------------------------------------------------------------------------`
`Min= 2057670878`
`Max= 5598079123`

As you can see in this first run there is a big mistake. The worst is about 5 seconds time out when it should be 2 seconds.<BR>
### Study the worst
In performance, it is really important to not say: "My 99e centiles is OK, anyway for the worst, probably a grain of sand"<BR>
It is a very big mistake. Indeed you have to understand why you got this worst in order to improve your system.<BR>
After investigating I found that mine was due to a full GC:
```GC
2016-11-03T20:24:32.487+0100: 9,106: [Full GC (Ergonomics) [PSYoungGen: 15867K->0K(404992K)] [ParOldGen: 495375K->301713K(780288K)] 511243K->301713K(1185280K), [Metaspace: 9334K->9334K(1058816K)], 1,4972453 secs] [Times: user=8,11 sys=0,01, real=1,50 secs] 
```
So it took 1.5 second of pause in order to allocate more memory for running.<BR>
So I will add -Xms3g -Xmx3g in order to prevent this full GC.<BR>
```Result
-------------------------------- SUMMARY (end to end)------------------------------------------------------------
Percentile   run1         run2         run3         run4         run5      % Variation
50:       2214592,51   2214592,51   2214592,51   2348810,24   2214592,51         3,88
90:       2483027,97   2483027,97   2617245,70   2617245,70   2348810,24         7,08
99:       2483027,97   2483027,97   2617245,70   2617245,70   2348810,24         7,08
99.9:     2483027,97   2483027,97   2617245,70   2617245,70   2348810,24         7,08
99.99:    2483027,97   2483027,97   2617245,70   2751463,42   2348810,24        10,26
99.999:   2483027,97   2483027,97   2617245,70   2751463,42   2348810,24        10,26
worst:    2483027,97   2483027,97   2617245,70   2751463,42   2348810,24        10,26
-------------------------------------------------------------------------------------------------------------------
Min= 2046212472
Max= 2686814647
```
Looks better! But I still have this 186 ms pause:
```GC
2016-11-03T20:30:50.105+0100: 41,639: [GC (Allocation Failure) [PSYoungGen: 917486K->131056K(481280K)] 1421744K->836782K(2578432K), 0,3930603 secs] [Times: user=2,20 sys=0,85, real=0,40 secs]
```
Now I try an unreal GC tunning in order to delete all Major GC:
```Results
-------------------------------- SUMMARY (end to end)------------------------------------------------------------
Percentile   run1         run2         run3         run4         run5      % Variation
50:       2113929,22   2113929,22   2113929,22   2113929,22   2113929,22         0,00
90:       2214592,51   2214592,51   2214592,51   2214592,51   2214592,51         0,00
99:       2214592,51   2214592,51   2214592,51   2214592,51   2214592,51         0,00
99.9:     2214592,51   2214592,51   2214592,51   2214592,51   2214592,51         0,00
99.99:    2214592,51   2214592,51   2214592,51   2214592,51   2214592,51         0,00
99.999:   2214592,51   2214592,51   2214592,51   2214592,51   2214592,51         0,00
worst:    2214592,51   2214592,51   2214592,51   2214592,51   2214592,51         0,00
-------------------------------------------------------------------------------------------------------------------
Min= 2040888366
Max= 2224940359
```
So here are the real limit of the code ~200ms.
### Study the code
What we can say when we study the code is:<BR>
- there is too expensive code the add and the cascade code. The cascade code is really more expensive that the add.
- because there is a lock on the cascade code add of new commands is postponed from the time of the cascade.

Firstly, in a real world commands should not time out (or a little percentage). So it means less command to cascade and better latency.<BR>
### For my real needs
Test with 100 commands per second during 2 mins:<BR>
```Result
-------------------------------- SUMMARY (end to end)------------------------------------------------------------
Percentile   run1         run2         run3         run4         run5      % Variation
50:       2046820,35   2046820,35   2046820,35   2046820,35   2046820,35         0,00
90:       2046820,35   2046820,35   2046820,35   2046820,35   2046820,35         0,00
99:       2046820,35   2046820,35   2046820,35   2046820,35   2046820,35         0,00
99.9:     2046820,35   2046820,35   2046820,35   2046820,35   2046820,35         0,00
99.99:    2046820,35   2046820,35   2046820,35   2046820,35   2046820,35         0,00
worst:    2046820,35   2046820,35   2046820,35   2046820,35   2046820,35         0,00
-------------------------------------------------------------------------------------------------------------------
Min= 2019297741
Max= 2075965460
```
And indeed I consider that all commands time out after 2 seconds but for my real needs commands should never time out.

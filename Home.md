# wheel-timer
## About
This project is an implementation of the famous wheel timer. I will not explain how it is working as it is already documented on google.<BR>
See [here](http://lwn.net/Articles/156329/) for more details.<BR>
## Some tips on timers
First of all, Timer management is not as easy as it seems in the java world. Lots of people make research/benchmark on the web on this subject.<BR>
The bigger mistake is about accuracy. Indeed what about:<BR>
Thread.sleep(1)
Will it really sleep for 1 ms or not ?<BR>
The answer is: depends of your system.<BR>
In order to illustrate this point I will launch 2 benchmarks.<BR>
### System
core I7 920 24GB RAM (tribands), linux mint 18 4.4.0-38-generic x86_64 x86_64 x86_64 GNU/Linux <BR>
java version "1.8.0_102"<BR>
Java(TM) SE Runtime Environment (build 1.8.0_102-b14)<BR>
Java HotSpot(TM) 64-Bit Server VM (build 25.102-b14, mixed mode)<BR>
### Benchmark
I use [JLBH](http://www.rationaljava.com/2016/04/jlbh-introducing-java-latency.html) with following parameters:<BR>
1_000_000 commands per seconds during 120 seconds (2 minutes).<BR>
I will make 5 runs.<BR>
I consider that all command must timeout after 1 second.<BR>
### First run
Timer will tick every 1 ms. Means that timer will check if command timeout every 1 ms.<BR>
```-------------------------------- SUMMARY (end to end)------------------------------------------------------------
Percentile   run1         run2         run3         run4         run5      % Variation
50:        889192,45    889192,45    889192,45    889192,45    889192,45         0,00
90:       1023410,18    989855,74    989855,74    989855,74    989855,74         0,00
99:       1375731,71    989855,74   1056964,61    989855,74    989855,74         4,32
99.9:     1509949,44   1056964,61   1107296,26    989855,74    989855,74         7,33
99.99:    1509949,44   1056964,61   1174405,12    989855,74    989855,74        11,06
99.999:   1509949,44   1056964,61   1174405,12    989855,74    989855,74        11,06
worst:    1509949,44   1056964,61   1174405,12    989855,74    989855,74        11,06
-------------------------------------------------------------------------------------------------------------------
And now Timer will tick every 5 ms. Means that timer will check if command timeout every 5 ms.<BR>
 -------------------------------------------------------------------------------------------------------------------






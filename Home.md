# wheel-timer
## About
This project is an implementation of the famous wheel timer. I will not explain how it is working as it is already documented on google.<BR>
See [here](http://lwn.net/Articles/156329/) for more details.<BR>
## Benchmark
### System
core I7 920 24GB RAM (tribands), linux mint 18 4.4.0-38-generic x86_64 x86_64 x86_64 GNU/Linux <BR>
java version "1.8.0_102"<BR>
Java(TM) SE Runtime Environment (build 1.8.0_102-b14)<BR>
Java HotSpot(TM) 64-Bit Server VM (build 25.102-b14, mixed mode)<BR>
### Benchmark
I use [JLBH](http://www.rationaljava.com/2016/04/jlbh-introducing-java-latency.html) with following parameters:<BR>
1_000_000 commands per seconds during 10 seconds.<BR>
I will make 5 runs.<BR>
I consider that all command must timeout after 1 second.<BR>
````Resultat````
-------------------------------- SUMMARY (end to end)------------------------------------------------------------
Percentile   run1         run2         run3         run4         run5      % Variation
50:        989855,74    989855,74    989855,74    989855,74    989855,74         0,00
90:       1056964,61    989855,74    989855,74    989855,74    989855,74         0,00
99:       1308622,85   1023410,18   1023410,18   1023410,18   1023410,18         0,00
99.9:     1375731,71   1107296,26   1107296,26   1107296,26   1107296,26         0,00
99.99:    1375731,71   1107296,26   1107296,26   1107296,26   1107296,26         0,00
99.999:   1375731,71   1107296,26   1107296,26   1107296,26   1107296,26         0,00
worst:    1375731,71   1107296,26   1107296,26   1107296,26   1107296,26         0,00
-------------------------------------------------------------------------------------------------------------------
````Resultat````
**but **
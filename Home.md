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
### Benchmark the Wheel Timer
I use [JLBH](http://www.rationaljava.com/2016/04/jlbh-introducing-java-latency.html) with following parameters:<BR>
1 000 000 commands per second during 10 seconds. (so a total of 10 000 000 commands during 10 secondes)<BR>
I will make 5 runs.<BR>
**I consider that all commands must timeout after 1 second.**<BR>
Times are in microsecond (µs).<BR>
```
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
```
So as you can see the fact that some commands timeout between 989 ms and 1s3 is due to the accuracy of ScheduledExecutorService.<BR> In fact Java is not a good language in order to manage timeout. Essentially because of the accuracy of System.nanoTime() and the GC pause.<BR>
```java
public void start() {
        ScheduledService.scheduleAtFixedRate(new Runnable() {
            @Override
            public void run() {
                tick();
            }
        }, tickDurationInMillis, tickDurationInMillis, TimeUnit.MILLISECONDS);
    }
```
The goal here is to have the best 50e centile. And for my test I would like to have the 50e centile at 1 seconde (Generally for performance we wants the lower value).<BR>
<BR>
If you use java.util.Timer instead of java.util.concurrent.ScheduledExecutorService, you will have a better accuracy for the first 50e centiles:<BR>
```java
public void start() {
        Timer timer = new Timer("timer", true);
        timer.schedule(new TimerTask() {
            @Override
            public void run() {
                tick();
            }
        }, 0, tickDurationInMillis);
    }
```
and the results:
```Resultat
-------------------------------- SUMMARY (end to end)------------------------------------------------------------
Percentile   run1         run2         run3         run4         run5      % Variation
50:       1056964,61   1023410,18   1023410,18   1023410,18   1023410,18         0,00
90:       1442840,58   1107296,26   1107296,26   1107296,26   1107296,26         0,00
99:       1442840,58   1107296,26   1107296,26   1174405,12   1174405,12         3,88
99.9:     1442840,58   1107296,26   1107296,26   1174405,12   1174405,12         3,88
99.99:    1442840,58   1107296,26   1107296,26   1174405,12   1174405,12         3,88
99.999:   1442840,58   1107296,26   1107296,26   1174405,12   1174405,12         3,88
worst:    1442840,58   1107296,26   1107296,26   1174405,12   1174405,12         3,88
-------------------------------------------------------------------------------------------------------------------
```
But now I have to understand the worst.
### Study the worst
In performance, it is really important to not say: "My 99e centiles is OK, anyway for the worst, probably a grain of sand"<BR>
It is a very big mistake. Indeed you have to understand why you got this worst in order to improve your system.<BR>
For mine, I can explain the 1.4s by looking into the gc log. And I found a big GC pause of ~360ms. So this can be fix by tuning the GC.<BR>
After modifying some GC parameters I delete the worst:
```Results
-------------------------------- SUMMARY (end to end)------------------------------------------------------------
Percentile   run1         run2         run3         run4         run5      % Variation
50:       1023410,18   1023410,18   1023410,18   1023410,18   1023410,18         0,00
90:       1107296,26   1107296,26   1056964,61   1023410,18   1023410,18         5,18
99:       1107296,26   1107296,26   1107296,26   1023410,18   1023410,18         5,18
99.9:     1107296,26   1107296,26   1107296,26   1023410,18   1023410,18         5,18
99.99:    1107296,26   1107296,26   1107296,26   1023410,18   1023410,18         5,18
99.999:   1107296,26   1107296,26   1107296,26   1023410,18   1023410,18         5,18
worst:    1107296,26   1107296,26   1107296,26   1023410,18   1023410,18         5,18
-------------------------------------------------------------------------------------------------------------------

```
and the lower of the 50 000 000 commands is 1004211µs. So the variation is ~103ms for 50 000 000 of run.<BR>
Next step is to check the code and try to modify some piece in order to improve latency.
### The benchmark mistake
When you want to modify some piece of code in order to get a better latency you have to take care. 
Indeed it s a really dangerous way to think that benchmark can prove everything.<BR>
Let's have a look to this example:<BR>
[benchmark for a better sleep](http://andy-malakov.blogspot.fr/2010/06/alternative-to-threadsleep.html)
When you read this article it looks pretty good. Indeed the fact to control by my own the current and remaining time will help for accuracy for sure! I took his code, I test it and what append ? I got exactly the same result ! Better accuracy ! Cool I will implement it in my Wheel Timer.<BR>
But real life is not as easy as it seems. This benchmark is totally out of context ! See by yourself: <B>
```java
public void start() {
        service.execute(new Runnable() {
            @Override
            public void run() {
                while(true) {
                    final long end = System.nanoTime() + TimeUnit.MILLISECONDS.toNanos(tickDurationInMillis);
                    long timeLeft = TimeUnit.MILLISECONDS.toNanos(tickDurationInMillis);
                    do {

                        if (timeLeft > TimeUnit.MILLISECONDS.toNanos(2))
                            try {
                                Thread.sleep (1);
                            } catch (InterruptedException e) {
                                e.printStackTrace();
                            }
                        else
                        if (timeLeft > TimeUnit.MILLISECONDS.toNanos(1))

                            try {
                                Thread.sleep(0); // Or Thread.yield()
                            } catch (InterruptedException e) {
                                e.printStackTrace();
                            }

                        timeLeft = end - System.nanoTime();

                    } while (timeLeft > 0);

                    tick();

                }
            }
        });
    }
```
```Results
-------------------------------- SUMMARY (end to end)------------------------------------------------------------
Percentile   run1         run2         run3         run4         run5      % Variation
50:       1107296,26   1107296,26   1107296,26   1056964,61   1056964,61         3,08
90:       1174405,12   1174405,12   1174405,12   1174405,12   1174405,12         0,00
99:       1174405,12   1174405,12   1174405,12   1174405,12   1174405,12         0,00
99.9:     1174405,12   1174405,12   1174405,12   1174405,12   1174405,12         0,00
99.99:    1174405,12   1174405,12   1174405,12   1174405,12   1174405,12         0,00
99.999:   1174405,12   1174405,12   1174405,12   1174405,12   1174405,12         0,00
worst:    1174405,12   1174405,12   1174405,12   1174405,12   1174405,12         0,00
-------------------------------------------------------------------------------------------------------------------
```
It is the worst accuracy of all run. More than 100 ms for the 50e centile.<BR>
So that's why I keep going with java.util.Timer unless someone point me a mistake.<BR>
The point here is that this code is really more accurate than the java.util.Timer out of context. But in a production environment were CPU are really used the costs or accuracy are amortized. So you have to simulate real CPU work when you want to test something, in order to be as close as possible to the reality.<BR> Real code are able to mix heavy operation with light operation and then to optimize execution.
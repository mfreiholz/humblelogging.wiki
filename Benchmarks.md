Feel free to contribute your tests (only release builds).
The following command can be used to test the performance.

```
mtperformance_example.exe 4 20000000 null
```

Environment | Events | Threads | Duration (ms) | Throughput (events/second)
------------|--------|---------|---------------|---------------------------
Windows 8.1 Update 1 32 bit / VC 2012 / Core i7 3770K @ 3.50 GHz | 80000000 | 4 | 12468 | 6416426.05
Windows 8.1 Update 2 32 bit / VC 2013 Community / Core i7 920 @ 2.67 GHz | 80000000 | 4 | 18645 | 4290694.56
Windows 8.1 Update 2 64 bit / VC 2013 Community / Core i7 920 @ 2.67 GHz | 80000000 | 4 | 15320 | 5221932.11

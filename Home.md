Welcome to the simpleio wiki!

# Overview

This program was created to find the best way to store a large set of strings and search for a desired string in the set, putting particular emphasis on timeliness and memory usage. The two data structures that are compared are a minimal perfect hash function (implementation taken from Sux4J) and a Bloom filter (implementation taken from Google's Guava library). 

## Bloom filter
A Bloom filter is a probabilistic data structure which returns whether an element exists within the structure with a certain probability, allowing false positives but not false negatives —- i.e. if the object is probably in the set or definitely not in the set. 

### Time usage
The creation of a Bloom filter with 1 million randomly generated strings (using Java's `UUID.randomUUID()`) and a false positive tolerance of 1% takes approximately 3700 ms on average with a sample size of 40 runs: 

```             
count = 40
         mean rate = 0.27 calls/second
     1-minute rate = 0.25 calls/second
     5-minute rate = 0.22 calls/second
    15-minute rate = 0.21 calls/second
               min = 3176.78 milliseconds
               max = 4247.38 milliseconds
              mean = 3689.99 milliseconds
            stddev = 309.44 milliseconds
            median = 3701.51 milliseconds
              75% <= 3950.08 milliseconds
              95% <= 4151.81 milliseconds
              98% <= 4247.38 milliseconds
              99% <= 4247.38 milliseconds
            99.9% <= 4247.38 milliseconds
```

`.mightContain` call time of 10000 strings from the Bloom filter, for strings accessed with a `.get` call from an `ArrayList`:
```
             count = 10000
         mean rate = 0.00 calls/millisecond
     1-minute rate = 0.00 calls/millisecond
     5-minute rate = 0.00 calls/millisecond
    15-minute rate = 0.00 calls/millisecond
               min = 0.62 microseconds
               max = 27.49 microseconds
              mean = 1.39 microseconds
            stddev = 1.16 microseconds
            median = 1.12 microseconds
              75% <= 1.44 microseconds
              95% <= 2.90 microseconds
              98% <= 3.67 microseconds
              99% <= 4.74 microseconds
            99.9% <= 14.59 microseconds
```

`.mightContain` call time for strings passed in raw:
```
             count = 10000
         mean rate = 0.00 calls/millisecond
     1-minute rate = 0.00 calls/millisecond
     5-minute rate = 0.00 calls/millisecond
    15-minute rate = 0.00 calls/millisecond
               min = 0.29 microseconds
               max = 3.89 microseconds
              mean = 0.52 microseconds
            stddev = 0.39 microseconds
            median = 0.40 microseconds
              75% <= 0.58 microseconds
              95% <= 1.44 microseconds
              98% <= 1.90 microseconds
              99% <= 2.18 microseconds
            99.9% <= 3.39 microseconds
```
### Memory usage
With a predefined size of 1 million strings and a false positive tolerance of 1%, the size of the data structure is 9,585,008 bits, roughly 1.2 MB, translating to about 9.6 bits/element. Lowering the false positive tolerance by a factor of 10 to 0.1% increases the memory to 14,377,600 bits, or roughly 1.8 MB.

The size increase of the data structure, provided the false positive tolerance remains the same, is exactly linear, meaning that 2 million strings @ a tolerance of 1% takes 2(9,585,008) = 19170016 bits. 
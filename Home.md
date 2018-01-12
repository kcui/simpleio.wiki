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

## Minimal perfect hash function (MPH)
A minimal perfect hash function is a function that maps some number n keys to n integers, normally in the range of 0 to n-1. It is used primarily for lookup tables where access time for any element is of utmost important, granting such access a constant worst-case time.

### Time usage
The creation of an MPH with 1 million randomly generated strings (using Java's `UUID.randomUUID()`) takes approximately 5700 ms on average with a sample size of 40 runs: 
```
             count = 40
         mean rate = 0.17 calls/second
     1-minute rate = 0.18 calls/second
     5-minute rate = 0.09 calls/second
    15-minute rate = 0.04 calls/second
               min = 4946.37 milliseconds
               max = 8734.48 milliseconds
              mean = 5687.06 milliseconds
            stddev = 522.94 milliseconds
            median = 5563.97 milliseconds
              75% <= 5977.56 milliseconds
              95% <= 6562.81 milliseconds
              98% <= 6739.58 milliseconds
              99% <= 7475.67 milliseconds
            99.9% <= 8734.48 milliseconds
```
`.get` call time of 10000 strings from the MPH, for strings accessed with a `.get` call from an `ArrayList`:
```
             count = 10000
         mean rate = 0.00 calls/millisecond
     1-minute rate = 0.00 calls/millisecond
     5-minute rate = 0.00 calls/millisecond
    15-minute rate = 0.00 calls/millisecond
               min = 0.47 microseconds
               max = 60.10 microseconds
              mean = 1.48 microseconds
            stddev = 3.46 microseconds
            median = 0.94 microseconds
              75% <= 1.16 microseconds
              95% <= 3.76 microseconds
              98% <= 5.25 microseconds
              99% <= 7.94 microseconds
            99.9% <= 59.32 microseconds
```

`.get` call time for strings passed in raw:
```
             count = 10000
         mean rate = 0.00 calls/millisecond
     1-minute rate = 0.00 calls/millisecond
     5-minute rate = 0.00 calls/millisecond
    15-minute rate = 0.00 calls/millisecond
               min = 0.57 microseconds
               max = 216.64 microseconds
              mean = 1.91 microseconds
            stddev = 7.22 microseconds
            median = 1.07 microseconds
              75% <= 1.35 microseconds
              95% <= 4.84 microseconds
              98% <= 7.18 microseconds
              99% <= 9.82 microseconds
            99.9% <= 39.33 microseconds
```
### Memory usage
With a predefined size of 1 million strings, the size of the data structure is 3,295,485 bytes, or 26,363,880 bits, measured through Sux4J's BinIO and Java's ObjectOutputStream. The size of this data structure is much higher  relative to the Bloom filter's, and it due to the fact that it stores object data, or satellite data, within the data structure itself. 
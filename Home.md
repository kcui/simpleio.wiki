Welcome to the simpleio wiki!

# Overview

This program was created to find the best way to store a large set of strings and search for a desired string in the set, putting particular emphasis on timeliness and memory usage. The two data structures that are compared are a minimal perfect hash function (implementation taken from Sux4J) and a Bloom filter (implementation taken from Google's Guava library). 

## Bloom filter
A Bloom filter is a probabilistic data structure which returns whether an element exists within the structure with a certain probability, allowing false positives but not false negatives —- i.e. if the object is probably in the set or definitely not in the set. 

### Time usage
The creation of a Bloom filter with 1 million randomly generated strings (using Java's `UUID.randomUUID()`) and a false positive tolerance of 1% takes approximately 3700 ms on average with a sample size of 40 runs: 

```             count = 40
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
            99.9% <= 4247.38 milliseconds```

dfkjdkfj


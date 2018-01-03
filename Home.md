Welcome to the simpleio wiki!

# Overview

This program was created to find the best way to store a large set of strings and search for a desired string in the set, putting particular emphasis on timeliness and memory usage. The two data structures that are compared are a minimal perfect hash function (implementation taken from Sux4J) and a Bloom filter (implementation taken from Google's Guava library). 

## Bloom filter
A Bloom filter is a probabilistic data structure which returns whether an element exists within the structure with a certain probability, allowing false positives but not false negatives —- i.e. if the object is probably in the set or definitely not in the set. 

### Time usage
The creation of a Bloom filter with 1 million randomly generated strings (using Java's `UUID.randomUUID()`) and a false positive tolerance of 1% takes approximately 4500 ms on average  

```timer
             count = 10
         mean rate = 0.26 calls/second
     1-minute rate = 0.23 calls/second
     5-minute rate = 0.21 calls/second
    15-minute rate = 0.20 calls/second
               min = 3555.79 milliseconds
               max = 4283.97 milliseconds
              mean = 3827.11 milliseconds
            stddev = 239.50 milliseconds
            median = 3846.13 milliseconds
              75% <= 3963.65 milliseconds
              95% <= 4283.97 milliseconds
              98% <= 4283.97 milliseconds
              99% <= 4283.97 milliseconds
            99.9% <= 4283.97 milliseconds```
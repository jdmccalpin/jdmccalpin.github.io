---
title: "Opteron/PhenomII STREAM Bandwidth vs CPU and DRAM Frequency"
date: 2010-10-07
author: "jdm4372"
status: publish
layout: post
categories:
  - "UT_blog"
tags:
  - "Computer Hardware"
  - "Reference"
  - "high performance computing"
  - "memory bandwidth"
  - "STREAM benchmark"
original_url: "https://sites.utexas.edu/jdm4372/2010/10/07/opteronphenomii-stream-bandwidth-vs-cpu-and-dram-frequency/"
---

# Opteron/PhenomII STREAM Bandwidth vs CPU and DRAM Frequency

In a recent post [(link)]({{ site.baseurl }} {% link _posts/2010-10-07-opteron-memory-latency-vs-cpu-and-dram-frequency.md %})
I showed that local memory latency is weakly dependent on processor and DRAM frequency in a single-socket Phenom II
system.   Here are some preliminary results on memory **bandwidth** as a function of CPU frequency and DRAM frequency in
the same system.

This table does not include the lowest CPU frequency (0.8 GHz) or the lowest DRAM frequency (DDR3/800) since these
results tend to be relatively poor and I prefer to look at big numbers.  :-)

**Single-Thread STREAM Triad Bandwidth (MB/s)**

| Processor Frequency | DDR3/1600 | DDR3/1333 | DDR3/1066 |
| --- | --- | --- | --- |
| 3.2 GHz | 10,101 MB/s | 9,813 MB/s | 9,081 MB/s |
| 2.5 GHz | 10,077 MB/s | 9,784 MB/s | 9,053 MB/s |
| 2.1 GHz | 10,075 MB/s | 9,783 MB/s | 9,051 MB/s |

**Two-Thread STREAM Triad Bandwidth (MB/s)**

| Processor Frequency | DDR3/1600 | DDR3/1333 | DDR3/1066 |
| --- | --- | --- | --- |
| 3.2 GHz | 13,683 MB/s | 12,851 MB/s | 11,490 MB/s |
| 2.5 GHz | 13,337 MB/s | 12,546 MB/s | 11,252 MB/s |
| 2.1 GHz | 13,132 MB/s | 12,367 MB/s | 11,112 MB/s |

So from these results it is clear that the sustainable memory bandwidth as measured by the STREAM benchmark is very
weakly dependent on the CPU frequency, but moderately strongly dependent on the DRAM frequency.  It is clear that a
single thread is not enough to drive the memory system to maximum performance, but the modest speedup from 1 thread to 2
threads suggests that more threads will not be very helpful.  More details to follow, along with some attempts to make
optimize the STREAM benchmark for better sustained performance.

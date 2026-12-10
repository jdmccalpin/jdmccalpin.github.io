---
title: "Single-core bandwidth: the impact of L2 hardware prefetchers"
date: 2023-05-04
author: "jdm4372"
status: private
published: false
layout: post
categories:
  - "UT_blog"
tags:
  - "draft"
original_url: "https://sites.utexas.edu/jdm4372/2023/05/04/single-core-bandwidth-the-impact-of-l2-hardware-prefetchers/"
---

# Single-core bandwidth: the impact of L2 hardware prefetchers

On the Xeon Platinum 8480+ with the hardware prefetchers disabled, the measured bandwidth times the idle memory latency
corresponded to an average of ~12.7 concurrent L1 Data Cache Misses.  I expected values a bit higher -- in the 14-15
range, so the investigation continued.

Intel processors have performance counters that can be used to determine the average number of concurrent transactions
and the average duration of the buffer occupancy at several locations in the memory hierarchy.  For the L1D cache, the
performance counter event L1D\_PEND\_MISS.PENDING increments every cycle by the number of pending L1D cache misses.  This
event can be modified with a threshold value, such that the counter only increments when the number of pending L1D cache
misses meets or exceeds a specified threshold.  When the threshold is set to 1, the event is called
L1D\_PEND\_MISS.PENDING\_CYCLES -- the number of cycles that at least one L1D cache miss was pending.   From these values
and a count of the L1D cache misses, we can compute:

Average Number of L1D Misses = L1D\_PEND\_MISS.PENDING / L1D\_PEND\_MISS.PENDING\_CYCLES

Average Duration of L1D Miss Buffer Occupancy = L1D\_PEND\_MISS.PENDING / Number\_of\_L1D\_Misses

For the [...]

 

 

 

### The Effect of L2 Hardware Prefetchers

In a multi-level cache hierarchy, Little's Law is applicable at each cache level, but typically only one level is
responsible for the single-core bandwidth limit, and typically only that bandwidth-limiting cache level has values that
can be known in advance.

(Running some trials on c100-301 -- a Xeon Gold 6248R processor with 4 NEC VE20B cards installed.)

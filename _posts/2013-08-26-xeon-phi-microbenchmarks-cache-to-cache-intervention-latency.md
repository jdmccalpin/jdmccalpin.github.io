---
title: "Xeon Phi Microbenchmarks: Cache-to-Cache Intervention Latency"
date: 2013-08-26
author: "jdm4372"
status: private
layout: post
categories:
  - "UT_blog"
tags:
  - "accelerated computing"
  - "Computer Hardware"
  - "Performance"
  - "cache"
  - "coprocessor"
  - "memory latency"
  - "Xeon Phi"
original_url: "https://sites.utexas.edu/jdm4372/2013/08/26/xeon-phi-microbenchmarks-cache-to-cache-intervention-latency/"
---

# Xeon Phi Microbenchmarks: Cache-to-Cache Intervention Latency

I am not aware of any documentation of the core numbering on the Xeon Phi processor, but it is pretty clear that the
cores are numbered consecutively on the ring interface.

Determining the characteristics is tricky because of the three different mappings involved, but I think Intel has
disclosed enough information that all the parameters could (theoretically) be determined by measurement.

The specific experiments that I discussed in my blog were based on a cache-to-cache intervention latency benchmark based
on the standard pointer chasing code (lat\_mem\_rd.c from lmbench version 2).

The lat\_mem\_rd.c code was modified to:
1. bind to a specific core (using the standard linux "sched\_setaffinity()" call),
2. write a dependent pointer chain fit in the L1 or L2 cache.   (In some cases I ran with the L2 hardware prefetcher
disabled, while in other cases the pointer chain was permuted in order to avoid activating the L2 hardware prefetcher —
the results were the same either way.)
3. Then I re-bound the process to another logical processor (using "sched\_setaffinity()") and chased the pointer chain exactly once.
4. Steps 1-3 were repeated 10 times to smooth out any "noise" in the measurements due to operating system overhead.

In addition to this fairly straightforward approach to determining the average latency,  on the Xeon Phi I was also able
to measure the latency of each load individually.

The average latency from the first set of experiments was about 300 cycles, so the 5 cycle RDTSC instruction adds a very
small overhead (which can easily be subtracted from the final result).

The only thing that you have to be careful with here is that the array in which you store the RDTSC measurements must be
very small and must be initialized to be writable in the L1 cache before the test loop begins.  So for these cases the
procedure changed slightly to:
1. Bind to the "source" core.
2. Write the dependent pointer chain sized to fit in the L1 or L2 cache.
3. Re-bind to the "requesting" core.
4. Store zeroes into the array to hold the timing values — I typically chose this to be 256 32-bit elements.
5. Read the TSC and store the low-order 32-bits of the result into the array holding the timing values
6. Load the first element of the pointer chain
7. Read the TSC, store the low-order 32-bits.
8. Load the next element of the pointer chain.
9. Repeat steps 7-8 until all 256 loads have been completed.
10. Read the TSC a final time.
11. Repeat steps 1-10 ten times to smooth out measurement noise.
12. Repeat steps 1-11 with a different "requesting" core, until all 61 physical cores have been used.

I performed this second test with the data written on logical processor 1 (physical core 0), and read the data using
logical processors on each of the other cores.

For each "requesting" core I computed the minimum, maximum, and median latency and plotted the results. 

The "minimum" latency shows a clear sinusoidal pattern, with latency increasing as the reader moves from core 1 to core
34, then decreasing from core 35 to core 60.

The change in cache-to-cache intervention latency from one core to the next is normally two cycles (e.g., 196 cycles
from core 22 and 198 cycles from core 23), but there are four "jumps" in the latency profile, which correspond to the
ends of the four "rows" that make up the ring of the processor.   Two of these "jumps" correspond to an extra 18 cycles
of latency, one is 24 extra cycles, and the largest adds 44 cycles of latency.   This pattern makes it pretty clear how
the ring is mapped to the four rows of processors on the die, and also makes it clear where core 0 has to be located.

The "median" latency is nearly constant by comparison, varying from 224 to 264 cycles.

The "maximum" latencies are harder to interpret, since they usually contain noise due to operating system interference
--- even if the O/S is not running on either the source or requesting core, it will be generating traffic on the ring
and accesses to the distributed tag directory that I am trying to use.   Oddly, the maximum latencies occur when cores
are close together, rather than when they are far apart.  This suggests that the critical path contains a transaction
between (at least) one of the two cores and the distributed directory *after* the cache line transfer occurs.   I have
not spent enough time studying the coherence protocol diagrams in the Xeon Phi System Software Developer's Guide
(specifically figure 2-5) to understand why this occurs.

Looking at the latency as a function of the cache line address within two consecutive 4 KiB pages shows that the hash
function is almost, but not quite, the same on each page — higher-order bits must also be in use.  At the time I
performed those experiments I did not have the virtual to physical address mapping operational, so I was limited to
investigating the behavior of consecutive 4 KiB regions within a 2 MiB page.   Now I have figured out how to interpret
the data in /proc/pid/pagemap to perform virtual to physical translations, so it is possible that I could gather enough
data to reverse-engineer the exact hash function used to map physical addresses to the 64 tag directories.   This is not
a high priority, since I can simply measure the latency on the 64 cache lines in a single 4 KiB page for any pair of
processors and use the address with the minimum intervention latency for synchronization.

At the time I performed these tests I also did not have access to the memory controller counters.  Now I can get precise
counts of DRAM accesses from each of the 8 memory controllers, which (in theory) should make it possible to
reverse-engineer the mapping of physical addresses to the 8 DRAM controllers.  This is not a high priority, but it could
be interesting for setting up a test to measure the maximum bandwidth available from a single controller.  Note that
this mapping is going to be ugly when ECC is active, since one of every 32 cache lines is used to hold ECC information,
so contiguous "physical" addresses have to skip over these cache lines.

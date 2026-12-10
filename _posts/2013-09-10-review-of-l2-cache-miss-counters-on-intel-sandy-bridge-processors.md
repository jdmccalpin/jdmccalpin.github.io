---
title: "Review of L2 cache miss counters on Intel Sandy Bridge processors"
date: 2013-09-10
author: "jdm4372"
status: private
published: false
layout: post
categories:
  - "UT_blog"
tags:
  - "Cache Coherence Implementations"
  - "Performance Counters"
original_url: "https://sites.utexas.edu/jdm4372/2013/09/10/272/"
---

# Review of L2 cache miss counters on Intel Sandy Bridge processors

----------------------------------------

Event 0x24 is one set of events that measures L2 activity.

Umask 0x01 returns "demand read requests that hit L2 cache"

Umask 0x03 returns "demand read requests to the L2 cache" (the comment about counting L1 prefetch load requests is wrong
— they are not counted by this event)

Since 0x03 is the combination of 0x01 and 0x02, this suggests that a Umask of 0x02 would count "demand read requests
that miss L2".

I don't have an Ivy Bridge Xeon to test this on, but on my Sandy Bridge Xeon E3-1270, I find that the sum of events
0x24/0x01 and 0x24/0x02 matches 0x24/03 exactly…

Of course, these are just the L2 misses associated with demand misses from the L1. You will probably also want to
include L1 store misses. In this case, Intel documents hits, misses, and total:

Event 0x24, Umask 0x04 counts L1 store misses that hit in the L2

Event 0x24, Umask 0x08 counts L1 store misses that miss in the L2

Event 0x24, Umask 0x0C counts all L1 store misses that reference the L2

If you care about L1 instruction cache misses that hit or miss in the L2, Event 0x24 Umask 0x10/0x20/0x30 provide hits,
misses, and total accesses.

The final category in Event 0x24 is related to L2 prefetch events, with Umasks 0x40/0x80/0xC0 providing hits, misses,
and total accesses.

For all of these categories, my Xeon E3-1270 (Sandy Bridge core) shows reasonable results, with the hits + misses
exactly matching the combined event counts.

For the prefetch category, I disabled the L2 prefetchers and got counts of zero for those Umasks (independent of whether
the L1 hardware prefetchers were enabled).

So Event 0x24 has masks to count all L2 *load* accesses *except* for L1 hardware prefetches.

As a final check, I combined the masks for all four categories of hits, the masks for all four categories of misses, and
the masks for all four categories of total accesses, and the results matched sums of the results of the separate tests
to within 1%.

----------------------------------------

Event 0x28 measures hits and misses for L1 writebacks to the L2.

Umask 0x01 counts L1 Data Cache Writeback requests that miss the L2. Section 19.3 says "LLC" instead of "L2", but I
think this is incorrect. See the descriptions of the same event in sections 19.4 and 19.5.

The counts for this event should usually be small. The only time this event occurs is when a line is chosen as victim in
the L2 before it is chosen as a victim from the L1.

The Sandy Bridge and Ivy Bridge processors do not force the L2 to be inclusive, so this can happen, though usually data
is evicted from the L1 before it is evicted from the L2.

In my sample problem on my Xeon E3-1270, this accounted for just under 2.5% of the L1 writeback requests to L2.

Umask 0x04 counts L1 Data Cache Writeback requests that hit in the L2 cache, but where the copy of the line in the L2
cache is in the "E" (Exclusive) state.

I think that this occurs when a process reads a cache line that is not currently shared by another process (to get it in
E state), then later writes to that line (to make it dirty in L1).

Umask 0x08 counts L2 Data Cache Writeback requests that hit in the L2 cache, where the copy of the line in the L2 cache
is in the "M" (Modified) state.

I think that this occurs when the process brings the line into the L2 cache with a store instruction, rather than
reading it then later writing to it.

Umask 0x0F counts all L1 Data Cache Writeback requests to the L2.

The astute reader will note that this includes Umask 0x02, but at least on my system Umask 0x02 does not count anything,
so Umask 0x0D returns the same value as Umask 0x0F.

It is nice that this event is annotated with "not rejected", meaning that the counts are not contaminated by L1 Data
Cache Writeback attempts that are rejected by the L2 cache and later retried.

The values I got for total L1 Data Cache Writebacks were similar to the values I got for L1 Data Cache Store Misses
("Store RFO requests") , which is reasonable, and they matched exactly when the hardware prefetchers were disabled. I
think this is reasonable too, but I would have to look at the access patterns in more detail to say more.

-------------------------------------------

Event 0xF0 measures accesses to the L2.

My interpretation is that events 0x24 and 0x28 measure access from the L1 side, while Event 0xF0 measures the
transactions from the L2 side.

Umask 0x01 counts demand read requests from the L1 Data cache that access the L2.

For my test code, this value is almost 2% higher than the corresponding Event 0x24/Umask 0x03, unless hardware prefetch
is disabled, in which case the numbers match to 6 digits.

Umask 0x02 counts L1 Data Cache Store misses (RFO's) that access the L2.

For my test code, this value is almost 9% higher than the corresponding Event 0x24/Umask 0x0C, unless hardware prefetch
is disabled, in which case the numbers match to 7 digits.

Umask 0x10 counts L1 Data Cache Writebacks to L2. For my test code this matches Event 0x28/Umask 0x0D to 8 digits, with
or without prefetch enabled.

-------------------------------------------

Event 0xF1 measures fills to the L2. Since these arise from L2 misses, it should be possible to combine events 0xF1 and
0xF0 to get information analogous to the 0x24 and 0x28 events.

If only it were so easy.

With L2 hardware prefetch disabled, the sum of the L2 fills (Event 0xF1, Umasks 0x01, 0x02, 0x04) matches the sum of L2
misses (Event 0x24, Umasks 0x02, 0x08, 0x20).

But with the L2 hardware prefetchers enabled, the numbers don't match any more.

In particular, the sum of L1 misses (Event 0x24, Umasks 0x02, 0x08, 0x20, and 0x80) greatly exceeds the number of L2
fills (Event 0xF1, Umasks 0x01, 0x02, 0x04).

For my test code the ratio was about 1.7:1

Why? One possible reason:

According to the "Intel 64 and IA-32 Architectures Optimization Reference Manual" (document 248966):

"The streamer and spatial prefetcher prefetch the data to the last level cache. Typically data is brought also to the L2
unless the L2 cache is heavily loaded with missing demand requests."

It would take additional analysis with the Uncore LLC performance counters to see whether the number of L2 prefetches
that miss in the L2 can be matched to the counters out there.

But this discrepancy does make it clear that the count of L2 prefetches missing the L2 (Event 0x24, Umask 0x08) cannot
be taken as an indication of actual traffic into the L2.

------------------------------------

Event 0xB0 measures "Offcore requests". Since "Offcore" (or "uncore") means anything beyond the L2 cache, these should
arise from L2 misses and may be useful.

Umask 0x01 measures demand read requests sent to the uncore. It should match demand read requests that miss in the L2
(0x24/0x02), and it does match exactly in my tests.

Umask 0x02 measures code requests sent to the uncore. It should match code requests that miss in the L2 (0x24/0x20) ,
and it does match exactly in my tests.

Umask 0x04 measures offcore store miss requests (plus locks and a few other transactions).

Since locks should be relatively rare, this event should be very close to L1 data cache store misses that miss in the L2
(0x24/0x08), and I get an exact match in my tests.

Umask 0x08 measures all data read requests sent to the uncore — both demand and prefetch. It is not clear if this
intended to include RFOs.

Running with the L2 prefetchers disabled, the counts from Umask 0x01 and 0x08 match — indicating that the combined event
does not include RFOs.

I was surprised to see that the numbers were the same whether I had the L1 prefetchers enabled or disabled.

Re-reading the SW Optimization Guide discussion on the prefetchers, I now see that the L1 prefetchers only bring data
into the L1 — they do not put the data in the L2 or L3.

So it is no surprise that the presence or absence of L1 prefetches does not change the number of L2 fills.

L1 prefetches *do* change the performance, however, with the following timings:

2.576 seconds with all prefetchers enabled

2.956 seconds with only the L2 prefetchers enabled

4.305 seconds with only the L1 prefetchers enabled

10.58 seconds with no prefetchers enabled

Umask 0x80 counts all L2 pipeline transactions. Presumably this includes L1 prefetches, but it is hard to tell, since
the number of transactions is going to be the same whether I have the L1 prefetchers enabled or disabled. (This is a
unit stride code, so effectively all L1 prefetches are going to be useful, replacing demand loads on a 1:1 basis.)

--------------------------------------

------------------------------------

Summary:

(1) It is easy to count some classes of accesses that miss in the L2:

L1 data cache demand read misses,

L1 data cache demand store misses,

L1 instruction cache misses, and

L1 data cache writebacks.

(2) L2 prefetch misses in the L2 are not a direct indicator of traffic into the L2.

(3) It is not clear whether Event 0xB0 allows direct or indirect counting of L1 hardware prefetch accesses or misses at the L2 cache.

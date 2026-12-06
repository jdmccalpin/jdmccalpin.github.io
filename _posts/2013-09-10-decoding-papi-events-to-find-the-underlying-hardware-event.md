---
title: "Decoding PAPI events to find the underlying hardware event"
date: 2013-09-10
author: "jdm4372"
status: private
layout: post
categories:
  - "UT_blog"
tags:
  - "Linux"
  - "Performance Counters"
original_url: "https://sites.utexas.edu/jdm4372/2013/09/10/decoding-papi-events-to-find-the-underlying-hardware-event/"
---

# Decoding PAPI events to find the underlying hardware event

It is not obvious how PAPI maps the "standard" names to hardware events. Some of these events might count prefetch
accesses, while others might not. Here is how to do the mapping:

Download the papi-5.2RC source (that is the version currently installed as default on Stampede) and untar it somewhere
convenient.

The "preset" PAPI events are defined in the file src/papi\_events\_table.h.

Search for the line starting with "CPU,snb\_ep" (line 522 in my version) -- this begins the section defining the events
for the Xeon E5-26xx processors.

Search for the line containing the event of interest — I will use PAPI\_L1\_DCM as an example, which is at line 530 in
my file.

The line contains: "PRESET,PAPI\_L1\_DCM,NOT\_DERIVED,L1D:REPLACEMENT\n"

The last component is the PAPI *native* event that the PAPI *preset* event maps to.

The mapping of PAPI *native* events to hardware events is in the file src/libpfm4/lib/events/intel\_snb\_events.h

The event named "L1D" is described at line 1999. You will need to note:

The value of ".code" in line 2003 = 0x51 — this is the hardware Event Select code

The field ".uname" at line 2006 gives the string "snb\_l1d" that you will need to find the options.

Now search from the top of the file for "snb\_l1d", which you should find at line 658.

Look for the string "REPLACEMENT", which you should find at line 674.

This field contains the subfield ".ucode=0x100"

Drop the two trailing nibbles to get the hardware Umask field of 0x1.

The mapping of hardware Event fields and Umask fields to specific functions is described in Volume 3 of the Intel 64 and
IA32 Software Developers Manual. I use the version that combines volumes 3A, 3B, and 3C — Intel refers to this as
document 325384, and I am using revision 047, dated June 2013.

Chapter 18 describes the overall performance counter infrastructure.

Chapter 19 contains tables listing all of the events for each of the processor families.

Our Xeon E5-26xx processors are referred to as having a "DisplayFamily\_DisplayModel" of "06\_2DH". This is sometimes
referred to as the "CPUID signature".

You can obtain it from "cat /proc/cpuinfo" by taking the "cpu family" value of "6" and converting the "model" field from
decimal (45) to hex (2D).

Section 19.4 contains the performance monitor events for processors with CPUID signatures of 06\_2AH and 06\_2DH. These
are also referred to as "second generation Core i7/i5/i3" processors.

Table 19.7 contains the full list of performance monitor events for these two processor models. The heading says that it
is listing the "non-architectural" events, but it actually lists all of them. For descriptions of the seven
"architectural" events, you may be referred back to Table 19-1 in Section 19.1.

The table's primary sort is by Event code in ascending order, so we scroll down until we get to Event Number 51H (page
19-25 in my version).

The table's secondary sort is by Umask, so the value of 0x1 is the first entry (written as "01H" in the table).

The table then provides the "official" name of the event: "L1D.REPLACEMENT" --- this usually corresponds with the PAPI
native event name, but not always.

The table provides the description "Counts the number of lines brought into the L1 data cache".

The final column (blank in this case) lists any restrictions or options applicable to this counter.

Once you have the hardware description, you have to start asking hard questions.

In this case, the first question is: "does this include lines brought in due to hardware prefetches?"

In the absence of any indication to the contrary, I would assume that this includes replacements due to demand load
misses, demand store misses, HW prefetch loads, and HW prefetch stores (usually referred to as RFO "Read For Ownership"
in this document).

So this is a "traffic" counter, rather than a "latency" counter --- it tells you how many lines were moved into the L1
cache, not how many demand loads missed the L1 cache. This is not a bad thing, but it is fairly important to know the
difference.

For most cache and memory-related counters, it is also important to know whether they count retries or whether they
count only once per event. In the case of Intel, I recommend suspicion unless the documentation clearly says that the
events are counted only once. In this case (L1D.REPLACEMENT) I would not expect the transactions to be retried, so that
is not likely to be an issue.

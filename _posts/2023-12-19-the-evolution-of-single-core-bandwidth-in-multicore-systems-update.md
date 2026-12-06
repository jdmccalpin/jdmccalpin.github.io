---
title: "The evolution of single-core bandwidth in multicore systems -- update"
date: 2023-12-19
author: "jdm4372"
status: publish
layout: post
categories:
  - "UT_blog"
tags:
  - "Performance"
original_url: "https://sites.utexas.edu/jdm4372/2023/12/19/the-evolution-of-single-core-bandwidth-in-multicore-systems-update/"
---

# The evolution of single-core bandwidth in multicore systems -- update

In April 2023 I posted some results and comments [The evolution of single-core bandwidth in multicore
processors]({{ site.baseurl }} {% link _posts/2023-04-25-the-evolution-of-single-core-bandwidth-in-multicore-processors.md %}) illustrating the (slow) growth in single-core memory bandwidth over time in Intel and AMD multicore processors.

Here is an update to the summary chart, adding the AMD EPYC 4 ("Genoa") processors.  Genoa delivers about 40% higher
single-core read bandwidth than the EPYC 3 "Milan" processors, giving AMD about a 2x advantage over the Intel "Sapphire
Rapids" processors.  (Note that the Intel "Sapphire Rapids" processors deliver about the same single-core bandwidth
whether equipped with DDR5 memory (4th generation Xeon Scalable Processors) or with HBM memory (Xeon CPU MAX
Processors).)

![Evolution of single-core memory bandwidth in Intel and AMD multicore processors.](/images/SingleCoreBW_2010-2023-12-19.png)
Measurements of single-core bandwidth for a read-only test case on Intel and AMD multi-core processors. Updated to
2023-12-20.  Intel performance improved very slowly from 2010 to 2020, then had modest boosts in 2021 and
2023. AMD performance has increased much more consistently, with EPYC 4 ("Genoa") delivering about twice the performance
of the Intel "Sapphire Rapids" processors (with or without HBM).

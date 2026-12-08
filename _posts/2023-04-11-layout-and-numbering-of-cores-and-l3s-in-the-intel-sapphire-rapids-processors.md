---
title: "Layout and Numbering of Cores and L3s in the Intel Sapphire Rapids Processors"
date: 2023-04-11
author: "jdm4372"
status: private
layout: post
categories:
  - "UT_blog"
tags:
  - "Computer Hardware"
original_url: "https://sites.utexas.edu/jdm4372/2023/04/11/layout-and-numbering-of-cores-and-l3s-in-the-intel-sapphire-rapids-processors/"
---

# Layout and Numbering of Cores and L3s in the Intel Sapphire Rapids Processors

To support visualization of on-chip data motion in the mesh interconnect of Intel Xeon processors, it is first necessary
to figure out how the user-visible core and L3 slice numbers are mapped to locations on the die. Several different
techniques can be used -- I prefer to use the counters for data traffic on the "BL" (BLock data) mesh. Results to date
are available in several technical reports:

 	
- [TR-2021-01: (Revised) Mapping Core and L3 Slice Numbering to Die Location in Intel Xeon Scalable Processors](https://dx.doi.org/10.26153/tsw/13119)

 	
- [TR-2021-02: Mapping Core, CHA, and Memory Controller Numbers to Die Locations in Intel Xeon Phi x200 ("Knights Landing", "KNL") Processors](https://dx.doi.org/10.26153/tsw/13120)

The layout of the 4th-generation Xeon Scalable Processor (Sapphire Rapids) as reported by Intel is shown below:

![Sapphire Rapids 4-die layout](/images/spr-uma.png)

This layout follows the conventions of previous processors going back to Skylake Xeon, but with modifications to support
four dies in a single package, connected along each column and row through the grey blocks. No numbering is provided.

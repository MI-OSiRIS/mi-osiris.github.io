---
layout: post
category: article
title: "Moving the UM equipment, from about 12 January 2027"
date: 2026-12-20
tags: [news, osiris, horus, service-status, maintenance]
---
{% include JB/setup %}

On or about **Tuesday 12 January 2027** we will shut down the University of Michigan equipment for OSiRIS and HORUS and move it out of the MACC data center into room 2268 of the Homer Neal Laboratory on the Ann Arbor campus. We intend to continue best-effort operation of both services from there. Expect some service interruptions during the move.

<!--excerpt-->

**What to expect for OSiRIS storage**

- **Your data should stay available.** It has copies at MSU and WSU, so CephFS and S3 keep working while the UM equipment is away, though they may be slower than usual.
- **UM endpoints are unavailable during the move:** the UM S3 endpoint `rgw-um.osris.org`, the UM transfer and login host `um-xfer01.osris.org` and the UM Globus endpoints. Use the MSU or WSU endpoints instead (`rgw-msu.osris.org`, `rgw-wsu.osris.org`, `msu-xfer01.osris.org` or `wsu-xfer01.osris.org`). If you use `rgw.osris.org`, some connections may fail while UM is away; the MSU and WSU names are not affected.
- **HORUS keeps running at MSU and WSU;** only the four UM compute nodes are off during the move (updated 20 December 2026).
- **Other short interruptions are possible** while we restart the equipment and check it in its new location.

As always with best-effort service, keep your own copy of any data you can't afford to lose. Questions: horus-help@umich.edu.

The full notice, and updates on the exact dates, are on horus-ci.org: [Moving the UM equipment, from about 12 January 2027](https://horus-ci.org/news/2026/12/20/um-hardware-move-january-2027).

Thank you,
Shawn McKee for the OSiRIS and HORUS projects

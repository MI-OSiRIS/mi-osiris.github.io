---
layout: post
category: article
title: "Moving the UM equipment: shutdown on Monday 11 January 2027"
date: 2026-12-20
tags: [news, osiris, horus, service-status, maintenance]
---
{% include JB/setup %}

On **Monday 11 January 2027, from 1:00 p.m. Eastern,** we will shut down the University of Michigan equipment for OSiRIS and HORUS. On **Tuesday 12 January** movers take it out of the MACC data center to room 2268 of the Homer Neal Laboratory on the Ann Arbor campus. We intend to continue best-effort operation of both services from there.

<!--excerpt-->

*Updated 23 December 2026: the dates are confirmed, and the UM endpoints may stay offline until late January.*

**What to expect for OSiRIS storage**

- **Your data should stay available.** It has copies at MSU and WSU, so CephFS and S3 keep working while the UM equipment is away, though they may be slower than usual.
- **UM endpoints are unavailable from 1:00 p.m. on 11 January** until the UM equipment is reconnected in its new room. Campus networking has a change freeze from 8 to 20 January, so this may not happen until late January. Affected: the UM S3 endpoint `rgw-um.osris.org`, the UM transfer and login host `um-xfer01.osris.org`, the UM Globus endpoints and the OSiRIS wiki (`wiki.osris.org`). Use the MSU or WSU endpoints instead (`rgw-msu.osris.org`, `rgw-wsu.osris.org`, `msu-xfer01.osris.org` or `wsu-xfer01.osris.org`). If you use `rgw.osris.org`, some connections may fail while UM is away; the MSU and WSU names are not affected.
- **HORUS keeps running at MSU and WSU;** only the four UM compute nodes are off during the move.
- **Other short interruptions are possible** while we restart the equipment and check it in its new location.

As always with best-effort service, keep your own copy of any data you can't afford to lose. Questions: horus-help@umich.edu.

The full notice, with the timeline, is on horus-ci.org: [Moving the UM equipment: shutdown on Monday 11 January 2027](https://horus-ci.org/news/2026/12/20/um-hardware-move-january-2027). We will post there when the UM endpoints are back.

Thank you,
Shawn McKee for the OSiRIS and HORUS projects

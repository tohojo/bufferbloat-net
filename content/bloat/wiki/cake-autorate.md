---
title: cake-autorate
date: 2024-07-21T08:30:13
lastmod: 2026-11-29T12:00:00
type: wiki
aliases:

---
# _cake-autorate_ for variable rate links


**Background:** The CAKE algorithm
controls bufferbloat well on constant rate links
by using fixed upload and download rate parameters to control
the amount of queued data.
But many links, such as
LTE cell-phones, cable modems, and Starlink
have rates that vary from morning to evening,
or even from minute to minute.
Because CAKE uses fixed parameters, 
it forces an 
[unpalatable compromise](https://github.com/lynxthecat/cake-autorate/blob/master/README.md#the-problem-cake-on-variable-speed-connections-forces-an-unpalatable-compromise)
because it can't adapt to these varying-rate links.

**Solution:** The **cake-autorate** algorithm continually measures
the current latency and adjusts the parameters
of CAKE to minimize latency.

The **cake-autorate** repo is on 
[Github](https://github.com/lynxthecat/cake-autorate/tree/master)
with an active community on the
[OpenWrt forum](https://forum.openwrt.org/t/cake-w-adaptive-bandwidth/191049).
Here's an excerpt from the
[README](https://github.com/lynxthecat/cake-autorate/blob/master/README.md),
as of July 2024
(see the README for the platforms and versions supported today):

> **cake-autorate** is a script that automatically adjusts CAKE
bandwidth settings based on traffic load and one-way-delay or
round-trip-time measurements. cake-autorate is intended for variable
bandwidth connections such as LTE, Starlink, and cable modems and is
not generally required for use on connections that have a stable,
fixed bandwidth.
> 
> [CAKE](https://www.bufferbloat.net/projects/codel/wiki/Cake/) is an
algorithm that manages the buffering of data being sent/received by a
device such as an [OpenWrt router](https://openwrt.org) or an
[Asus Merlin router](https://www.asuswrt-merlin.net/) so that no more
data is queued than is necessary, minimizing the latency
("bufferbloat") and improving the responsiveness of a network. An
instance of cake on an interface is set up with a certain bandwidth.
Although this bandwidth can be changed, the cake algorithm itself has
no reliable means to adjust the bandwidth on the fly.
**cake-autorate** bridges this gap.
> 
> **cake-autorate** presently supports installation on devices running
OpenWrt and Asus Merlin.
> 
> ### Status
> 
> This is the **development** (`master`) branch. New work on
cake-autorate appears here. It is not guaranteed to be stable.
> 
> The **stable version** for production/every day use is
<span id="version">3.2.1</span> available from the
[v3.2 branch](https://github.com/lynxthecat/cake-autorate/tree/v3.2).

## Why the rate varies

* **Cellular:**
a 2013 study of LTE and 3G networks found that link speeds
"change dramatically with time",
and that common transport protocols built up multi-second queues
in the network's gateways
([Winstein et al., NSDI 2013](https://www.usenix.org/conference/nsdi13/technical-sessions/presentation/winstein)).
* **Cable (DOCSIS):**
the modem sends upstream data in bursts,
when the cable head-end (CMTS) grants it a turn.
That request-grant cycle typically adds a varying
4 to 8 ms or so to upstream traffic, even on a quiet line.
Cable service is also commonly set up to burst:
it can run at a higher Peak Traffic Rate
until it has sent a set amount of data (the Maximum Traffic Burst),
then falls back to the Maximum Sustained Traffic Rate,
and that drop can cause a step increase in latency
([RFC 8034](https://www.rfc-editor.org/rfc/rfc8034.html), sections 3 and 4.2).
The capacity is also shared, so the speed you get
depends on how many other users are active
([sqm-autorate README](https://github.com/sqm-autorate/sqm-autorate#what-is-the-problem-that-sqm-autorate-solves)).
* **Starlink:**
measurements found that throughput varies with the time of day,
and that the network reconfigures its satellite links
every 15 seconds, which can change throughput and latency
from one interval to the next
([Garcia et al., 2023](https://doi.org/10.1145/3614204.3616108);
[Mohan et al., 2024](https://doi.org/10.1145/3589334.3645328)).
* **Wireless ISP backhaul:**
ISPs face the same problem on radio links.
LibreQoS, a shaper for ISPs, describes wireless backhauls
as "variable-capacity links"
([LibreQoS glossary](https://libreqos.readthedocs.io/en/latest/docs/v3/glossary.html)).

## What goes wrong with a fixed rate

CAKE only controls the queue when it is the bottleneck,
which is why SQM is set
[a little below the real link rate](Getting_SQM_Running_Right.md).
On a variable link there is no single right setting.
Set it above what the link delivers at the moment,
and the queue builds up in the modem or the ISP's equipment,
out of CAKE's reach.
Set it to the worst case, and you give up the extra capacity
the rest of the time
([cake-autorate README](https://github.com/lynxthecat/cake-autorate#the-problem-cake-on-variable-speed-connections-forces-an-unpalatable-compromise)).

On cable, measure what the link holds over a longer test,
not just the first few seconds of a speed test:
the burst at the Peak Traffic Rate described above
can make a short test look faster than the link can sustain.

## How cake-autorate works

cake-autorate watches the traffic on the link
and pings several "reflectors" (hosts on the internet)
many times a second.
For each direction it then
([README](https://github.com/lynxthecat/cake-autorate#theory-of-operation)):

* raises the CAKE rate toward a configured maximum
  while the link is busy and the delay stays low;
* lowers the rate when the delay rises,
  but never below a configured minimum;
* drifts back toward a baseline rate when the link is quiet.

It usually adjusts in well under a second,
and pauses briefly after each change to avoid oscillation.
Each direction has three settings:
the minimum, baseline and maximum rates.
The README covers installation
on OpenWrt, Asus Merlin and Debian-family systems.

## Other adaptive tools

* [sqm-autorate](https://github.com/sqm-autorate/sqm-autorate) is an
OpenWrt program, written in Lua, that adjusts CAKE from the link load
and the round-trip time to a set of reflectors.
* [StormGuard](https://libreqos.readthedocs.io/en/latest/docs/v3/glossary.html)
is part of LibreQoS, for ISPs.
It adjusts the rate limits of a site or access point
when a variable-capacity link becomes congested.
[Its documentation](https://libreqos.readthedocs.io/en/latest/docs/v2.0/stormguard.html)
says it is meant for a small number of such links,
not dozens or hundreds of nodes.

## Tuning tips

These come from the
[cake-autorate README](https://github.com/lynxthecat/cake-autorate#theory-of-operation)
unless noted.

* **Set the minimum to what the link delivers on a bad day**
without bufferbloat.
* **Set the maximum at, or a little below, the best rate you have seen.**
A slightly lower maximum gives up a little peak speed
in exchange for less latency at the top.
* **Set the baseline at or near the minimum.**
It is the rate used when the link is quiet;
the README suggests the minimum or something close to it,
such as the compromise rate you would use with plain CAKE.
* **Tune upload and download separately.**
Each has its own settings,
and on cable the upstream is scheduled differently from the downstream
([RFC 8034](https://www.rfc-editor.org/rfc/rfc8034.html)).
* **Don't mistake a few milliseconds of jitter for congestion.**
On cable the request-grant cycle alone adds varying delay
on an idle line
([RFC 8034](https://www.rfc-editor.org/rfc/rfc8034.html), section 4.2).
Start from the default delay thresholds,
change one setting at a time,
and test before and after.
* **Watch the router's CPU.**
If the CPU saturates, throughput through CAKE drops.
Fewer pingers or a lower ping rate reduce the load.
* **Read the log.**
It records the rates cake-autorate chose and the delays it measured
([ANALYSIS](https://github.com/lynxthecat/cake-autorate/blob/master/ANALYSIS.md)).

## Measuring the result

The [Tests for Bufferbloat](Tests_for_Bufferbloat.md) page lists
web tests (such as the
[Waveform Bufferbloat Test](https://www.waveform.com/tools/bufferbloat))
and [Flent](https://flent.org).
Flent's [RRUL test](RRUL_Chart_Explanation.md) measures latency
while four TCP streams download and four upload
([Flent tests](https://flent.org/tests.html)).
[Crusader](https://github.com/Zoxc/crusader) measures throughput,
latency and packet loss during download, upload and two-way traffic,
using two computers;
to test your internet link, the server has to be on the far side of it.

On a variable link, one test is not enough.
Test at quiet and busy times of day,
and run tests long enough for the rate to settle.

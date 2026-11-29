---
title: Bloat-videos
date: 2012-12-07T22:01:15
lastmod: 2015-09-06T04:14:58
type: wiki
---
Videos about Bufferbloat, Codel and FQ\_codel
=============================================

Over the last couple years, there have been a number of video
presentations created to describe bufferbloat and the solutions to it.
This is a collection of links to these resources, in roughly date
order...

Jim Gettys (of Alcatel) Bufferbloat: Dark Buffers in the Internet, April 26, 2011
---------------------------------------------------------------------------------

[Jim Gettys'](http://en.wikipedia.org/wiki/Jim_Gettys) Google Tech Talk.
This is a very detailed look into Jim's discovery of the problem, as
well as a full early description of the problem.
[YouTube](http://www.youtube.com/watch?v=qbIozKVz73g)

Fred Baker (of CISCO) explains bufferbloat at LACNIC, July 2012 (Español only video)
------------------------------------------------------------------------------------

[Obesity, it's not just a human
problem](http://www.youtube.com/watch?v=uQ9ziQg_1zU)

Van Jacobson (of Google) introduces the codel solution and the packet fountain analogy at the IETF84 conference, July-August 2012
---------------------------------------------------------------------------------------------------------------------------------

[Van
Jacobson](https://www.wired.com/2012/05/van-jacobson/)
speaking about [TCP, Congestion, and CoDel
cure](https://archive.org/details/video1_20191129). 
The quality of the video is sadly poor, and his slides
([here](https://www.ietf.org/proceedings/84/slides/slides-84-tsvarea-4.pdf)
) not in sync, but follow along, if you can.

IETF demo side-by-side of a normal cable modem vs fq\_codel
-----------------------------------------------------------

IETF: [Demonstration of web page load reduction
times](http://www.circleid.com/posts/20130418_bufferbloat_demo_see_how_much_faster_internet_access_can_be/)

Jesper Dangaard Brouer (of RedHat) leverage’s Van Jacobson's analogy
--------------------------------------------------------------------

in his [in depth look at codel - Have we found the cure for
Bufferbloat?](http://www.circleid.com/posts/20130506_video_have_we_found_the_cure_for_bufferbloat/)

Eric Dumazet (of Google) at the Linux Plumbers conference
---------------------------------------------------------

He (author of fq\_codel) takes a shot at explaining [How fq\_codel
works](https://web.archive.org/web/20191215012135/http://linuxplumbers.ubicast.tv/videos/codel-and-fq_codel-fighting-the-delays/)
(archived copy)

Stephen Hemminger's (of Vyatta) Bufferbloat from a Plumbers Point of view, 25 March 2013
----------------------------------------------------------------------------------------

Stephen has put together an increasingly high energy talk and
demonstrations about how [various queue theories
work](http://www.youtube.com/watch?v=y5KPryOHwk8) - in friendly
competition with Dave's talks...

Toke Høiland-Jørgensen
----------------------

-   [Steady state, fairness and transient behaviour of modern
    AQMs](https://web.archive.org/web/20150918205630/http://netseminar.stanford.edu/seminars/10_30_14.pdf)
    filmed on 20 October 2014 at: [Stanford netseminar](https://web.archive.org/web/20150907224344/http://netseminar.stanford.edu/2014-index.html) (archived copies) |
    [watch](https://www.youtube.com/watch?v=kePhqfKA3SM)

Dave T&auml;ht's "Water Videos", November 2012
----------------------------------------------

Dave T&auml;ht (Hindmost, Bufferbloat.net) gave a lecture at the
University of Modena in late November 2012, where he managed to cover 30
years of network queueing theory in 80 minutes. Here are selected video
segments from the lecture showing various queueing techniques. Full rate
video (.mp4), an .mp3 of the audio, and the .odp presentation were
published at teklibre.com, which no longer hosts them. An [archived
listing](https://web.archive.org/web/20130508023100/http://www.teklibre.com/~d/talks/video/)
of that directory remains, but no archived copies of the video files
could be found; the segments are still on YouTube below. There is also a [PDF
version of the
slides](https://web.archive.org/web/20160405184212/http://www.bufferbloat.net/attachments/download/147/Not_every_packet_is_sacred-Fixing_Bufferbloat_Codel_Fq_Codel.pdf)
(archived copy).

-   **Bufferbloat \#1/TCP 101**\
    [YouTube](http://www.youtube.com/watch?v=KD5TwLQnq_8)
-   **Bufferbloat \#2/Tail-drop queueing**\
    [YouTube](http://www.youtube.com/watch?v=PgFcqRMDqlk)
-   **Bufferbloat \#3/FIFO, RED, Blue, and Fair Queueing**\
    [YouTube](http://www.youtube.com/watch?v=Y9xJbwb28Zc)
-   **Bufferbloat \#4/Wifi, Netalyzr, SFQ, SFQRED**\
    [YouTube](http://www.youtube.com/watch?v=ol_BcKA9Ohg)
-   **Bufferbloat \#5/CoDel and Drop Head Queueing**\
    [YouTube](http://www.youtube.com/watch?v=R8Esi0zjNdE)
-   **Bufferbloat \#6/More details on FQ-Codel**\
    [YouTube](http://www.youtube.com/watch?v=bi-jumVNVGk)
-   **Bufferbloat \#7/Questions and Answers**\
    [YouTube](http://www.youtube.com/watch?v=JFH5fGNzBJU)

Dave T&auml;ht's "FQ\_codel World Tour", March-June 2013
--------------------------------------------------------

Dave then went on a world tour to try and find ways of explaining the
fq\_codel solution to bufferbloat in depth, to a variety of audiences.

-   Stanford: [Inside Codel and FQ
    Codel](https://web.archive.org/web/20130507124635/http://netseminar.stanford.edu/)
    (archived copy)
-   MIT: [What's wrong with
    wifi?](http://www.youtube.com/watch?v=Wksh2DPHCDI&feature=youtu.be)
-   The Gathering: [How to really fix your
    lag](https://web.archive.org/web/20130426015205/http://technet.gathering.org/2013/03/31/tg13-preso/)
    (archived copy)
-   RIPE 66: [CeroWrt against an uncaring
    Universe](https://ripe66.ripe.net/archives/video/1200/)
-   UKNOF 25: [Beating Bufferbloat with
    fq\_codel](http://www.youtube.com/watch?v=quAaZKBHvs8)

Dave T&auml;ht's "Make-wifi-fast Tour", Jul - ?? 2015
-----------------------------------------------------

-   Battlemesh: How to make wifi fast again
    ([slides](https://battlemesh.org/BattleMeshV8/Agenda?action=AttachFile&do=get&target=battlemesh-make-wifi-fast.pdf);
    the YouTube video is now private)
-   Battlemesh: [Fixing IoT and the space
    program](https://www.youtube.com/watch?v=QWdL2Wu7M-8)


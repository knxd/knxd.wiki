## threading, rewriting

* rewrite to target pthreads or separate processes (low-level drivers) and libev++ (the rest). Boost::threads includes a "wait for one of N events" helper that really helps; the rest is just a matter of coding.

* get rid of all of these internal queues. They are useless. Exception: writing to external buses or interfaces.

* also add some pacing code when writing (bus bandwidth is limited, we don't want to send 100 read requests back-to-back when a client starts up).

* There's a lot of packet copying going on, much of which can be replaced with "const" (and refcounting).

## Address filtering

* physical addresses: time out if you don't see a device sending for _however long_

* 15.15.255 (the programming address) is special: don't cache for more than a second or so, because somebody might want to do bulk address assignment on multiple buses in parallel

* group addresses: ability to specify which buses get which group destinations

## Test! 

There's a rudimentary shell script for testing …

* "knxtool" has a bunch of features, all of which want testing

* There are multiple ways for more than one knxd to talk. Test them all.

* ipt: may or may not work (client as well as server)

## rpm.spec -- not everybody runs Debian

* See specific page on this subject
 

## See also:

* the list of open issues.
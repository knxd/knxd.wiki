## threading

* rewrite to target pthreads. Boost::threads includes a "wait for one of N events" helper that really helps; the rest is just a matter of coding.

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

* What's the status of libpthsem on RPM-based systems?

## See also:

* the list of open issues.

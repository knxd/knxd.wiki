knxd is a fork of eibd from the [bcuskd-0.0.5](https://www.auto.tuwien.ac.at/~mkoegler/index.php/bcusdk) which is no longer maintained.

Version 0.0.5 is a very stable and widely used version. So this version with some bugfixes and cleanup will become knxd-1.0.0.

# Development
## Milestone 1.0.0
* Build system: keep autoconf or switch to cmake?
* cleanup code base
 * which tools to install by default, which keep only as examples -> [List of Tools](ToolsExamples)
* allow for multiple L2 interfaces (in progress, multi_l2 branch)
 * cache physical addresses
 * unify "real" layer 2 hardware and tunnel/routing connections
## knxd parameters

### configuration file

Starting with v0.14, `knxd` supports using a configuration file instead of its long list of arguments.

The program `knxd_args` will, when called with `knxd`'s heap of command-line arguments, emit a config file that's equivalent to these arguments. You can redirect that to a file and then use `knxd ‹filename›`. (Actually, this is what happens behind the scenes when you call `knxd` the "old" way.)

If you start knxd via systemd, you can refer to your configuration file with the line `KNXD_OPTS=/etc/knxd.ini`in `/etc/knxd.conf`.

The config file format is described in `doc/inifile.rst`.

### General remarks
The order of parameters is crucial to knxd. Only a few parameters can be placed everywhere in the command line, and to avoid errors, these are treated here as if their position is fixed as it is with all the other parameters.

Though the one-letter abbreviations (POSIX style) are much less type work, the long parameter versions are more readable. `--error=9` is easier to understand than `-f 9` (in most languages, at least.).

Please note that POSIX parameters behave differently than the "long" versions:

- POSIX parameters can be concatenated: `-DTRS` is the same as `-D -T -R -S`
- POSIX parameters with arguments may omit a separator: `-f9` is ok, as well as `-f 9`.
- After a POSIX parameter with arguments the next parameter must be separated with space and new hyphen: `-f9 -t1023` is ok
- A long parameter is marked with two hyphens and requires separators before and after: `--Discovery --Server --layer2 ip:`
- A long parameter *can* be separated by an equal sign from its argument `--layer2=ip:` is ok (and even better readable)
- Parameters with an omitted optional argument cannot precede non-option arguments. `knxd` has alternate syntax for this: use `-b` or `--layer2`.

Two notation examples of the same parameters:
````
knxd -t1023 -u/tmp/knx ip:
knxd --trace=1023 --listen-local-file=/tmp/knx --layer2=ip:
````
If you frequently start knxd from the command line by hand, you will probably go for POSIX notation, as it is less typing. Otherwise I would recommend using the long versions.

### Structure of parametrization
The recommended structure of parameters is as follows:
````
knxd [global-section] [address-section] [cache-section] [multicast-server-section] [local-listener-section] [interface-sections]
````
Although all of the sections are optional, you need to have at least two kinds of interfaces for knxd to work as a router:
Either a multicast server or a local listener, *and* a (physical) interface.

The knxd help commands cannot be combined with the router syntax:
````
knxd --version|-?|--help|--usage
````
#### global-section
Global parameters change the behaviour of the knxd program itself, and do not modify any interface behaviour
````
-d, --daemon[=FILE]        start the programm as daemon. Output will be
                           written to FILE if given.
-p, --pid-file=FILE        write the PID of the process to FILE
-t, --trace=MASK           set trace flags (bitmask)
-f, --error=LEVEL          set error level
````

The `-t` and `-f` options may also be used as interface modifiers, changing logging flags for the next interface only. See below.

#### address-section
The KNX physical address of the knxd itself can be changed.
````
-e, --eibaddr=EIBADDR            set our EIB address to EIBADDR (default 0.0.1)
-E, --client-addrs=ADDRSTART:n   assign addresses ADDRSTART through ADDRSTART+n
                                 to clients
````
Starting with version 0.11, this address is *not* used for tunnelling clients, see [multicast-server-section].

#### cache-section
````
-c, --GroupCache           enable caching of group communication network
                           state
````
#### multicast-server-section
The multicast server section consists of two parts: `[server modifiers]` `server`

##### server modifiers
Server modifiers change the behaviour of the multicast server and must be given **before** the `--Server` parameter
````
--allow-forced-broadcast   Treat routing counter 7 as per KNX spec
                           (dangerous)
-n, --Name=SERVERNAME      name of the EIBnet/IP server (default is 'knxd')                               
-D, --Discovery            enable the EIBnet/IP server to answer discovery
                           and description requests (SEARCH, DESCRIPTION)
-R, --Routing              enable EIBnet/IP Routing in the EIBnet/IP server
-T, --Tunnelling           enable EIBnet/IP Tunneling in the EIBnet/IP server

````
##### server 
The `--Server` parameter **must** be used after the server modifiers.
````
-S, --Server[=ip[:port]]   starts an EIBnet/IP multicast server 
                          (default address:port 224.0.23.12:3671)
````
If the multicast server is used, there must only be one multicast server parameter given.
Be aware that having two knxd (or other) multicast routers in the same network leads to telegram loops, as both routers will forward the telegrams coming from the other router!

#### local-listener-section
Comparable to the multicast server, the local listener allows clients to connect to knxd. Unlike with the multicast server, the clients must directly connect to the knxd's computer, whereas the multicast server is reachable over its well-known multicast address.
````
-i, --listen-tcp[=PORT]    listen at TCP port PORT (default 6720)
-u, --listen-local[=FILE]  listen at Unix domain socket FILE (default
                           /run/knx)
````
You can define multiple TCP and/or UNIX socket listeners. If you need to listen to the old `/tmp/eib` socket, it's best to use a second `-u` option. A symlink will work also.

#### interface-sections
For each interface there are possible interface modifiers and a (physical) interface parameter. You may have multiple physical interfaces. As with the multicast server, the interface sections consist of two parts each: `[interface modifiers]` and `interface`
##### interface modifiers
````
-N, --no-monitor             the next Layer2 interface may not enter monitor
                             mode
--no-emi-send-queuing        wait for L_Data_ind while sending (for all EMI
                             based backends)
--no-tunnel-client-queuing   do not assume KNXnet/IP Tunneling bus
                             interface can handle parallel cEMI requests
--tpuarts-ack-all-group      tpuarts backend should generate L2 acks for all
                             group telegrams
--tpuarts-ack-all-individual
                             tpuarts backend should generate L2 acks for all
                             individual telegrams
--tpuarts-disch-reset        tpuarts backend should should use a full interface
                             reset (for Disch TPUART interfaces)
````

The `-t` and `-f` options may also be used as interface modifiers for local listeners.

##### interface
````
-b, --layer2=driver:[arg]  a Layer-2 driver to use (knxd supports more than
                           one)
````
##### Supported interface drivers are:

**ft12** connects over a *serial line* without any driver with the FT1.2 Protocol to a BCU 2

**ip** connects with the EIBnet/IP **Routing** protocol using the multicast address (supposedly to an EIBnet/IP gateway, or another knxd). The gateway must be configured to route the necessary addresses

**ipt** connects with the EIBnet/IP **Tunneling** protocol over an EIBnet/IP gateway. The gateway must be configured to route the necessary addresses

**iptn** is an old alias for **ipt** with a `nat=true` parameter. It connected with the EIBnet/IP **Tunneling** protocol over an EIBnet/IP gateway using **NAT mode**. You can't use this alias in the configuration file.

**bcu1s** connects using the PEI16 Protocol over a BCU to the bus (using an experimental user mode driver). It is no longer supported.

**tpuarts** connects to KNX using a TPUART (using a serial interface)

**usb** connects over a KNX USB interface (Famous HID-mode KNX interface)

**ncn5120** connects to KNX using an NCN5120 with 38400 baud and 8-bit mode.

**dummy** is a no-op driver, used for **testing** only

**tpuarttcp** and **ncn5120tcp** use the same driver as their non-TCP counterparts, but connect to a remote host (where, presumably, `socat` or a similar program connects them to a serial port).

Note that `-i`, `-u` and `-S` also act as interfaces. More specifically, they cause `knxd` to dynamically create a new interface each time a client connects to them. (`-R -S` also creates a "real" interface, for multicasting.) Thus, `-t` and `-f` flags can also be used.

knxd is a fork of eibd from the [bcuskd-0.0.5](https://www.auto.tuwien.ac.at/~mkoegler/index.php/bcusdk) which is no longer maintained.

# Features

KNX (or EIB) is a low-speed bus system for home or building automation. It's an established industry standard with many manufacturers and very good interoperability.

KNX messages can be transmitted
* on the physical bus wires which 99% of KNX devices use
* as multicast datagrams via IP
* as non-multicast datagrams, directed at a physical gateway
* using a TCP connection
* using a Unix socket

`knxd`'s main use is to relay KNX messages between these interfaces. It also supports the standard gateway discovery protocol and offers various methods to monitor messages, many of which are currently somewhat broken (for historical reasons).

# Usage

You might want to read the help text:

    $ knxd --help
    knxd -- a commonication stack for EIB/KNX
    (C) 2005-2015 Martin Koegler <mkoegler@auto.tuwien.ac.at> et al.
    Supported Layer-2 URLs are:
    ft12:/dev/ttySx
    ip:[multicast_addr[:port]]
    ipt:router-ip[:dest-port[:src-port[:nat-ip[:data-port]]]]]
    iptn:router-ip[:dest-port[:src-port]]
    bcu1s:/dev/ttySx
    tpuarts:/dev/ttySx
    usb:[bus[:device[:config[:interface]]]]
    ncn5120:/dev/ttySx
    dummy:
    
    ft12 connects over a serial line without any driver with the FT1.2 Protocol to
    a BCU 2
    
    ip connects with the EIBnet/IP Routing protocol over an EIBnet/IP gateway. The
    gateway must be configured to route the necessary addresses
    
    ipt connects with the EIBnet/IP Tunneling protocol over an EIBnet/IP gateway.
    The gateway must be configured to route the necessary addresses
    
    iptn connects with the EIBnet/IP Tunneling protocol over an EIBnet/IP gateway
    using NAT mode
    
    bcu1s connects using the PEI16 Protocol over a BCU to the bus (using an
    experimental user mode driver)
    
    tpuarts connects to the EIB bus over a TPUART (using a serial interface)
    
    usb connects over a KNX USB interface
    
    NCN5120 connects to the EIB bus over an NCN5120 with 38400 baud and 8-bit
    mode
    
    dummy is a no-op driver, used for testing
    
    Arguments are processed in order.
    Modifiers affect the device mentioned afterwards.
    
      --allow-forced-broadcast   Treat routing counter 7 as per KNX spec
                                 (dangerous)
      -b, --layer2=driver:[arg]  a Layer-2 driver to use (knxd supports more than
                                 one)
      -c, --GroupCache           enable caching of group communication network
                                 state
      -d, --daemon[=FILE]        start the programm as daemon. Output will be
                                 written to FILE if given
      -D, --Discovery            enable the EIBnet/IP server to answer discovery
                                 and description requests (SEARCH, DESCRIPTION)
      -e, --eibaddr=EIBADDR      set our EIB address to EIBADDR (default 0.0.1)
      -E, --client-addrs=ADDRSTART   assign addresses ADDRSTART through ADDRSTART+n
                                 to clients
      -f, --error=LEVEL          set error level
      -i, --listen-tcp[=PORT]    listen at TCP port PORT (default 6720)
      -n, --Name=SERVERNAME      name of the EIBnet/IP server (default is 'knxd')
          --no-emi-send-queuing  wait for L_Data_ind while sending (for all EMI
                                 based backends)
          --no-tunnel-client-queuing   do not assume KNXnet/IP Tunneling bus
                                 interface can handle parallel cEMI requests
      -N, --no-monitor           the next Layer2 interface may not enter monitor
                                 mode
      -p, --pid-file=FILE        write the PID of the process to FILE
      -R, --Routing              enable EIBnet/IP Routing in the EIBnet/IP server
      -S, --Server[=ip[:port]]   starts an EIBnet/IP multicast server
      -t, --trace=MASK           set trace flags (bitmask)
          --tpuarts-ack-all-group   tpuarts backend should generate L2 acks for all
                                 group telegrams
          --tpuarts-ack-all-individual
                                 tpuarts backend should generate L2 acks for all
                                 individual telegrams
          --tpuarts-disch-reset  tpuarts backend should should use a full interface
                                 reset (for Disch TPUART interfaces)
      -T, --Tunnelling           enable EIBnet/IP Tunneling in the EIBnet/IP server
                                
      -u, --listen-local[=FILE]  listen at Unix domain socket FILE (default
                                 /tmp/eib)
      -?, --help                 Give this help list
          --usage                Give a short usage message
      -V, --version              Print program version
    
Options are parsed in order. Those which look like they might affect a specific interface probably do; they affect the _next_ interface that's set up with `-b`. The same warning appllies to knxd's debugging state.

## Globals

Every device in a KNX system requires a physical address, and `knxd` is no exception. On a simple bus system with no filtering or routing gateways you can use any free address; check your installation's documentation (which you'll need anyway). The default is `0.0.1` which usually works, except when it doesn't. Use `-e 1.2.3` to change it.

Programs which talk to `knxd` are essentially KNX devices, so they may need their own address. The default is to re-use knxd's physical address, which doesn't work very well. Use `-E 1.2.3:10` to tell knxd that addresses 1.2.3 through 1.2.12 are available for assignment to its clients.

## Interfaces

Keep in mind that `knxd` is a router; therefore you need at least two interfaces, otherwise you can't route anything.

### Physical Interfaces

You specify a physical interface with `-b layer-2-URL`. Example: `-b tpuarts:/dev/ttyACM0`.
Ask whoever gave or sold you your interface if you're not sure which driver to use.

You may or may not need to use any interface-specific options.

### Network interfaces

#### Local server

The `-i` and `-u` options tell knxd to accept client connections on a specific IP or Unix socket. You want one or both of these if you have client programs which specifically talk to `knxd`. This includes the tools, examples and language bindings which come with knxd.

#### Multicast server

The `-S` option starts a multicast server; the default is port 3671 on address 224.0.23.12. Most likely, you really want options `-R -S` so that knxd actually routes multicast data. This is the network mode ETS uses when you attach to an interface. Note that multicast packets get blocked by some WLAN APs.

#### Tunneling server

`-T -S` starts a UDP-based server to which clients can connect. This is the network mode ETS uses if you attach to a specific host. Most likely, you really want `-n HOSTNAME -D -T -R -S`.

#### Multicast client

The `-b ip:` option also connects to multicast; however, it just treats the multicast address like a glorified KNX wire with no bells and whistles. Use this if some other device (knxd or otherwise) provides the server features.

Some older and/or buggy WLAN gateways don't forward multicast data.

#### Non-Multicast client

Use `-b ipt:your-knx-gateway` or `-b iptn:your-knx-gateway`. depending on whether you need address translation.

Some older KNX/IP interfaces don't really work with this method. It's recommended to use multicast wherever possible.

### Single-server mode

With the exception of multicast, technically a server is not an interface – it creates a new one for every connecting client. Thus, starting `knxd -u` or `knxd -TS` just to facilitate a couple of clients to talk to each other (i.e. not using any other interface option) makes sense – in theory. However, in actual practice this is a configuration error. If you really intent to run knxd that way, you need to add a `dummy:` interface.

## Debugging et al.

Use `-t 0xffc -f 9` if you want to watch in excruciating detail what `knxd` is doing.

There are two ways to monitor bus messages with `knxtool`.

* The "vbusmonitor" modes hook into the router and get a copy of every message.

  This is probably the mode you want.

* The "busmonitor" modes detach your physical interface and send every bus message to the monitor.

  This mode is disruptive: the interface will not participate in routing KNX messages while you're monitoring it. Currently, the only way to tell `knxd` which interface you want to affect is to add the `-N` option in front of every interface you do *not* want to monitor.

# Development
## Milestone 1.0.0
* cleanup code base
 * which tools to install by default, which keep only as examples -> [List of Tools](ToolsExamples)
* add more tests
* add documentation

## Milestone 1.2
* replace pthsem
 * libev seems sufficient

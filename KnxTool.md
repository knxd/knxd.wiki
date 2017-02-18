# KnxTool


is a command line program to communicate with the knxd.

# Usage

You might want to read the list of functions included:

    $ k**nxdtool** list

Examples

Busmonitor, Knxd is running on a another device (Raspery pi, PC...):

    $ **knxtool** busmonitor1 ip:192.168.178.103
    $ LPDU: BC 11 17 00 19 E1 00 81 3C :L_Data low from 1.1.23 to 0/0/25 hops: 06 T_DATA_XXX_REQ A_GroupValue_Write (small) 01 
    $ LPDU: CC :ACK

Stop with "ctrl c"


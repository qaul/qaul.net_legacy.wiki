Frequently Asked Questions
==========================

### Which range can 1 hop cover?

This depends a lot on the antenna's, the transmit power, obstacles between the antennas, 
the humidity of the atmosphere and last but not least on other wifi networks conflicting
with the same wifi channel. (There are only 3 none overlapping wifi channels 
in the 2.4 Ghz band.)

Usually two mobile devices connect well between 40m - 100m ...

![](http://qaul.net/img/reichweite.gif)


### Which coverage you think can a qaul network have?

Theoretically there are over 16 Million addresses in the 10.XXX.XXX.XXX address space 
that qaul.net uses at the moment.

The biggest wifi mesh network known by me is the Athen Wireless Metropolitan Network with 
over 2000 nodes.

[Map of the Athens Wireless Metropolitan Network](http://wind.awmn.net/?page=gmap)


### Why does qaul.net need root rights?

The main reason is the routing protocol OLSR. OLSR writes the routes directly into the 
systems routing table. This requires root rights on every device.
But other tasks need root rights too. The captive portal requires protected ports for 
DHCP, DNS, HTTP and the configuration of the firewall.

Except on Windows, the program qaul.net is executed with user rights and only the routing 
and the port forwarding run within root rights.

Under Windows 7 qaul.net runs under administrative rights. 

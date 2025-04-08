# Lab Goal
This lab requires the setup of two LANs and prove that they are able to successfully ping each other with IPv6 addresses. 


# Lab Diagram

![image](https://github.com/user-attachments/assets/235d8ab3-b39a-47ce-a7f2-d910ff11b960)

Some requirements for the lab:
* 2620:E4:C000::/64 assigned prefix to Champlain College
* 2001:1890:139D::/64 assigned prefix to Middlebury College
* 1800:2200:185::/64 is the network used by the ISP, VTEL, to connect Champlain and Middlebury.

# Configurations

Champlain College Router: 
```
enable
config t
ipv6 general-prefix champ-pre 2620:E4:C000::/64
interface FastEthernet 0/1
no shutdown
ipv6 address 2620:E4:C000::1/64
ipv6 unicast-routing
interface FastEthernet 0/1
ipv6 rip process1 enable
interface FastEthernet 0/0
ipv6 address autoconfig
no shutdown
ipv6 rip process1 enable
```

Middlebury Router:
```
enable
config t
ipv6 general-prefix mid-pre 2001:1890:139D::/64
interface FastEthernet 0/1
no shutdown
ipv6 address 2001:1890:139D::1/64
ipv6 unicast-routing
interface FastEthernet 0/1
ipv6 rip process1 enable
interface FastEthernet 0/0
ipv6 address autoconfig
no shutdown
ipv6 rip process1 enable
```

VTEL ISP Router:
```
enable
config t
ipv6 general-prefix vtel-pre 1800:2200:185::/64
interface FastEthernet 0/0
no shutdown
ipv6 address 1800:2200:185::/64 eui-64
ipv6 unicast-routing
interface FastEthernet 0/0
ipv6 rip process1 enable
# Exit config mode and run show ipv6 interface brief
```

Finally, make sure to go to Desktop-IP configuration and click Auto-Config under IPv6 for both the Champlain & Middlebury Hosts.

# IPv6 Route
Output from "show ipv6 route" command on all 3 routers 
# Lab Overview
This lab will require me to design and build a small enterprise network in Packet Tracer for a small healthcare facility. 

# Pre-Lab: Auto Save
1. Open Packet Tracer and go to - Options - Preferences - Miscellaneous
2. Set Auto File Backup Interval to 1 minute
3. Save your workspace as NET-330-Lab-5-1-name
   - Need to save the file before auto backup starts working

# Planning the IP Address & Subnet Scheme

Network: 10.14.0.0/8 
* The network 10.14.0.0/8 has 16777214 hosts.
* My subnets need 1200 hosts.


| Name | Hosts Needed | Hosts Available | Unused hosts | Network Address | Slash | Mask | Usable Range | Broadcast | VLAN |
| ---- | ------------ | --------------- | ------------ | --------------- | ----- | ---- | ------------ | --------- | ---- |
| Clinic | 300 | 510 | 210 | 10.14.0.0 | /23 | 255.255.254.0 | 10.14.0.1 - 10.14.1.254 | 10.14.1.255 | 100 |
| Visitor | 300 | 510 | 210 | 10.14.2.0 | /23 | 255.255.254.0 | 10.14.2.1 - 10.14.3.254 | 10.14.3.255 | 200 |
| Office | 300 | 510 | 210 | 10.14.4.0 | /23 | 255.255.254.0 | 10.14.4.1 - 10.14.5.254 | 10.14.5.255 | 300 |
| Default (aka Admin) | 150 | 254 | 104 | 10.14.6.0 | /24 | 255.255.255.0 | 10.14.6.1 - 10.14.6.254 | 10.14.6.255 | 1 |
| Counseling | 150 | 254 | 104 | 10.14.7.0 | /24 | 255.255.255.0 | 10.14.7.1 - 10.14.7.254 | 10.14.7.255 | 400 |


# Design the Network

_****Create Border/Distribution, Core, and Edge boundaries****_: 
* Use the line feature in Packet Tracer
* Note: we will be using 1 Distribution area in this lab for simplicity, and the single Distribution Switch/Router is also the Border Router

_**Edge**_: 
* North Wing switch, South Wing switch, and Counseling Center switch (South Wing)
* Use 2960's switches

**_Core_**: 
* North-Core, South-Core, and Data-Center-Core switches
* Use 2960's switches
* Add 2 servers to the core - one will be for DNS and one for DHCP

_**Border/Distribution**_: 
* Hospital Router (Use 3560 Multilayer Switch)

![image](https://github.com/user-attachments/assets/b5d94b87-5ffe-41e3-9528-a26081835ae4)

# Configure the Network

## Configure Hospital Router

Add VLANs to router:
```
enable
configure terminal
vlan 100
name Clinic

vlan 200
name Visitor

vlan 300
name Office

vlan 400
name Counseling
```

Enable Routing:
```
enable
configure terminal
ip routing
interface vlan 100
ip address 10.14.0.1 255.255.254.0
exit

ip routing
interface vlan 200
ip address 10.14.2.1 255.255.254.0
exit

ip routing
interface vlan 300
ip address 10.14.4.1 255.255.254.0
exit

ip routing
interface vlan 1
ip address 10.14.6.1 255.255.255.0
no shutdown
exit

ip routing
interface vlan 400
ip address 10.14.7.1 255.255.255.0
exit

```

Configure trunk ports to connect to core switches
```
interface range FastEthernet 0/1-3
switchport trunk encapsulation dot1q
switchport mode trunk
switchport trunk allowed vlan add 1
switchport trunk allowed vlan add 100
switchport trunk allowed vlan add 200
switchport trunk allowed vlan add 300
switchport trunk allowed vlan add 400
```

Save configuration to startup 
```
exit
copy running-config startup-config
```

## Configure North-_Core_ Switch (can copy to South Later)

Add VLANS
```
enable
configure terminal
vlan 100
name Clinic

vlan 200
name Visitor

vlan 300
name Office

vlan 400
name Counseling
```

Configure trunk ports to connect router and edge switch

```
enable
configure terminal
interface FastEthernet0/1
switchport mode trunk
switchport trunk allowed vlan add 100
switchport trunk allowed vlan add 200
switchport trunk allowed vlan add 300
switchport trunk allowed vlan add 1
switchport trunk allowed vlan add 400
```

## Configure North Wing _Edge_ Switch (can copy to South later)
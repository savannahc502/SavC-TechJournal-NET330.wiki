# Lab Introduction
This lab builds on the [previous lab](https://github.com/savannahc502/SavC-TechJournal-NET330/wiki/Build-a-Network-Challenge) to include Border Gateway Protocol (BGP) into the enterprise. 

# Starting Diagram

Foster 202 was configured in the last lab. Now the rest of the enterprise needs to be configured. 

![image](https://github.com/user-attachments/assets/8179cc81-a278-4856-b318-95e7149bcdb0)

# BGP Configurations 
The goal is to use BGP to extend network connectivity to a Partner Network and a Customer Network

Vermont ISP:
```
enable
config t
hostname vermont-isp
interface FastEthernet 0/0
ip address 192.168.1.1 255.255.255.252
no shutdown
interface FastEthernet 0/1
ip address 192.168.2.1 255.255.255.252
no shutdown
router bgp 1010
neighbor 192.168.2.2 remote-as 3033
neighbor 192.168.1.2 remote-as 2054
network 192.168.1.0 mask 255.255.255.252
```

BTV Router:
```
enable
configure t
interface FastEthernet0/1
ip address 192.168.2.2 255.255.255.0 
ip route 0.0.0.0 0.0.0.0 192.168.2.1
router bgp 3033
neighbor 192.168.2.1 remote-as 1010
redistribute ospf 1
network 192.168.2.0 mask 255.255.255.252
```

Pacific ISP:
```
enable
config t
hostname pacific-router
interface FastEthernet 0/0
ip address 192.168.1.2 255.255.255.252
no shutdown
interface FastEthernet 0/1
ip address 192.168.3.1 255.255.255.252
no shutdown
interface Serial 0/1/0
ip address 192.168.4.1 255.255.255.252
no shutdown
router bgp 2054
neighbor 192.168.1.1 remote-as 1010
neighbor 192.168.3.2 remote-as 34908
neighbor 192.168.4.2 remote-as 5132
network 192.168.3.0 mask 255.255.255.252
network 192.168.4.0 mask 255.255.255.252
```

Customer Router:
```
enable
config t
hostname customer-router
interface FastEthernet 0/0
ip address 10.200.24.1 255.255.255.0
no shutdown
interface Serial 0/1/0
ip address 192.168.4.2 255.255.255.252
no shutdown
router bgp 5132
neighbor 192.168.4.1 remote-as 2054
network 10.200.24.0 mask 255.255.255.0
```

Partner-Router:
```
enable
config t
hostname partner-router
interface FastEthernet 0/0
ip address 192.168.3.2 255.255.255.252
no shutdown
interface FastEthernet 0/1
ip address 10.15.6.1 255.255.255.0
no shutdown
router bgp 34908
neighbor 192.168.3.1 remote-as 2054
network 10.15.6.0 mask 255.255.255.0
```

All PCs should be able to communicate with each other! 
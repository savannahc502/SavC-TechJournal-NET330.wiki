# Lab Introduction
This lab requires the use of packet tracer to build a small enterprise with full connectivity. It uses concepts from previous labs. While very similar, it does not provide specific instructions or step-by-steps to meet the requirements. Instead, I have to rely on what I have learned and my prior notes. 

Additionally, this lab provides the needed setup to complete the [second lab of the week](https://github.com/savannahc502/SavC-TechJournal-NET330/wiki/Build-a-Network-Challenge:-Adding-BGP) that adds BGP to the enterprise. 

# Starting File Diagram
![image](https://github.com/user-attachments/assets/70f7f2c8-1016-415d-8b33-7cace6ae9ef9)

# Configurations 
Most configurations were completed before the lab was given. I had to complete routing and VLAN setup, including OSPF tables. 

BTV Router
```
enable
configure t
hostname btv-router
interface FastEthernet 0/0
ip address 172.16.10.1 255.255.255.0
no shutdown
interface Serial 0/1/0
ip address 172.16.0.1 255.255.255.252
no shutdown

router ospf 1
default-information originate
network 172.16.10.0 0.0.0.255 area 0
network 172.16.0.0 0.0.0.3 area 0
```

MTL Router:
```
enable
configure t
hostname mtl-router
interface FastEthernet 0/0
ip address 172.16.20.1 255.255.255.0
no shutdown
interface Serial 0/1/0
ip address 172.16.0.2 255.255.255.252
no shutdown

exit
router ospf 1
network 172.16.20.0 0.0.0.255 area 0
network 172.16.0.0 0.0.0.3 area 0
```

BTV Multilayer Switch: 
```
enable
configure t
hostname btv-multilayer-switch
ip routing
interface vlan 1
no shutdown
interface vlan 5
no shutdown
ip address 172.16.5.1 255.255.255.0
interface vlan 6
no shutdown
ip address 172.16.6.1 255.255.255.0
interface vlan 10
no shutdown
ip address 172.16.10.2 255.255.255.0

interface range FastEthernet 0/2
switchport acess vlan 5
interface range FastEthernet 0.6
switchport access vlan 6
interface range FastEthernet 0/1
switchport access vlan 10

router ospf 10
network 172.16.5.0 0.0.0.255 area 0
network 172.16.6.0 0.0.0.255 area 0
network 172.16.10.0 0.0.0.255 area 0
```

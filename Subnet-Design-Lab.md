# Subnetting Table

Below is the subnetting table I created for this hypothetical school, ordered by hosts needed. The starting network address is 10.9.0.0/16. Provided to me was the VLAN number, VLAN Name, and hosts needed. 

| VLAN | VLAN_NAME | Hosts Needed | Network | Netmask | Router Address | 
| ---- | --------- | ------------ | ------- | ------- | -------------- |
| 200 | StuWireless | 900 | 10.9.0.0/22 | 255.255.252.0 | 10.9.0.1/22 |
| 210 | FSWireless | 650 | 10.9.4.0/22 | 255.255.252.0 | 10.9.4.1/22 |
| 110 | Student | 450 | 10.9.8.0/23 | 255.255.254.0 | 10.9.8.1/23 |
| 1 | Management (Default)| 250 | 10.9.10.0/24 | 255.255.255.0 | 10.9.10.1/24 |
| 100 | FacStaff | 200 | 10.9.11.0/24 | 255.255.255.0 | 10.9.11.1/24 |
| 130 | StuLab1 | 35 | 10.9.12.0/26 | 255.255.255.192 | 10.9.12.1/26 |
| 140 | StuLab2 | 35 | 10.9.12.64/26 | 255.255.255.192 | 10.9.12.65/26 |

# Networking in Packet Tracer
Building the subnetted enterprise above in Packet Tracer. 

## VLAN Assignments on Edge Switches
Add the 100 FacStaff and 110 Student VLANs to all Edge Switch's VLAN Database
```
east-ew-01>enable
east-ew-01#configure terminal
east-ew-01 (config) #vlan 100
east-ew-01 (config-vlan)# name FacStaff
east-ew-01 (config-vlan)# vlan 110
east-ew-01 (config-vlan)# name Student
``` 

Add the 130 StuLab1 VLAN just to the East-02 Switch VLAN Database
```
east-esw-02>enable
east-ew-01#configure terminal
east-esw-02 (config)# vlan 130
east-esw-02 (config-vlan)# name StuLab1
```

Add the 140 StuLab2 VLAN just to the West-02 Switch VLAN Database
```
west-esw-02>enable
west-esw-02#configure terminal
west-esw-02 (config)# vlan 140
west-esw-02 (config-vlan)# name StuLab2
```

## VLAN Port Assignments

Useful Commands:
```
(config)interface range FastEthernet 0/x-y (let's you configure multiple ports at one time)
(config-if-range)switchport access vlan x (defines the vlan for all ports in the range)
```

Goals:
* All edge switches assigned VLAN 100 (FacStaff) on ports 4-12 
* All edge switches assigned VLAN 110 (Student) on ports 13-20
* East-Edge-02 assigned VLAN 130 (Lab1) on ports 21-24
* West-Edge-02 assigned VLAN 140 (Lab2) on ports 21-24

Example on East-Edge-02
```
east-esw-02>enable
east-ew-01#configure terminal
east-esw-02 (config)# interface range FastEthernet0/4-12
east-esw-02 (config-if-range)# switchport access vlan 100
east-esw-02 (config-if-range)# exit
east-esw-02 (config)# interface range FastEthernet0/13-20
east-esw-02 (config-if-range)# switchport access vlan 110
east-esw-02 (config-if-range)# exit
east-esw-02 (config)# interface range FastEthernet0/21-24
east-esw-02 (config-if-range)# switchport access vlan 130
east-esw-02 (config-if-range)# exit
```

## VLAN End Device Configurations

To Do:
* Assign FacStaff PC's IP's from VLAN 100 (make sure netmask and gateway are correct)
* Assign Student PC's IP's from VLAN 110
* Assign Lab PC's appropriate IP's
* Connect devices with Copper to appropriate ports
  - End Devices should be connected to a Fa/0 port that was programmed to match their VLAN
    - Look to the subnetting table for help

![image](https://github.com/user-attachments/assets/c70816db-eb90-48c6-944b-ceb0eeb20249)

Verification that Step 1 is complete:
* Ping devices on same vlan and same switch
* Not able to ping different vlans or different switch

## Configure Trunking
1. Configure [trunk ports](https://github.com/savannahc502/SavC-TechJournal-NET215/wiki/Week-11-Preview%3A-DNS-and-VLANS#configuring-vlans-video) for Core switches
   * Add vlans 100, 110, 130, and 140 to the vlan database on Core Switches
   * Configure FastEthernet 0/1 and 0/2 as trunk ports for the appropriate vlans

```
east-csw-01>enable
east-csw-01#configure terminal
east-csw-01 (config)#vlan 100
east-csw-01 (config-vlan)#name FacStaff
east-csw-01 (config-vlan)#vlan 110
east-csw-01 (config-vlan)#name Student
east-csw-01 (config-vlan)#vlan 130
east-csw-01 (config-vlan)#name StuLab1
east-csw-01 (config-vlan)#vlan 140
east-csw-01 (config-vlan)#name StuLab2
east-csw-01 (config-vlan)#end
```

```
east-csw-01#configure terminal
east-csw-01 (config)#interface FastEthernet0/1
east-csw-01 (config-if)#switchport trunk encapsulation dot1q
east-csw-01 (config-if)#switchport mode trunk
east-csw-01 (config-if)#switchport trunk allowed vlan add 100
east-csw-01 (config-if)#switchport trunk allowed vlan add 110
east-csw-01 (config-if)#switchport trunk allowed vlan add 130
east-csw-01 (config-if)#switchport trunk allowed vlan add 140
```


2. Configure trunk ports for Edge switches
   * Configure FastEthernet 0/1 as trunk port for the appropriate vlans

```
east-ew-01>enable
east-ew-01#configure terminal
east-ew-01 (config)#interface FastEthernet0/1
east-ew-01 (config-if)#switchportmode trunk
east-ew-01 (config-if)#switchport trunk allowed vlan add 100
east-ew-01 (config-if)#switchport trunk allowed vlan add 110
east-ew-01 (config-if)#switchport trunk allowed vlan add 130
east-ew-01 (config-if)#switchport trunk allowed vlan add 140
```

## Connect Edge Switches to Core
Create Cross-over cable connection between edge switch and core switch trunk ports
* Verification: You should now be able to ping between two systems on the same VLAN on different switches
  * Still WILL NOT be able to ping from one VLAN to a completely different VLAN though! 

![image](https://github.com/user-attachments/assets/29f9656c-075c-481c-8e9f-d583ee165576)


## Enable Routing 
The Core Switches are multi-layer and can route. We will use the EAST-Core Switch as the Router. 
1. Enable routing on the East-Core Switch
2. Assign the router (default gateway) addresses from the table in step 1 to:
   * VLANs 100, 110, 130, 140 in East-Core Switch

Useful Commands:
```
(config)ip routing (turns on routing on multilayer switches)
(config)interface vlan 100 (brings you into vlan interface config mode)
(config-if)ip address 10.25.100.1 255.255.255.0 (set the ip address of 10.25.100.1 for vlan 100 on a routing switch)
NOTE: This only needs to be set on the router-switch acting as the gateway for the vlan
```

```
east-csw-01>enable
east-csw-01#configure terminal
east-csw-01 (config)#ip routing
east-csw-01 (config)#interface vlan 100
east-csw-01 (config-if)#ip address 10.9.11.1 255.255.255.0
east-csw-01 (config-if)#exit

east-csw-01 (config)#interface vlan 110 
east-csw-01 (config-if)#ip address 10.9.8.1 255.255.254.0
east-csw-01 (config-if)#exit

east-csw-01 (config)#interface vlan 130 
east-csw-01 (config-if)#ip address 10.9.12.1 255.255.255.192
east-csw-01 (config-if)#exit

east-csw-01 (config)#interface vlan 140
east-csw-01 (config-if)#ip address 10.9.12.65 255.255.255.192
east-csw-01 (config-if)#exit
```

Verification: You should now be able to ping between two systems on different VLANs in EAST 

## Enable Routing 
Configure Gigabit Ethernet 0/1 on _**both East and West core**_ switches as trunk ports for defined vlans
* Copper "cross-over" connector to connect those trunk ports

```
east-ew-01>enable
east-ew-01#configure terminal
east-ew-01 (config)#interface GigabitEthernet0/1
east-ew-01 (config-if)#switchport trunk encapsulation dot1q
east-ew-01 (config-if)#switchport mode trunk
east-ew-01 (config-if)#switchport trunk allowed vlan add 100
east-ew-01 (config-if)#switchport trunk allowed vlan add 110
east-ew-01 (config-if)#switchport trunk allowed vlan add 130
east-ew-01 (config-if)#switchport trunk allowed vlan add 140
```

Verification: You should be able to ping between all devices!

![image](https://github.com/user-attachments/assets/669cfaed-3f15-4b18-bf4c-99e594e0a196)

# Commands Table

| **Task** | **Device** | **Command** |
|---|---|---|
| **Enable Privileged EXEC Mode** | Both | `enable` |
| **Enter Global Configuration Mode** | Both | `configure terminal` or `config t` |
| **Create VLANs** | Switch | `vlan <vlan-id>`<br>`name <vlan-name>` |
| **Enter Interface Configuration Mode** | Both | `interface FastEthernet <interface-number>` |
| **Set Access Port** | Switch | `switchport mode access`<br>`switchport access vlan <vlan-id>` |
| **Set Trunk Port** | Switch | `switchport mode trunk`<br>`switchport trunk encapsulation dot1q`<br>`switchport trunk allowed vlan add <vlan-id>` |
| **Configure Interfaces in Ranges** | Switch | `interface range FastEthernet <range>`<br>`switchport mode access`<br>`switchport access vlan <vlan-id>` |
| **Enable Routing** | Router | `ip routing` |
| **Set VLAN Interface IP Address** | Switch | `interface vlan <vlan-id>`<br>`ip address <ip-address> <subnet-mask>` |
| **Exit Configuration Mode** | Both | `exit` |
| **Add VLAN to Core Switches** | Switch | `vlan <vlan-id>`<br>`name <vlan-name>` |

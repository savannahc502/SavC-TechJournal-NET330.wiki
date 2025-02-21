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

## Configure North Wing _Edge_ Switch (can copy to South and Counseling later)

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


Steps: 
* Assign 6 ports to Clinic
* Assign 4 ports to Visitor
* Assign 6 ports to Office
* No specification for Counseling and Default

```
enable
configure terminal
interface range FastEthernet0/2-7
switchport access vlan 100
exit

interface range FastEthernet0/8-11
switchport access vlan 200
exit

FastEthernet0/12-17
switchport access vlan 300
exit

FastEthernet0/18-20
switchport access vlan 400
exit

FastEthernet0/21-23
switchport access vlan 1
exit
```

Configure trunk port to connect core switch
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

## Configure Data-Center-Core switch

Only uses VLAN 1 (so minimal config required)
Connect Data-Center-Core to Router (Trunk not required on either side)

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


## Configure DHCP Server

[Previous Documentation](https://github.com/savannahc502/SavC-TechJournal-NET330/wiki/DHCP-Server-in-Packet-Tracer)

Steps: 
* Assign DHCP server proper address
* Create DHCP pools for the client VLANs
* Remember to turn DHCP Service "On" in the PT services window
* Connect server to Data Center Core switch
* To get DHCP working - don't forget "Helper"


On Data Center Core Switch:
```
interface range FastEthernet0/2-4
switchport access vlan 100
```

Rename the server to DHCP-01
* Go to the Services tab and enable DHCP
  - Services > DHCP > Service > "On"
* Change the Start Address of serverPool to 100 in the last octet
  * serverPool is the Default Pool and cannot be removed.
  * I will use this pool for VLAN 1 Default/Admin.

>[!WARNING]
> Since the DHCP server is attached to a switch, it needs a default gateway and server IP address assigned to it. 

>[!NOTE]
> Server IP address from your default VLAN: 10.14.6.2/24 | Gateway 10.14.6.1/24

>[!WARNING]
> Make sure that the connection between the Data-Center-Core and the DHCP server is a trunk connection

DHCP VLAN Pools
VLAN pools allow the DHCP to automatically assign IPs to machines according to their VLAN.

Create a Pool for each of the VLANS (besides VLAN 1) 
* Default gateway is the router address for that VLAN 
* Leave DNS at 0.0.0.0
* Start IP address -the first IP that you want to assign
* Subnet Mask for that VLAN- get this correct!
* Maximum Users - set this close to the requirements in your Subnet Table
* TFTP leave at 0.0.0.0

![image](https://github.com/user-attachments/assets/67f30e3e-8325-4988-855c-c280deb415ca)


Helper Address on the Router:
```
configure terminal
interface vlan 100
ip helper-address 10.14.6.2

interface vlan 200
ip helper-address 10.14.6.2

interface vlan 300
ip helper-address 10.14.6.2

interface vlan 400
ip helper-address 10.14.6.2

interface vlan 1
ip helper-address 10.14.6.2
```

## Configure Clients

* You should now have DHCP working so it should be easy
* Make sure connecting to the correct ports for the VLAN
* Go into the configuration of the PCs and change the Gateway and IP Address from static to DHCP
* All of the systems should be able to ping each other.


### Deliverable: Screenshot of a PC with proper DHCP address (config page in PT)

![image](https://github.com/user-attachments/assets/d67eabe2-b7f8-4e52-b010-450d99463817)

### Deliverable: Screenshot of PC's on different subnets pinging one another

![image](https://github.com/user-attachments/assets/c4601dfb-0817-46c9-9844-d11ce5dd6a13)


### Deliverable: North PC pinging South PC

![image](https://github.com/user-attachments/assets/f132c879-19bd-4299-8aa2-ea33ecb6442e)

## Configure DNS

In Configurations of DNS Server:
* Change Hostname to DNS-01
* Server IP: 10.14.6.3/24 
* Gateway: 10.14.6.1/24

On Data Center Core Switch:
* Setup FastEthernet0/x as a trunk 
* Connect the DNS Server to that port on the Data Center Core Switch

Go to the Services tab and enable DHCP
* Services > DNS > DNS Service > "On"

Setup A Records for the DNS and DHCP servers: 

![image](https://github.com/user-attachments/assets/514f9fe4-8104-49cb-9647-9c70d25801cd)

Update DHCP server to assign DNS server to clients: 

![image](https://github.com/user-attachments/assets/2763ced2-62f2-4ad7-9421-daa33764b4fb)


### Deliverable

Verify that clients can resolve server IP's

![image](https://github.com/user-attachments/assets/b5286a76-073c-4f46-b626-95bbb36e39ca)

## Bonus Activities
1 & 2. Finish South Wing & Configuring Counseling Center Edge Switch and clients

![image](https://github.com/user-attachments/assets/43937e6d-955d-4848-a501-298bce3b4633)

3. Add additional servers to data center (web...) and configure DNS records

![image](https://github.com/user-attachments/assets/ba59cf0e-3028-47cf-9d39-73924176b034)


## Final Workspace

![image](https://github.com/user-attachments/assets/d8214daf-dbdd-4506-bc12-6ea98b7f6dee)


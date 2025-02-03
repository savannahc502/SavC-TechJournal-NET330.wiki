# Lab Prep
This lab is a continuation of the [Subnet Design Lab](https://github.com/savannahc502/SavC-TechJournal-NET330/wiki/Subnet-Design-Lab) and will require use of the Packet Tracer file built in that lab. 

## Configurations
We will be adding a server directly to the East-Core-Switch on the Mgmt VLAN (vlan 1). Using the "End Devices" objects, drag a Generic Server (3rd from left) to the left of the East Core Switch
   * Server an IP address from your Mgmt VLAN: 10.9.10.2/24 
   * Gateway 10.9.10.1/24

> [!NOTE]
> VLAN 1 is the "default" vlan. We will treat it as management despite having to keep the name "default"

## Assigning ports to vlans
Configure East-Core-Switch Fast Ethernet port 0/3 as an access port on VLAN 1 (which is the management VLAN):
```
east-csw-01>enable
east-csw-01#configure terminal
east-csw-01 (config)#interface FastEthernet0/3
east-csw-01 (config-if)#switchport access vlan 1
```

## Assigning IP addresses to vlans
Assign an ip address from the Mgmt VLAN Subnet to East Core Switch (use 10.9.10.1/24):
```
east-csw-01>enable
east-csw-01#configure terminal
east-csw-01 (config)#ip routing
east-csw-01 (config)#interface vlan 1 
east-csw-01 (config-if)#ip address 10.9.10.1 255.255.255.0 
east-csw-01 (config-if)#no shutdown
east-csw-01 (config-if)#exit
```

> [!WARNING]
> The MGMT VLAN is Vlan 1, which is the default vlan on the switch. The VLAN 1 interface is disabled (shutdown) by default. From the VLAN 1 interface config in the CLI, you must issue the following command after you enter the IP address and mask: `no shutdown`

## Final Results
Connect your server (F0) to East Core on F0/3. You should be able to ping from your server to the router and other IP's on the network.

![{170CF005-3978-4070-B851-8D3DDAF9510B}](https://github.com/user-attachments/assets/0e1f56fd-a917-47bb-bf1f-616556b772f8)

***
# DHCP Server in Packet Tracer Lab
In the previous lab, the enterprise was setup with static IP addresses. Now, I will set up a DHCP server to assign IPs to the laptops and workstations. I will need to reference the [subnet table](https://github.com/savannahc502/SavC-TechJournal-NET330/wiki/Subnet-Design-Lab#subnetting-table) from the previous lab. 

## Configure the DHCP Server & ServerPool
Rename the server from the previous lab to DHCP-01

![image](https://github.com/user-attachments/assets/ef1057df-9bcd-49a7-b6f4-e3fa38614237)
* Go to the Services tab and enable DHCP
  - Services > DHCP > Service > "On" 
* Change the Start Address of serverPool to 100 in the last octet 
  - serverPool is the Default Pool and cannot be removed. 
  - I will use this pool for VLAN 1 Management. 

## Creating VLAN Pools
VLAN pools allow the DHCP to automatically assign IPs to machines according to their VLAN. 

Create a Pool for each of the FacStaff, Student, Lab1, and Lab2 VLANs
* Default gateway is the router address for that VLAN (e.g. FacStaff, Student...)
* Leave DNS at 0.0.0.0
* Start IP address -the first IP that you want to assign (I suggest starting at 20,50, or 100)
* Subnet Mask for that VLAN- get this correct!
* Maximum Users - set this close to the requirements in your Subnet Table
* TFTP leave at 0.0.0.0

![image](https://github.com/user-attachments/assets/3cd339ea-d35c-4188-9af2-83d16eadfb8a)

## Test your DHCP Server
Add a workstation directly to the East-Core-Switch on VLAN 1 using Fa0/4. Using `ipconfig /renew`, the DHCP server should assign the workstation an IP address 

![image](https://github.com/user-attachments/assets/bb20e07a-6cb1-49e1-aaba-698c4709c73a)

## Configure DHCP Relay
East-Core-Switch is the router for the VLANs. DHCP requests are broadcasts and cannot cross a router without help. To get DHCP broadcasts from the user VLANs (100, 110, 130, 140), the router needs to be told to forward them to the DHCP server. This is done with the "ip helper-address" vlan interface configuration. 

On East-Core-Switch: 
```
configure terminal
interface vlan 100
ip helper-address 10.9.10.2 
```
* IP address of DHCP server
* Repeat for all USER VLANs

## Configure Clients to use DHCP
* Go into the configuration on the Admin, Student, and Lab Workstations, Laptops and change the Gateway from static to DHCP
* The devices should get DHCP addresses
* All of the systems should be able to ping each other.




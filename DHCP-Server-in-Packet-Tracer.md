# Lab Prep
This lab is a continuation of the [Subnet Design Lab](https://github.com/savannahc502/SavC-TechJournal-NET330/wiki/Subnet-Design-Lab) and will require use of the Packet Tracer file built in that lab. 

We will be adding a server directly to the East-Core-Switch on the Mgmt VLAN (vlan 2). Using the "End Devices" objects, drag a Generic Server (3rd from left) to the left of the East Core Switch
* Server an IP address from your Mgmt VLAN: 10.9.10.2/24 
  * Gateway 10.9.10.1/24

Configure East-Core-Switch Fast Ethernet port 0/3 as an access port on VLAN 2 (which is thge management VLAN)
```
east-csw-01>enable
east-csw-01#configure terminal
east-csw-01 (config)#vlan 2
east-csw-01 (config-vlan)# name Management
east-csw-01 (config-vlan)#exit

east-csw-01 (config)#interface FastEthernet0/3
east-csw-01 (config-if)#switchport access vlan 2
```

5. Assign an ip address from your Mgmt VLAN Subnet to East Core Switch (use 10.x.y.1) . Refer to your Tech Journal or Lab 2-1 for the proper commands.

Important NOTE: The MGMT VLAN is Vlan 1 - the default vlan on the switch.
The VLAN 1 interface is disabled (shutdown) by default.  From the VLAN 1 interface config in the CLI, you must issue the following command after you enter the IP address and mask:
no shutdown


6. Connect your server (F0) to East Core on F0/3.

7. You should be able to ping from your server to the router and other IP's on the network.

8. Submit screenshot of successful ping
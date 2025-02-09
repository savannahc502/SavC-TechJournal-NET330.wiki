# Lab Goal
Create this network topography in packet tracer:

![image](https://github.com/user-attachments/assets/7e60f871-d909-43de-beec-a44ddb7f5c7b)

| VLAN Name | VLAN # | Net/Mask | Default Gateway |
| --------- | ------ | -------- | --------------- |
| West-Clinic | 100 | 192.168.10.0/24 | 192.168.10.1 | 
| West-Admin | 110 | 192.168.11.0/24 | 192.168.11.1 |
| Central-Clinic | 200 | 192.168.20.0/24 | 192.168.20.1 |
| Central-Admin | 210 | 192.168.21.0/24 | 192.168.21.1 |
| East-Clinic | 300 | 192.168.30.0/24 | 192.168.30.1 |
| East-Admin | 310 | 192.168.31.0/24 | 192.168.31.1 | 
| Backbone (future) | 50 | 192.168.50.0/24 | | 

# Small Enterprise Setup in Packet Tracer


| Command | Reason | 
| ------- | ------ |
| `enable` `configure terminal`| get into configuration mode | 
| `hostname <hostname>` | Chnage the host name of each switch to appropriate name. In this case, West-MLS, Central-MLS, and East-MLS | 
| `vlan <number>` `name <vlan name>` | Add the appropriate vlan numbers for each LAN in the VLAN databases of the switches and the MLS. | 
| `interface range FastEthernet 0/x-y` `switchport access vlan x` | Lets you configure multiple ports at one time. Then defines the vlan for all ports in the range. Assign this on each switch appropriately to connect ed devices.| 
|  | Assign Lab PC's appropriate IP's and Gateways |
|  | End Devices should be connected to a Fa/0 port that was programmed to match their VLAN | 
| `interface FastEthernet0/x` `switchport trunk encapsulation dot1q` `switchport mode trunk` `switchport trunk allowed vlan add <number>` | Configure trunk ports for MLS with the needed VLANS | 
| `interface FastEthernet0/1` `switchportmode trunk` `switchport trunk allowed vlan add <number>`| Configure trunk ports for Edge switches. Configure FastEthernet 0/1 as trunk port for the appropriate **all** vlans on the switch |
| | Create Cross-over cable connection between edge switch and core switch trunk ports |
| `ip routing` `interface vlan <number>` `ip address <ip of gateway> <netmask>` | Enable routing on each MLS. An entry is needed for each VLAN that wants to communicate with other VLANs | 
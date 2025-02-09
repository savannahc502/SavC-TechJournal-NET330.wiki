# Lab Goal
Create this network topography in packet tracer:

![image](https://github.com/user-attachments/assets/7e60f871-d909-43de-beec-a44ddb7f5c7b)

# Networking Table

| VLAN Name | VLAN # | Net/Mask | Default Gateway |
| --------- | ------ | -------- | --------------- |
| West-Clinic | 100 | 192.168.10.0/24 | 192.168.10.1 | 
| West-Admin | 110 | 192.168.11.0/24 | 192.168.11.1 |
| Central-Clinic | 200 | 192.168.20.0/24 | 192.168.20.1 |
| Central-Admin | 210 | 192.168.21.0/24 | 192.168.21.1 |
| East-Clinic | 300 | 192.168.30.0/24 | 192.168.30.1 |
| East-Admin | 310 | 192.168.31.0/24 | 192.168.31.1 | 
| Backbone (future) | 50 | 192.168.50.0/24 | | 

# Setup VLAN Routing

| Command | Step or Command Explanation | 
| ------- | --------------------------- |
| `vlan <number>` `name <name>` | Add desired VLAN numbers and names to all switches | 
| `interface range FastEthernet 0/x-y` `switchport access vlan x` | Assign ethernet ports on the switches to the vlan assignment desired, which depends on what vlan end device will be connected to that swtich port | 
| | Assign end devices appropriate VLAN IP addresses and gateways |
| | End Devices should be connected to a Fa/0 port that was programmed to match their VLAN | 
| `vlan <number>` `name <name>` | Add desired VLAN numbers and names to all MLS | 
| `interface FastEthernet0/x` `switchport trunk encapsulation dot1q` `switchport mode trunk` `switchport trunk allowed vlan add <number>` | Configure ethernet ports on the MLS to be trunk ports with all VLANs that will be going through it | 
| `interface FastEthernet0/x` `switchportmode trunk` `switchport trunk allowed vlan add <number>` | Configure one port on each switch to be a trunk port. This will be connected to the MLS | 
| `ip routing` `interface vlan <number>` `ip address <gateway> <netmask>` | For each VLAN that will be sending traffic through the MLS, add a routing entry to the MLS | 
| | Connect MLS to Switches using crossover connectors via trunk ports that were just configured |
| | All VLANs should be able to ping each other |


# Packet Tracer Network Result

![image](https://github.com/user-attachments/assets/e75352a0-0f25-4e46-a2cf-170c460e8e86)

# Ping Verification

![image](https://github.com/user-attachments/assets/360bad33-58e5-4ef5-8cb0-1b654dc23758)

![image](https://github.com/user-attachments/assets/50a90246-f0ac-4b7c-ad42-cf6204d4e2da)

![image](https://github.com/user-attachments/assets/8e4636e4-7717-40c5-abdc-0ef090dcf0fe)



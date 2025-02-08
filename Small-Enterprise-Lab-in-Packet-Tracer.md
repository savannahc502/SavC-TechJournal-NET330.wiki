# Lab Goal
Create this network topography in packet tracer:

![image](https://github.com/user-attachments/assets/7e60f871-d909-43de-beec-a44ddb7f5c7b)

| VLAN Name | VLAN # | Net/Mask | Default Gateway |
| --------- | ------ | -------- | --------------- |
| West-Clinic | 100 | 192.168.10.0/24 | 192.168.10.1 | 
| West-Admin | 110 | 192.168.11.0/24 | 192.19.11.1 |
| Central-Clinic | 200 | 192.168.20.0/24 | 192.168.20.1 |
| Central-Admin | 210 | 192.168.21.0/24 | 192.168.21.1 |
| East-Clinic | 300 | 192.168.30.0/24 | 192.168.30.1 |
| East-Admin | 310 | 192.168.31.0/24 | 192.168.31.1 | 
| Backbone (future) | 50 | 192.168.50.0/24 | | 

# Small Enterprise Setup in Packet Tracer

## Configure the MLS 

| Command | Reason | 
| ------- | ------ |
| `enable` `configure terminal`| get into configuration mode | 
| `hostname <hostname>` | Chnage the host name of each switch to appropriate name. In this case, West-MLS, Central-MLS, and East-MLS | 
| `vlan <number>` `name <vlan name>` | Add the vlan numbers for each LAN in the VLAN databases | 
| 
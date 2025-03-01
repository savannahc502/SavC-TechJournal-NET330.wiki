# Lab Overview 
In this lab, I will be using Champlain and the CNCS labs as an example for implementing NAT. Here's the diagram of the starting file: 

![image](https://github.com/user-attachments/assets/a3c76526-82c3-4602-bec2-55b6ad236ddf)

# Configure IPs and Gateways

Configure IP addressing/gateways on all PC's and Servers using the IP Subnet Table provided. First, I labeled my diagram with all of the IPs that I would be using in the lab. 

![image](https://github.com/user-attachments/assets/14ab35c8-b6f9-4d60-9b8a-4b5fd4585c82)
* Make sure to go into each PC and server and enter the static IP address, and then setup the gateways as well. All IP addresses are using /24 CIDR (255.255.255.0) 
* The Ethernet ports are already set by the default Packet Tracer file provided

# Configure PAT on CC Border Router
The goal is to configure PAT on CC Border Router so that Foster and Skiff PC's can ping the BT server. 

Set the Default Route (or Gateway of Last Resort) from CC Border Router to Burlington Telecom Router: 
```
ip route 0.0.0.0 0.0.0.0 219.93.144.2
```

Define "Inside" and "Outside" interfaces: 
```
interface fa0/0
ip nat inside
no shutdown
interface fa0/1
ip nat outside
no shutdown
```

Create an Address Pool named for the Public IP addresses that 192.168 clients can use:
```
ip nat pool pool01 219.93.144.20 219.93.144.30 netmask 255.255.255.0
```

Create an access-list that defines which internal IPs can use the Public IP pool test. In this case, we want the three networks Foster, Ireland, and Skiff: 
```
access-list 1 permit 192.168.1.0 0.0.0.255
access-list 1 permit 192.168.3.0 0.0.0.255
access-list 1 permit 192.168.7.0 0.0.0.255
```

Set up pool overload: 
```
ip nat inside source list 1 pool pool01 overload
```

## Deliverable: Foster and Skiff PC's can ping the BT server

![image](https://github.com/user-attachments/assets/efefe482-7178-4765-a010-78041749017b)

![image](https://github.com/user-attachments/assets/d3734a1f-1bd2-4975-b8e5-96db73850ca6)

# Configure Static NAT on Border Router
This step is necessary so that BT Server can access the Ireland Pub Web Server. For example, the Pub Web Server is assigned a 192.168.7.0/24 address - but needs to be reached on a 219.93.144.0 address by BT server. 

On the CC Border Router: 
```
ip nat inside source static 192.168.7.2 219.93.144.30
```

## Deliverable: Pub Web Pinging BT Server

![image](https://github.com/user-attachments/assets/a430904e-3961-4168-9044-be7008e3d0ba)

## Deliverable: CC Border Router NAT Table

![image](https://github.com/user-attachments/assets/8a94cf73-e3c3-4d2d-abce-15805a9b6ce8)


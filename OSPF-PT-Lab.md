# Lab Introduction
The goal of this lab is to configure [OSPF](https://github.com/savannahc502/SavC-TechJournal-NET330/wiki/OSPF-Notes) in packet tracer using a starter file.

![{06264AF2-0FD6-411A-8EE7-C33B5D545FA5}](https://github.com/user-attachments/assets/47839f96-f8ac-4cfa-bb3d-1a1e691094b2)

# IP Address Table

| Network Name | Network Address | Subnet Mask | Default Gateway | Router acting as Gateway |
| ------------ | --------------- | ----------- | --------------- | ------------------------ |
| Border-to-Data Center | 10.9.1.0 | 255.255.255.248 | 10.9.1.1 | Border | 
| East-Router2 to Data Center | 10.9.1.20 | 255.255.255.252 | 10.9.1.21 | East-Router | 
| DataCenter-to WestRouter4 | 10.9.1.32 | 255.255.255.252 | 10.9.1.33 | Data Center-Router |
| East | 10.9.20.0 | 255.255.255.0 | 10.9.20.1 | East-Router | 
| West | 10.9.40.0 | 255.255.255.0 | 10.9.40.1 | West-Router | 

First step is to assign IP addresses to the appropriate router interfaces and computers using the table above. 

![{7E159BDA-D14C-402F-BCCE-B2882EC4C9B4}](https://github.com/user-attachments/assets/2ac42826-175c-4870-a1d3-bb223514fd1d)

# Configuring OSPF in Packet Tracer

Configure OSPF on all the routers

Create OSPF instance:
```
router ospf [instance_number]  # I will use 1
```

Tell it to advertise on Area 0 all its (the router you are on) directly connected networks 
```
network [network_address] [wildcard_mask] area 0
```

## Determining the wildcard mask 

![{487D5172-E742-47FD-AF5A-A2D50100FEB6}](https://github.com/user-attachments/assets/338d712a-efcc-4ed6-95bb-0f2d7cf5f46d)

A wildcard mask is a mask of bits that indicates which parts of an IP address are available for examination. Wildcard masks are the inverse of subnet masks. While a subnet mask has contiguous 1s followed by 0s, a wildcard mask has contiguous 0s followed by 1s.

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

![{B991C2F9-5760-4470-8FD1-8D002BD125EA}](https://github.com/user-attachments/assets/e81937c8-a1f5-4501-aeb0-ab30996058ca)


# Configuring OSPF in Packet Tracer

Configure OSPF on all the routers

Create OSPF instance:
```
router ospf [instance_number]  # I will use 1
```

Tell it to advertise on Area 0 all its (the router you are on) directly connected networks -- this means that each port with a network needs to be advertised. 
```
network [network_address] [wildcard_mask] area 0
```

## Determining the wildcard mask 

![{487D5172-E742-47FD-AF5A-A2D50100FEB6}](https://github.com/user-attachments/assets/338d712a-efcc-4ed6-95bb-0f2d7cf5f46d)

A wildcard mask is a mask of bits that indicates which parts of an IP address are available for examination. Wildcard masks are the inverse of subnet masks. While a subnet mask has contiguous 1s followed by 0s, a wildcard mask has contiguous 0s followed by 1s.

## Commands on Each Router for OSPF

```
# Border Router
router ospf 1
network 10.9.1.0 0.0.0.7 area 0
```

```
# Data Center Router
router ospf 1
network 10.9.1.0 0.0.0.7 area 0
network 10.9.1.32 0.0.0.3 area 0
network 10.9.1.20 0.0.0.3 area 0
```

```
# West Router
router ospf 1
network 10.9.1.32 0.0.0.3 area 0
network 10.9.40.0 0.0.0.255 area 0
```

```
# East Router
router ospf 1
network 10.9.1.20 0.0.0.3 area 0
network 10.9.20.0 0.0.0.255 area 0
```

# Deliverable Screenshots 

1) Successful ping of East and West PC: 

![{DC63C0CD-A90A-4823-B796-83DDBD609F16}](https://github.com/user-attachments/assets/920b6cc0-8f9e-490b-8399-192b3c62ef1e)

2) Output of "sh ip route" on Data Center Router: 

![{26557113-AB63-466B-B5C1-88DBC6C30495}](https://github.com/user-attachments/assets/5c2d6bbb-f3f2-4da5-b002-e8a3ff7fe844)

3) Output of "sh ip route" on East Router:

![{1008A7C8-6A8B-411B-B6D8-6300785165F5}](https://github.com/user-attachments/assets/376d666c-1404-4fb4-99c7-50135b4e26b0)

4) Output of "sh ip route" on West Router:

![{ECDDEF2F-9B70-47A3-8E93-B8338BD04C37}](https://github.com/user-attachments/assets/6c7c8509-a235-4b19-97fe-ca0f4ece4958)


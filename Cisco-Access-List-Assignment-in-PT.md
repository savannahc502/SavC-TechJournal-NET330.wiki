# Lab Introduction

![image](https://github.com/user-attachments/assets/ee8b7d16-da0e-4479-82a9-d4b9e3bb827c)

The goal of this lab is to use a guided Packet Tracer Activity to practice using Cisco standard and extended named access lists. The Packet Tracer file had interactive prompts and steps to help guide myself and others to completion. 

The initial configuration of all routers, switches, and end devices has been completed. In addition the router labeled ISP has been configured as a route generator to simulate the internet.

Notes: 
* There is a Typo in the Activity File - PC5's IP starts with 192.168 (there is a typo that says 192.169...)
* Enable password is: cisco
* Skip Step 4 (VTY line)
* ISP network is 200.200.200.0/24

# Configuring a Standard ACL 

![image](https://github.com/user-attachments/assets/2e061248-d6e8-45c6-99ea-62814fae58dd)

Goal: Block the 192.168.11.0/24 network from entering (inbound serial 0/0/0) on Router 3 using a Standard ACL
* Rr is a typo - should be R2
* PC3 (192.168.11.10) should not be able to ping PC5 (192.168.30.10
* PC1 should be able to ping PC5

## Standard ACL Commands

On Router 3: 
```
enable
configure t

ip access-list standard STND-1
deny 192.168.11.0 0.0.0.255
permit any
exit
interface serial 0/0/0
ip access-group STND-1 in

exit
exit
copy run start
```

> [!IMPORTANT]  
> Remember that access-control lists use the [wildcard mask](https://github.com/savannahc502/SavC-TechJournal-NET330/wiki/OSPF-PT-Lab#determining-the-wildcard-mask)

## Successful Ping Test

![image](https://github.com/user-attachments/assets/650334de-97a6-44e2-9ebb-283ce01f83e3)
* Router 3 is now blocking traffic inbound from 192.168.11.0/24

# Configuring an Extended ACL 

![image](https://github.com/user-attachments/assets/7ff0439c-28f2-4312-b1cc-c7354d33cf47)

Goal: Block network 192.168.10.0/24 from reaching the Internet.
* On Router 2 serial 0/0/0, use an Extended ACL to prevent outbound packets from 192.168.10.0/24 from reaching the ISP address 200.200.200.1 
* PC1 should not be able to ping 200.200.200.1
* PC1 should be able to ping everything else

## Extended ACL Commands

On Router 2:
```
enable
configure t

ip access-list extended EXTEND-1
deny ip 192.168.10.0 0.0.0.255 host 200.200.200.1
permit ip any any
exit
interface serial 0/0/0
ip access-group EXTEND-1 out

exit
exit
copy run start
```

## Successful Ping Test

![image](https://github.com/user-attachments/assets/27f79d27-5f6a-4127-998d-b2c936baaf2a)


# Bonus Activities: Extended Access Lists

## Configure the network to deny all access from the ISP to the File Server (192.168.20.210). Allow access from any other device.

Router 1: 
```
enable
configure t

ip access-list extended FILE-1
deny ip 200.200.200.0 0.0.0.3 host 192.168.20.210
permit ip any any
exit
interface serial 0/2/0
ip access-group FILE-1 in

exit
exit
copy run start
```

## Configure only Web access to the Web Server (192.168.20.201)

Router 1: 
```
enable
configure t

ip access-list extended Web-1
permit tcp any host 192.168.20.201 eq www
exit
interface FastEthernet 0/0
ip access-group Web-1 out

exit
exit
copy run start
```

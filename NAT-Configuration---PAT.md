# Lab Overview

In Dynamic Nat, translations are made IP to IP. So you need as many global IP address as you have inside local address. That's an issue if you have few global IP address and hundreds of inside local address to translate. In such situations, you need to use PAT (Port Address Translation). 

Here are my previous notes on [PAT](https://github.com/savannahc502/SavC-TechJournal-NET215/wiki/Week-7-Preview%3A-IPv6#pat-intro-video) for reference. 

For this lab, I am going to configure the topology below so that the private address PC's (on the 192.168.0.0/24 network) will all use 30.0.0.120 as their (shared) Public IP address. This will be done using PAT. 

# Starting Packet Tracer File

![image](https://github.com/user-attachments/assets/3ce5c98e-cfce-4c91-a97b-9248a8bd10e5)

In this example the internal network is using the 192.168.0.0 network and I have one public ip addresses to use -- 30.0.0.120. Router1 is going to be the NAT device. 

# Configuration of NAT and PAT

## Configure Router Interfaces

On Router 1: FE 0/0 192.168.0.1/24 and Serial 0/0/0 30.0.0.1/8
```
enable
configure terminal
hostname R1
interface fastethernet 0/0
ip address 192.168.0.1 255.255.255.0
no shutdown
exit
interface serial 0/0/0
ip address 30.0.0.1 255.0.0.0
no shutdown
exit
```

On Router 2: FE 0/0 20.0.0.1/8 and Serial 0/0/0 30.0.0.2/8
```
enable
configure terminal
hostname R2
interface fastethernet 0/0
ip address 20.0.0.1 255.0.0.0
no shutdown
exit
interface serial 0/0/0
ip address 30.0.0.2 255.0.0.0
no shutdown
exit
```

## Configure Routing

On Router 1: Set the Default Route (or Gateway of Last Resort) to Router 2
```
ip route 0.0.0.0 0.0.0.0 30.0.0.2
```

At this point, there should be no connectivity between the PC's and the external networks/server. Ping will fail to 20.0.0.2. 

## Configure PAT on Router 1

1. Define "Inside" and "Outside" interfaces: 
```
interface fastEthernet 0/0
ip nat inside
exit
interface serial 0/0/0
ip nat outside
exit
```

2. Create Address Pool named "test" for the Public IP addresses that 192.168 clients can use. It only has 1 IP in the pool (30.0.0.120): 
```
ip nat pool test 30.0.0.120 30.0.0.120 netmask 255.0.0.0
```

3. Create an access-list that defines which internal IP's can use the Public IP pool test:
```
access-list 1 permit 192.168.0.0 0.0.0.255
```

4. Assign pool and access rule to interface with nat statement - basically saying that access-list 1 (192.168 addresses) can be translated to the PAT IP' from pool "test" when going from the "inside" to "outside". Overload states that the IP can be used by many (up to 64,000) clients
```
ip nat inside source list 1 pool test overload
```

If PAT is working, you should be able to connect the web service on the server (20.0.0.2) from the browser on multiple PC's

# Deliverable
To verify PAT, go to R1 and use the `show ip nat translations` command.  It show how TCP ports are used to track connections in the  NAT Table

![image](https://github.com/user-attachments/assets/ab5b3859-0c5a-444d-9098-38fd7118bc0e)

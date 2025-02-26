# Lab Overview
I want to create a small network that utilizes static NAT. Here are some notes on [NAT](https://github.com/savannahc502/SavC-TechJournal-NET215/wiki/Week-7-Preview%3A-IPv6#nat-intro-video) from a previous networking class. 

# Starting Packet Tracer File

![image](https://github.com/user-attachments/assets/0f16e902-3bdd-407a-830e-74c11c5a930d)

# Configuring Static NAT

I have a web server connected to Router 1 in the starting packet tracer file. The web server is using the Private IP address of 10.0.0.2.
* The goal is to "masquerade" the source IP. I want to use a static "mapping" of 50.0.0.1 as this server's public IP address.
* The Task is to configure NAT on Router 1 to translate to the web server's local IP of 10.0.0.2 to a public address of  50.0.0.1.

## Configure interfaces on Router 1 (R1)

```
enable
configure terminal
hostname R1
interface fastethernet 0/0
ip address 10.0.0.1 255.0.0.0
no shutdown
exit
interface serial 0/0/0
ip address 20.0.0.2 255.0.0.0
no shutdown
exit
```

## Configure Interfaces on Router 0 (R0)

```
enable
configure terminal
hostname R0
interface fastethernet 0/0
ip address 30.0.0.1 255.0.0.0
no shutdown
exit
interface serial 0/0/0
ip address 20.0.0.1 255.0.0.0
clock rate 64000
bandwidth 64
no shutdown
exit
```

## Configure Routing on both routers

Router 1:
```
ip route 30.0.0.0 255.0.0.0 20.0.0.1
```

Router 0:
```
ip route 50.0.0.0 255.0.0.0 20.0.0.2
```

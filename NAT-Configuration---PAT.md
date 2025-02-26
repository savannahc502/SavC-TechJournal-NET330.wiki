# Lab Overview

In Dynamic Nat, translations are made IP to IP. So you need as many global IP address as you have inside local address. That's an issue if you have few global IP address and hundreds of inside local address to translate. In such situations, you need to use PAT (Port Address Translation). 

Here are my previous notes on [PAT](https://github.com/savannahc502/SavC-TechJournal-NET215/wiki/Week-7-Preview%3A-IPv6#pat-intro-video) for reference. 

For this lab, I am going to configure the topology below so that the private address PC's (on the 192.168.0.0/24 network) will all use 30.0.0.120 as their (shared) Public IP address. This will be done using PAT. 

# Starting Packet Tracer File

![image](https://github.com/user-attachments/assets/3ce5c98e-cfce-4c91-a97b-9248a8bd10e5)

In this example the internal network is using the 192.168.0.0 network and I have one public ip addresses to use -- 30.0.0.120. Router1 is going to be the NAT device. 

# Configuration of NAT and PAT

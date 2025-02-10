# Lab Overview
This lab will require me to design and build a small enterprise network in Packet Tracer for a small healthcare facility. 

# Pre-Lab
1. Open Packet Tracer and go to - Options - Preferences - Miscellaneous
2. Set Auto File Backup Interval to 1 minute
3. Save your workspace as NET-330-Lab-5-1-name
   - Need to save the file before auto backup starts working

# Planning the IP Address & Subnet Scheme

Network: 10.9.0.0/8 

| Network Name | Network Address | Subnet Mask | VLAN ID | Host Ranges | Default Gateway | DHCP Pool Ranges | 
| ------------ | --------------- | ----------- | ------- | ----------- | --------------- | ---------------- |
| Clinic| 10.0.0.0 | 255.255.254.0 /23 | 100 | 10.0.0.1 -- 10.0.1.254 | 10.0.0.1 | 10.0.0.2 -- 10.0.1.254 | 
| Visitor | 10.0.2.0 | 255.255.254.0 /23 | 200 | 10.0.2.1 -- 10.0.3.254 | 10.0.2.1 | 10.0.2.2 -- 10.0.3.254 |
| Office | 10.0.4.0 | 255.255.254.0 /23 | 300 | 10.0.4.1 -- 10.0.5.254 | 10.0.4.1 | 10.0.4.2 -- 10.0.5.254 |
| Default | 10.0.6.0 | 255.255.255.0 /24 | 1 | 10.0.6.1 -- 10.0.6.254 | 10.0.6.1 | 10.0.6.2 -- 10.0.6.254 |
| Counseling | 10.0.7.0 | 255.255.255.0 /24 | 400 | 10.0.7.1 -- 10.0.7.254 | 10.0.7.1 | 10.0.7.2 -- 10.0.7.254 |

# Design the Network

# Configure the Network
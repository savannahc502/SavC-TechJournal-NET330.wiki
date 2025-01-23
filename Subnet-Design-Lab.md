# Designing a Network for a School

Below is the subnetting table I created for this hypothetical school, ordered by hosts needed. The starting network address is 10.9.0.0/16. Provided to me was the VLAN number, VLAN Name, and hosts needed. 

| VLAN | VLAN_NAME | Hosts Needed | Network | Netmask | Router Address | 
| ---- | --------- | ------------ | ------- | ------- | -------------- |
| 200 | StuWireless | 900 | 10.9.0.0/22 | 255.255.252.0 | 10.9.0.1/22 |
| 210 | FSWireless | 650 | 10.9.4.0/22 | 255.255.252.0 | 10.9.4.1/22 |
| 110 | Student | 450 | 10.9.8.0/23 | 255.255.254.0 | 10.9.8.1/23 |
| 1 | Management | 250 | 10.9.10.0/24 | 255.255.255.0 | 10.9.10.1/24 |
| 100 | FacStaff | 200 | 10.9.11.0/24 | 255.255.255.0 | 10.9.11.1/24 |
| 130 | StuLab 1 | 35 | 10.9.12.0/26 | 255.255.255.192 | 10.9.12.1/26 |
| 140 | StuLab 2 | 35 | 10.9.12.64/26 | 255.255.255.192 | 10.9.12.65/26 |

# Networking in Packet Tracer
Building the subnetted enterprise above in Packet Tracer. The starter file looked like the below: 

![{056B7172-96B7-4BD4-8C38-E2AA6895F3F2}](https://github.com/user-attachments/assets/94f15ba6-9c43-4ca4-84d5-075efed9d7a1)




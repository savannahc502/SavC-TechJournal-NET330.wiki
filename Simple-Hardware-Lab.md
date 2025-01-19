# Lab Network Diagram
The goal of this lab was to build a physical replica of the network diagram below:

![image](https://github.com/user-attachments/assets/d994837d-d99e-4e17-85c4-c6fbc9b6c7f8)
* Foster laptop (Savannah’s Kali) is on the 192.168.3.0/24 network. The fast ethernet port on the router was assigned as fa0/0 192.168.3.1/24 (aka default gateway), and the foster laptop was assigned 192.168.3.2/24.
* Skiff server (Matt’s Kali) is on the 192.168.1.0/24 network. The fast ethernet port on the router was assigned as fa0/1 192.168.1.1/24 (aka default gateway), and the skiff server was assigned 192.168.1.2/24.

# Physical Hardware Setup

![image](https://github.com/user-attachments/assets/878b9769-55c5-4beb-af61-fa90aaa8ae27)

This shows the foster Netgear switch (on the left) and the skiff Netgear switch (on the right) on top of the 1841 router. The router was connected to a Windows machine using a USB console cable, and configured using Putty (see the light purple cable). 

The Foster Laptop and Kali Server were imitated using USB Kali Boots on our workstations (not depicted above). 

# Setup Steps and Notes
Notes were borrowed from Lab Partner [Hannelore Sanokklis](https://github.com/Hsanokklis/2024-2025-Tech-Journal/wiki/Lab-1.1-Simple-Network-Hardware-Lab#connections). 


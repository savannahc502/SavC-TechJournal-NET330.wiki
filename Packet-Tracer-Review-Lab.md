# Packet Tracer Configurations

![image](https://github.com/user-attachments/assets/c02100f4-eb2e-44e0-b103-0071a704d205)
* Make sure to check that the fa0/0 and fa0/1 IP addresses on the router match up to the default gateways on the end devices 
* Make sure to check off "On" for Port Status on each Ethernet interface 
* Labeling IP Addresses beforehand can help keep track of settings 

![image](https://github.com/user-attachments/assets/65f4bceb-5c94-477c-99f4-c2602b123d89)
* Foster Laptop at 192.168.3.2/24 was able to ping Skiff Server at 192.168.1.2/24

![image](https://github.com/user-attachments/assets/840980b5-4c33-4da7-b8a6-514c571ece1e)
* Skiff Server at 192.168.1.1/24 was able to ping Foster Laptop at 192.168.3.2/24

# Traffic Analysis in Packet Tracer

In order to analyze traffic on a simple packet in packet tracer, follow the steps below:
1. Go into "Simulation Mode" in Packet Tracer (stopwatch on lower right)
2. From Laptop - open up "web Browser" on Laptop Desktop
3. Enter the IP address of server and hit "go"
4. Use Capture/Forward to send to packets hop-by-hop
5. Complete the TCP Handshake and the HTTP Request
6. Review Packet Details under the Simulation Panel

![image](https://github.com/user-attachments/assets/47af28bc-090d-4de7-b469-99fb3b35d8ed)
* Example of a HTTP Packet 

# Practice Saving Router config
1. Go back to Real-Time mode (clock)
2. From Router: Config Tab: Save NVRAM
3. Power Off Router- use power button on physical tab
4. Power back on
5. Use Fast Forward button to get links back
6. Check router config to make sure Interface IP's are still there

![image](https://github.com/user-attachments/assets/d22862a7-f93f-494d-a874-0a1da2873d0c)

`copy running-config startup-config`
* This command is used to save the current configuration on the router (which is stored in RAM) to the non-volatile RAM (NVRAM).
  * The running configuration is the configuration file the system is currently using. It is temporary and stored in RAM, aka flash memory 
  * The startup configuration is saved in a non-volatile state. 
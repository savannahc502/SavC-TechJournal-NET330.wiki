# Lab Network Diagram
The goal of this lab was to build a physical replica of the network diagram below:

![image](https://github.com/user-attachments/assets/d994837d-d99e-4e17-85c4-c6fbc9b6c7f8)
* Foster laptop (Savannah’s Kali) is on the 192.168.3.0/24 network. 
  * The fast ethernet port on the router was assigned as fa0/0 192.168.3.1/24 (aka default gateway), and the foster laptop was assigned 192.168.3.2/24.
* Skiff server (Matt’s Kali) is on the 192.168.1.0/24 network. 
  * The fast ethernet port on the router was assigned as fa0/1 192.168.1.1/24 (aka default gateway), and the skiff server was assigned 192.168.1.2/24.

# Physical Hardware Setup

![image](https://github.com/user-attachments/assets/878b9769-55c5-4beb-af61-fa90aaa8ae27)
* This shows the foster Netgear switch (on the left) and the skiff Netgear switch (on the right) on top of the 1841 router. 
* The router was connected to a Windows machine using a USB console cable, and configured using Putty (see the light purple cable). 
* The Foster Laptop and Kali Server were imitated using USB Kali Boots on our workstations (not depicted above). 

> [!TIP]
> <details>
>   <summary>Booting Classroom Workstations to Kali Linux USBs</summary>
>   <ol>
>     <li>Plug the USB Thumbdrive into the powered off workstation</li>
>     <li>Hit the F10 key during the NUC Splash Screen</li>
>     <li>From the Boot Menu – Select UEFI Vendor Product Code 2</li>
>     <li>Select “Live System (amd64)” (first option) from the menu</li>
>     <li>That will take you into a Live Kali Linux desktop</li>
>   </ol>
> </details>


# Setup Steps and Notes
Notes were borrowed from Lab Partner [Hannelore Sanokklis](https://github.com/Hsanokklis/2024-2025-Tech-Journal/wiki/Lab-1.1-Simple-Network-Hardware-Lab#connections). 

### Use Ethernet Cables to Connect Hardware
* Use ethernet ports on the 1841 (and not the serial ports)

***

### Console into the Router 1841 using a USB Console Cable
* Plug the serial console cable (light blue) into USB port on a workstation
* Open Device Manager to see what COM port it is using: 

![image](https://github.com/user-attachments/assets/88a8a67e-45c4-4c13-8611-f6e1b5c7cb05)
> COM: Communications port, a hardware interface on a computer that allows user to conenct external devices and transfer data. 
> > Even though USB is a serial port and cable, PuTTY calls USB COM ports 

***

### Putty Configuration
Power on the Router. Open Putty on the workstaion. 

Under Connection, go to Serial and enter the following: 
* Serial Line to Connect: _COM port from Step 2_
* Bits per sec: 9600
* Data bits: 8
* Parity: none
* Stop bits: 1
* Flow control: None

Under Session, select serial and change the COM port to the # from step 2

Click Open - hit Enter and you have access

> [!TIP]
> If need be, use `CTRL+Break` to interrupt Router boot up.
> 
> <details>
>   <summary>Lab Instructions for Password Reset</summary>
>   
>   <ul>
>     <li>Have Putty or some other terminal program running on port connected to the router console cable</li>
>     <li>As router starts to boot, send a break signal (`Ctrl-Break` on Putty)</li>
>     <li>This should put the router in ROMMON mode.</li>
>     <li>Type <code>confreg 0x2142</code>. This sets a bit in the router to bypass the startup configuration</li>
>     <li>Type <code>reset</code> to reboot the router.</li>
>     <li>Respond <code>no</code> to all startup questions</li>
>     <li>Type <code>enable</code> to get into privileged mode</li>
>     <li>Get the startup configuration into memory: <code>copy startup-config running-config</code></li>
>     <li>Enter configuration mode by typing: <code>configure terminal</code></li>
>     <li>Set a password by typing <code>enable secret aSecretPassword</code></li>
>     <li>Put the configuration register back to boot from startup: <code>config-register 0x2102</code></li>
>     <li>Save your password: <code>copy running-config startup-config</code></li>
>     <li>You can now reboot or restart your router.</li>
>   </ul>
> 
> </details>
> 
> <details>
>   <summary>Reset Startup to Default</summary>
>   
>   <ul>
>     <li>From putty, press <code>ctrl-break</code> while the router starts booting</li>
>     <li>At the ROMMON prompt, type <code>confreg 0x2142</code></li>
>     <li>At the ROMMON prompt, type <code>reset</code> to restart the router</li>
>     <li>When the router offers to go through setup, type <code>no</code></li>
>     <li>At the <code>Router&gt;</code> prompt, type <code>enable</code> to enter the privileged enable mode</li>
>     <li>At the <code>Router#</code> prompt, type <code>copy running-config startup-config</code></li>
>     <li>At the <code>Router#</code> prompt, type <code>config t</code></li>
>     <li>At the config prompt, type <code>config-register 0x2102</code></li>
>     <li>Type <code>exit</code> to leave config mode</li>
>     <li>Type <code>write memory</code> to create a configuration</li>
>     <li>Type <code>reload</code> to reload</li>
>   </ul>
> 
> </details>

***

### IP Configurations on Router
![image](https://github.com/user-attachments/assets/809a7f2c-29bf-4b3d-b15a-bdbda8aee9bb)
* When Putty opens for the router, make sure to select "no" for basic management setup


Commands for Configuration: 
```
enable
config
interface fastethernet 0/0
ip address 192.168.3.1 255.255.255.0
exit
interface fastethernet 0/1
ip address 192.168.1.1 255.255.255.0
exit 
end
```

> [!TIP]
> <details>
>  <summary>Practice Saving Router Config</summary>
>  <ol>
>    <li>Go back to Real-Time mode (clock)</li>
>    <li>From Router: Config Tab: Save NVRAM</li>
>    <li>Power Off Router - use power button</li>
>    <li>Power back on - Check router config to make sure Interface IP's are still there</li>
>  </ol>
> ## </details>

***

### IP Configurations on Kali Machines
Utilize `Nmtui` to configure IP settings on both Kali machines. Make sure that the IP addresses match up to those set up on the router interfaces. An example on the Foster Kali machine:

![image](https://github.com/user-attachments/assets/5363805f-8d68-4813-8d65-e9c82a39debd)
* Run `sudo systemctl restart network`
* Use `ip a` and `ipconfig` to check that changes have been saved.

***

### Pinging Proof
Once the Kali machines have been configured, they should be able to ping one another (via IP address only since we do not have a DNS setup). 

![image](https://github.com/user-attachments/assets/94c110c0-e480-4a6a-9d8f-5a178d7dea00)
* After configuration (and a bit of troubleshooting with having to reset the router boot configurations, unrelated to the lab), Skiff Server was able to successfully ping:
  * Foster Laptop (192.168.3.2)
  * Foster default gateway (192.168.3.1)
  * Skiff default gateway (192.168.1.1)

![image](https://github.com/user-attachments/assets/65344c9c-9d20-409b-8dac-e0af2e03ed69)
* Foster Server was able to successfully ping:
  * Foster default gateway (192.168.3.1)
  * Skiff Server (192.168.1.2)

***
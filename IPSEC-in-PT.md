# Lab Goal and IPSEC

The goal of this lab is to set up a secure IPsec site-to-site VPN connection between the Champlain and Middlebury routers using Packet Tracer. 

## Key Concepts:
TCP/IP Security:
* _**TLS/SSL:**_ Offers protection at Layer 5+, securing data payloads from eavesdropping and tampering while authenticating via certificates.
* **_IPsec:_** Provides security at Layer 3 (network layer), protecting packets from eavesdropping, tampering, and spoofing—widely used in VPNs.

Overview of IPsec:
* _**Protocol suite**_ at the network layer, transparent to applications.
* Configurable for host-to-host, host-to-firewall, or firewall-to-firewall (site-to-site) setups.
* Includes a framework of protocols and algorithms agreed upon by both endpoints.

IPsec Protocols:
* _**AH (Authentication Header):**_ Ensures integrity and authentication.
* _**ESP (Encapsulating Security Payload):**_ Adds confidentiality to the features of AH.
* Modes:
  * _**Transport:**_ Encrypts only the payload.
  * _**Tunnel:**_ Encrypts the entire IP packet.

Security Associations (SA):
* Defines the parameters for secure communication (algorithms, keys).
* Managed via ISAKMP (Internet Security Association and Key Management Protocol).

IKE Phases:
* Phase 1: Main Mode—creates a secure channel for exchanging key materials.
* Phase 2: Quick Mode—sets up the tunnel for data transfer.

IPsec Configuration:
* Phase 1 (IKE Policy):
  * Defines encryption, authentication, and key exchange methods.
* Phase 2 (Transform Set):
  * Configures cryptographic parameters for data protection.
* Crypto Maps:
  * Combines access control lists, transform sets, and peer IP settings.

Modern Use:
* AH is less common.
* IPsec excels for securing site-to-site VPNs.
* TLS is better for dynamic services and supports NAT easily, while IPsec requires network configuration.

# Network Diagram

The starting packet tracer file appeared as the below: 

![image](https://github.com/user-attachments/assets/5ea46f8e-f1c1-4aab-afdb-171394cc3acc)

# Lab Setup 

Firstly, basic networking connections need to be established. 
* Assign appropriate IP addresses to all router interfaces and the servers
* Assign default routes on Champlain and Middlebury Routers to point to VTEL
* Should be able to ping from Champlain router to Middlebury router on Public ip's.
* Champlain to Middlebury private ip's should not be able to ping

Champlain Router:
```
enable 
configure t

interface FastEthernet 0/1
ip address 172.16.84.1 255.255.255.0
no shutdown
exit

interface FastEthernet 0/0
ip address 216.93.144.2 255.255.255.0
no shutdown
exit

ip route 0.0.0.0 0.0.0.0 216.93.144.1
```

Middlebury Router
```
enable
configure t

interface FastEthernet0/0
ip address 140.230.18.2 255.255.255.0
no shutdown
exit

interface FastEthernet0/1
ip address 192.168.25.1 255.255.255.0
no shutdown
exit

ip route 0.0.0.0 0.0.0.0 140.230.18.1
```

VTEL ISP: 
```
enable
configure t 

interface FastEthernet0/0
ip address 216.93.144.1 255.255.255.0
no shutdown
exit

interface FastEthernet0/1
ip address 140.230.18.1 255.255.255.0
no shutdown
exit
```

![image](https://github.com/user-attachments/assets/ca61d0fd-e3ad-4cc8-b76d-cd08e2d7583a)

# IPSEC Configurations

The routers now need configurations to have IPsec enabled. 

## Access-list Definition

From config mode, an access-list is needed to identify traffic that needs to be sent through the tunnel

Champlain Router: 
```
access-list 101 permit ip 172.16.84.0 0.0.0.255 192.168.25.0 0.0.0.255
```

Middlebury Router:
```
access-list 101 permit ip 192.168.25.0 0.0.0.255 172.16.84.0 0.0.0.255
```

## Configure IKE Phase 1 ISAKMP Policy

Remember - ipsec site-to-site VPN's require parameters for 2 tunnels.  This first one is to set up for a secure key exchange - so that session keys can be securely set-up for the bulk data transfer in the second tunnel.

You will configure the crypto ISAKMP policy idenitified with the number "10" and the shared authentication key "NET330" . You will configure the encryption method, key exchange method, and DH method. 
* Note: The highest DH group currently supported by Packet Tracer is group 5. In a production network, you would configure at least DH 14.

Champlain Router:
```
crypto isakmp policy 10
encryption aes 256
authentication pre-share
group 5
exit
crypto isakmp key NET330 address 140.230.18.2
```

Middlebury Router: 
```
crypto isakmp policy 10
encryption aes 256
authentication pre-share
group 5
exit
crypto isakmp key NET330 address 216.93.144.2
```

## Configure the IKE Phase 2 IPsec policy

This sets the parameters for the internal tunnel - the one that will transfer data between the two sites

On both routers, create the transform-set "VPN-SET" to use esp-aes and esp-sha-hmac as your cryptographic settings:
```
crypto ipsec transform-set VPN-SET esp-aes esp-sha-hmac
```

Create the crypto map "VPN-MAP" that binds all of the Phase 2 parameters together. We will use sequence number 10 and identify it as an ipsec-isakmp map: 

Champlain Router: 
```
crypto map VPN-MAP 10 ipsec-isakmp
description VPN connection to Middlebury
set peer 140.230.18.2
set transform-set VPN-SET
match address 101
exit
```

Middlebury Router: 
```
crypto map VPN-MAP 10 ipsec-isakmp
description VPN connection to Champlain
set peer 216.93.144.2
set transform-set VPN-SET
match address 101
exit
```

# Router Interface Binding 
You can bind the "VPN-MAP" crypto map you created  to the outgoing  interface

Both routers: 
```
interface FastEthernet 0/0
crypto map VPN-MAP
```

# Verification 

Exit config mode and use the command "show crypto ipsec sa" to view whether the SA (security associations) are set up correctly in both directions.

Ping between the Champlain Server and Middlebury Server in both directions to generate some traffic. If VPN is set up correctly, it will work!

"show crypto ipsec sa" should now show some encrypted packets in the stats.

![image](https://github.com/user-attachments/assets/af3f4a90-b921-456b-83e4-79d1af7bcc5a)

![image](https://github.com/user-attachments/assets/1378f673-cc55-4d57-b7ab-1d93b892cac5)


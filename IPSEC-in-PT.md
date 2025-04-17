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

# IPSEC Configurations


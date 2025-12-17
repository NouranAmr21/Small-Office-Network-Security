# Secure Small Office Network Design 🛡️
## Project Overview
This project demonstrates the design and implementation of a secure network infrastructure for a small enterprise. The goal is to ensure data confidentiality, integrity, and availability through proper network segmentation and security controls.

## 🛠️ Tools Used
* **Cisco Packet Tracer:** For network simulation and configuration.
* **Draw.io:** For creating the network topology diagram.
* **Wireshark (Optional):** For basic traffic analysis.

## 🏗️ Network Architecture
The network consists of:
* **Perimeter Firewall:** To filter incoming and outgoing traffic.
* **Core Switch:** Managing internal VLANs.
* **Servers:** Dedicated segment for internal resources.
* **Endpoints:** Securely connected workstations.

## 🔒 Implemented Security Controls
1. **Access Control Lists (ACLs):** Restricted unauthorized access to the Server VLAN.
2. **Port Security:** Limited access to switch ports based on MAC addresses.
3. **DHCP Snooping:** To prevent rogue DHCP server attacks.
4. **Firewall Rules:** Implemented "Deny All" by default, allowing only necessary services (HTTP/S, DNS).

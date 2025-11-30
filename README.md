# Wireless-Office-Network
This project was created to showcase how I designed and configured a wireless network for two departments in a small office using multiple Access points, VLANs, DHCP Services, DNS Services and Inter-VLAN routing.

# Project Overview
The goal of this project is to demonstrate how modern offices use:
- Wireless networks with multiple SSIDs  
- VLAN segmentation  
- Dynamic IP assignment (DHCP)  
- Inter-VLAN routing using Router-on-a-Stick  
- Server integration (DNS & Web)  
- AP coverage management and device association  

# Network Components

Devices Used
- Cisco 2811 Router  
- Cisco 2960 Switch  
- Cisco APs (Access Points)  
- Servers (DHCP/DNS/Web)
- Multiple wireless laptops, PCs, phones, printers  

Configuration Concepts
# VLAN Setup
- VLAN 10  SSID: Marketing  
- VLAN 20 → SSID: HR   

Trunk links:
- AP to Switch  
- Switch to Router (Fa0/0)
G0/0.10 – 192.168.10.1
G0/0.20 – 192.168.20.1
Fa0/1 – 192.168.50.1
Each handles routing for one VLAN.

#DHCP Server
The DHCP server provides IPs dynamically:
- Scope 1: 192.168.10.0/24  
- Scope 2: 192.168.20.0/24  

Router uses ip helper-address 192.168.50.10
(Tells Router where to forward DHCP Request)
it should be done on both VLAN interface(.10 and .20)

Testing Done
Wireless clients got IP via DHCP  
Clients in different VLANs reached the internet/server  
Inter-VLAN ping successful  
DNS name resolution tested  
Web server accessed from multiple VLANs

Oladimeji Badmus 
Networking student & aspiring cybersecurity professional. 

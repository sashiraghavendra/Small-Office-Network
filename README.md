# Small Office Network Design and Configuration

## Project Overview

This project demonstrates the design, configuration, implementation
and troubleshooting of a small office network using Cisco Packet Tracer.

The network provides automatic IP address allocation, domain name
resolution, internal website access and communication between
network devices.

This project was developed to gain practical networking and IT
infrastructure troubleshooting skills.

## Project Objectives

- Design and configure a small office LAN.
- Configure IPv4 addressing and subnetting.
- Implement DHCP for automatic IP address allocation.
- Configure DNS for domain name resolution.
- Host an internal company website using HTTP.
- Identify and resolve common network connectivity issues.
- Perform root cause analysis and incident documentation.

## Tools and Technologies

- Cisco Packet Tracer
- Cisco IOS CLI
- Cisco 2911 Router
- Cisco 2960 Switch
- TCP/IP
- IPv4 Addressing
- DHCP
- DNS
- HTTP
- LAN Networking

## Network Architecture

The network consists of:

- 1 Cisco 2911 Router
- 1 Cisco 2960 Switch
- 1 Server
- 3 Client Computers
- Copper Straight-Through Cables

![Network Topology](Project%20Screenshots/Network_Topology.png)

## IP Addressing Configuration

| Device | IP Address | Assignment |
|--------|------------|------------|
| OfficeRouter | 192.168.1.1 | Static |
| Server0 | 192.168.1.100 | Static |
| PC0 | DHCP Assigned | Dynamic |
| PC1 | DHCP Assigned | Dynamic |
| PC2 | DHCP Assigned | Dynamic |

### Network Details

| Parameter | Configuration |
|-----------|---------------|
| Network Address | 192.168.1.0/24 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 192.168.1.1 |
| DHCP Server | 192.168.1.100 |
| DNS Server | 192.168.1.100 |
| DHCP Range | 192.168.1.20 - 192.168.1.69 |
| Internal Domain | office.test |

## Router Configuration

The router was configured with a static IP address and an
enabled GigabitEthernet interface.

![Router Configuration](Project%20Screenshots/Router_Configuration.png)

## DHCP Configuration

DHCP was configured to automatically assign IP addresses,
subnet masks, default gateways and DNS server addresses
to client computers.

![DHCP Configuration](Project%20Screenshots/DHCP_Configuration.png)

## DNS Configuration

DNS was configured to resolve the internal domain name
office.test to the server IP address 192.168.1.100.

![DNS Configuration](Project%20Screenshots/DNS_Configuration.png)

## HTTP Web Server Configuration

An internal Office IT Portal was hosted on the server
using the HTTP service.

![HTTP Configuration](Project%20Screenshots/HTTP_Configuration.png)

### Internal Office Website

![Office Website](Project%20Screenshots/Office_Website.png)

## Network Testing and Verification

### IP Configuration

Verified client IP configuration using the ipconfig /all command.

![IP Configuration](Project%20Screenshots/IP_Configuration.png)

### Network Connectivity Testing

Verified connectivity between the client, router and server
using the ping command.

All three documented ping tests were successful with 0% packet loss.

![Connectivity Test](Project%20Screenshots/Connectivity_Test.png)

### DNS Resolution Testing

Verified domain name resolution using the nslookup command.

![DNS Test](Project%20Screenshots/DNS_Test.png)

## Network Troubleshooting Scenarios

Five simulated network incidents were created and resolved.

| Incident | Root Cause | Resolution |
|----------|------------|------------|
| INC001 - Network connectivity failure | Incorrect IP address | Restored DHCP configuration |
| INC002 - DNS resolution failure | Incorrect DNS address | Restored correct DNS settings |
| INC003 - IP assignment failure | DHCP service disabled | Enabled DHCP service |
| INC004 - Default gateway unreachable | Router interface disabled | Enabled router interface |
| INC005 - Website inaccessible | HTTP service disabled | Enabled HTTP service |

## Troubleshooting Commands Used

| Command | Purpose |
|---------|---------|
| ipconfig | View IP configuration |
| ipconfig /all | View detailed network configuration |
| ping | Test network connectivity |
| nslookup | Verify DNS resolution |
| tracert | Trace network path |
| show ip interface brief | Verify router interface status |
| show running-config | View active router configuration |
| show startup-config | View saved router configuration |
| write memory | Save router configuration |

## Skills Demonstrated

- Network Design and Configuration
- TCP/IP Networking
- IPv4 Addressing and Subnetting
- DHCP Administration
- DNS Administration
- HTTP Service Configuration
- Network Connectivity Troubleshooting
- Cisco IOS CLI
- Root Cause Analysis
- Incident Documentation
- Technical Problem Solving

## Project Files

- [Cisco Packet Tracer Project](Small_Office_Network.pkt)
- [Project Screenshots](Project%20Screenshots/)

## How to Run the Project

1. Install Cisco Packet Tracer.
2. Download the Small_Office_Network.pkt file.
3. Open the file using Cisco Packet Tracer.
4. Explore the network topology and configurations.
5. Test network connectivity using ping.
6. Verify DNS resolution using nslookup.
7. Open http://office.test in a simulated client web browser.

## Project Outcome

Successfully designed and configured a simulated small office
network with DHCP, DNS and HTTP services.

Performed network connectivity testing and resolved five
simulated network troubleshooting scenarios.

This project demonstrates foundational practical skills relevant
to IT Technical Support, System Administration, Help Desk,
Service Desk and IT Infrastructure roles.

## Author

Desha Sashi Raghavendra

## Project Status

Completed

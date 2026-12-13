
# Day 01 — Networking Fundamentals

## Project Overview

This project demonstrates foundational networking,
LAN configuration, Cisco switch administration,
packet analysis, and network troubleshooting
through practical hands-on exercises.

## Lab Environment

- Windows 11
- Cisco Packet Tracer
- Cisco 2960 Switch
- Three simulated workstations
- Windows Command Prompt
- Cisco IOS CLI

## Network Topology

Three workstations connected to a Layer 2
Cisco switch using Ethernet connections.

| Device | IPv4 Address | Subnet Mask |
|---|---|---|
| PC0 | 192.168.10.10 | 255.255.255.0 |
| PC1 | 192.168.10.20 | 255.255.255.0 |
| PC2 | 192.168.10.30 | 255.255.255.0 |

Network Address: 192.168.10.0/24

## Practical Labs Completed

### Lab 001 — Windows Network Diagnostics

- Investigated IPv4 network configuration.
- Tested local and external connectivity.
- Investigated DNS resolution.
- Examined the ARP cache.
- Analyzed the IPv4 routing table.
- Performed traceroute analysis.
- Investigated default gateway behavior.

### Lab 002 — Cisco LAN Configuration

- Built a three-computer LAN topology.
- Configured static IPv4 addresses.
- Verified network connectivity.
- Examined the switch MAC address table.
- Observed dynamic MAC address learning.
- Analyzed ARP and ICMP packets.
- Practiced /24 subnet identification.

### Lab 003 — IP Configuration Troubleshooting

Identified and corrected an incorrect static
IPv4 address that placed a workstation on
a different subnet.

### Lab 004 — Switch Port Troubleshooting

Diagnosed an administratively disabled switch
interface, restored the port, and verified
successful network communication.

## Windows Commands Practiced

- ipconfig /all
- ping
- nslookup
- arp -a
- route print -4
- tracert -d

## Cisco IOS Commands Practiced

- enable
- configure terminal
- interface fastEthernet 0/3
- shutdown
- no shutdown
- end
- show interfaces status
- show mac address-table

## Troubleshooting Methodology

1. Identify the problem.
2. Investigate physical connectivity.
3. Gather technical evidence.
4. Determine the root cause.
5. Implement the appropriate solution.
6. Verify restored functionality.
7. Document the resolution.

## Simulated IT Support Tickets

- Ticket #002 — Incorrect IPv4 configuration
- Ticket #003 — Disabled switch interface
- Ticket #004 — Subnet configuration mismatch

## Skills Demonstrated

- TCP/IP fundamentals
- IPv4 addressing
- /24 subnet identification
- Layer 2 switching
- MAC address learning
- ARP and ICMP analysis
- DNS and DHCP fundamentals
- Cisco IOS navigation
- Network connectivity troubleshooting
- Root cause analysis
- Technical documentation

## Key Lessons Learned

- Different IP addresses can belong to the
  same subnet.
- A failed ping does not necessarily indicate
  a network outage.
- A switch learns source MAC addresses and
  forwards frames using destination MAC addresses.
- Physical connectivity does not guarantee
  correct IP configuration.
- Every technical repair must be verified.

## Project Outcome

Successfully configured, tested and
troubleshot a simulated local area network.

All activities represent hands-on technical
training and simulated IT support scenarios.

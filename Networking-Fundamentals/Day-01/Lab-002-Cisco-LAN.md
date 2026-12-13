# Lab 002 - Cisco LAN Configuration and Packet Analysis

## Objective

Build, configure, test, and troubleshoot a local area network using Cisco Packet Tracer.

## Lab Environment

- Cisco Packet Tracer
- Cisco 2960 Switch
- Three simulated workstations
- Copper Straight-Through Ethernet cables
- Cisco IOS CLI

## Network Topology

```mermaid
graph TD
    S[Switch0 - Cisco 2960]
    S --- A[PC0 - 192.168.10.10]
    S --- B[PC1 - 192.168.10.20]
    S --- C[PC2 - 192.168.10.30]
```

## IPv4 Configuration

| Device | IPv4 Address | Subnet Mask | Switch Port |
|---|---|---|---|
| PC0 | 192.168.10.10 | 255.255.255.0 | Fa0/1 |
| PC1 | 192.168.10.20 | 255.255.255.0 | Fa0/2 |
| PC2 | 192.168.10.30 | 255.255.255.0 | Fa0/3 |

**Network Address:** 192.168.10.0/24

Default gateway and DNS settings were left empty because the lab focused on local network communication.

## Exercise 1 - LAN Configuration

- Built a network using one switch and three workstations.
- Connected the devices using Ethernet cables.
- Configured static IPv4 addresses.
- Verified active network connections.

## Exercise 2 - Connectivity Verification

Commands executed from PC0:

```cmd
ping 192.168.10.20
ping 192.168.10.30
```

| Destination | Sent | Received | Packet Loss |
|---|---|---|---|
| PC1 | 4 | 4 | 0% |
| PC2 | 4 | 4 | 0% |

## Exercise 3 - MAC Address Learning

```cisco
enable
show mac address-table
```

The MAC address table was initially empty. After generating network traffic, the switch dynamically learned three MAC addresses.

| VLAN | MAC Address | Type | Interface |
|---|---|---|---|
| 1 | 00d0.58b5.c6c2 | Dynamic | Fa0/1 |
| 1 | 0005.5e9d.3523 | Dynamic | Fa0/2 |
| 1 | 0030.a37e.3803 | Dynamic | Fa0/3 |

## Exercise 4 - ARP Packet Analysis

Inspected an ARP Reply using Simulation Mode.

- EtherType: 0x0806
- Opcode: 0x0002
- Source IP: 192.168.10.20
- Source MAC: 0005.5e9d.3523
- Target IP: 192.168.10.10
- Target MAC: 00d0.58b5.c6c2

## Exercise 5 - ICMP Packet Analysis

Inspected an ICMP Echo Request using Outbound PDU Details.

- Source IP: 192.168.10.10
- Destination IP: 192.168.10.20
- Source MAC: 00d0.58b5.c6c2
- Destination MAC: 0005.5e9d.3523
- EtherType: 0x0800
- TTL: 128
- ICMP Type: 8

## Exercise 6 - Subnet Identification

PC0 remained configured as 192.168.10.10/24.

| PC2 Address | Subnet Relationship | Ping Result |
|---|---|---|
| 192.168.10.100/24 | Same subnet | Success |
| 192.168.10.250/24 | Same subnet | Success |
| 192.168.11.30/24 | Different subnet | Failed |
| 192.168.20.30/24 | Different subnet | Failed |

## Exercise 7 - Switch Port Troubleshooting

Simulated a connectivity failure by disabling FastEthernet0/3.

Diagnostic command:

```cisco
show interfaces status
```

Resolution commands:

```cisco
configure terminal
interface fastEthernet 0/3
no shutdown
end
```

### Verification Results

| Measurement | Before Repair | After Repair |
|---|---|---|
| Interface Status | Disabled | Connected |
| Packets Received | 0/4 | 4/4 |
| Packet Loss | 100% | 0% |

## Related Troubleshooting Tickets

- [Ticket 002 - IP Configuration](Ticket-002-IP-Configuration.md)
- [Ticket 003 - Switch Port](Ticket-003-Switch-Port.md)
- [Ticket 004 - Subnet Troubleshooting](Ticket-004-Subnet-Troubleshooting.md)

## Skills Demonstrated

- LAN configuration
- Static IPv4 addressing
- Cisco IOS administration
- Layer 2 switching
- MAC address learning
- ARP and ICMP packet analysis
- Subnet identification
- Network troubleshooting
- Root cause analysis
- Connectivity verification
- Technical documentation

## Lessons Learned

- Switches learn source MAC addresses.
- Switches forward known unicast frames using destination MAC addresses.
- ARP resolves local IPv4 addresses to MAC addresses.
- Layer 2 switches do not decrement IPv4 TTL.
- Different IP addresses can belong to the same subnet.
- Physical connectivity does not guarantee correct IP configuration.
- Every technical repair must be verified.

## Final Outcome

Successfully configured, tested, analyzed, and troubleshot a simulated local area network.

This project represents hands-on technical training using Cisco Packet Tracer.

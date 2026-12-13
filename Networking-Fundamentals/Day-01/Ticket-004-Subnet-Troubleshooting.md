
# IT Support Ticket #004 — Subnet Configuration Troubleshooting

## Ticket Information

- Category: Network Connectivity
- Priority: Medium
- Environment: Cisco Packet Tracer
- Classification: Unaided Troubleshooting Lab
- Status: Resolved

## Problem Description

PC2 was unable to communicate with other
workstations despite having an active
physical network connection.

## Troubleshooting Steps

1. Inspected the physical network connections.
2. Executed ipconfig /all to investigate
   the workstation's network configuration.
3. Performed a ping test from PC0 to PC2.
4. Confirmed that network communication failed.
5. Compared the IPv4 addresses and subnet masks.
6. Identified a mismatch in the network portions
   of the IPv4 addresses.

## Root Cause

PC2 was configured on a different IPv4 subnet
from PC0.

Although both computers were connected to
the same Layer 2 switch, no router was
available to provide communication between
the two IP networks.

## Resolution

Reconfigured PC2's static IPv4 address
to match the network portion of PC0 while
maintaining a unique host address.

## Expected Network Configuration

| Device | IPv4 Address | Subnet Mask |
|---|---|---|
| PC0 | 192.168.10.10 | 255.255.255.0 |
| PC1 | 192.168.10.20 | 255.255.255.0 |
| PC2 | 192.168.10.30 | 255.255.255.0 |

Network Address: 192.168.10.0/24

## Commands Used

    ipconfig /all
    ping

## Verification

Repeated the ping test from PC0 to PC2
after correcting the network configuration.

Confirmed that communication was restored.

## Skills Demonstrated

- Independent troubleshooting
- Physical connectivity investigation
- IPv4 configuration analysis
- Subnet identification
- Layer 3 troubleshooting
- Root cause analysis
- Connectivity verification
- Technical documentation

## Lessons Learned

Different IP addresses can belong to
the same subnet.

For a /24 subnet, the first three octets
represent the network portion, while the
last octet represents the host portion.

Devices must have unique valid host addresses.

A functioning physical connection does not
guarantee correct Layer 3 configuration.

## Final Outcome

Successfully diagnosed and resolved a
subnet configuration mismatch without
step-by-step troubleshooting instructions.

This exercise was performed independently
using a previously practiced fault in a
simulated networking environment.

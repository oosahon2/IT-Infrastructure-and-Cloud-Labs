
# IT Support Ticket #002 — IP Configuration Failure

## Ticket Information

- Category: Network Connectivity
- Priority: Medium
- Environment: Cisco Packet Tracer
- Status: Resolved
- Classification: Guided Break/Fix Lab

## Problem Description

PC0 was unable to communicate with PC2.
Initial ping requests timed out.

## Troubleshooting Steps

1. Executed a ping test from PC0 to PC2.
2. Confirmed the connectivity failure.
3. Accessed PC2 and executed ipconfig.
4. Examined the IPv4 address and subnet mask.
5. Identified an incorrect static IP address.

## Root Cause

PC2 was configured with an incorrect IPv4
address, placing it on a different subnet
from the other workstations.

| Setting | Incorrect | Correct |
|---|---|---|
| IPv4 Address | 192.168.20.30 | 192.168.10.30 |
| Subnet Mask | 255.255.255.0 | 255.255.255.0 |
| Network | 192.168.20.0/24 | 192.168.10.0/24 |

No router was available to provide
communication between the two networks.

## Resolution

Accessed PC2's IP Configuration settings
and corrected its IPv4 address to
192.168.10.30.

Retained the subnet mask of 255.255.255.0.

## Verification

Repeated the following command from PC0:

    ping 192.168.10.30

Confirmed successful network communication
between PC0 and PC2.

## Commands Used

    ipconfig
    ping 192.168.10.30

## Skills Demonstrated

- IPv4 configuration
- Network connectivity troubleshooting
- Subnet identification
- Root cause analysis
- Connectivity verification
- Technical documentation

## Lessons Learned

A functioning physical connection does not
guarantee correct network configuration.

Devices on the same subnet require matching
network portions and unique host addresses.

Every configuration change must be followed
by verification.

## Outcome

Successfully restored LAN connectivity
by correcting the workstation's IPv4
configuration.

This exercise represents hands-on technical
training in a simulated network environment.

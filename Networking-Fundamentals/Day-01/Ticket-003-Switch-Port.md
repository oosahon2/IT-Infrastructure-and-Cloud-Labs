
# IT Support Ticket #003 — Switch Port Troubleshooting

## Ticket Information

- Category: Network Connectivity
- Priority: Medium
- Environment: Cisco Packet Tracer
- Equipment: Cisco 2960 Switch
- Classification: Guided Break/Fix Lab
- Status: Resolved

## Problem Description

PC0 was unable to communicate with PC2.
Initial connectivity testing resulted in
100% packet loss.

## Troubleshooting Steps

1. Executed a ping test from PC0 to PC2.
2. Confirmed that all ping requests timed out.
3. Accessed the Cisco switch CLI.
4. Executed the following command:

       show interfaces status

5. Identified that FastEthernet0/3 was disabled.
6. Confirmed that the other connected switch
   ports remained operational.

## Root Cause

Switch interface FastEthernet0/3, connected
to PC2, was administratively shut down.

This prevented PC2 from communicating with
other devices on the local network.

## Resolution

Executed the following Cisco IOS commands:

    enable
    configure terminal
    interface fastEthernet 0/3
    no shutdown
    end

These commands administratively enabled
the affected switch interface.

## Verification

Executed:

    show interfaces status

Confirmed that FastEthernet0/3 changed
from disabled to connected.

Performed an additional connectivity test
from PC0:

    ping 192.168.10.30

## Before and After Results

| Measurement | Before | After |
|---|---|---|
| Interface Status | Disabled | Connected |
| Packets Sent | 4 | 4 |
| Packets Received | 0 | 4 |
| Packet Loss | 100% | 0% |
| Connectivity | Failed | Restored |

## Skills Demonstrated

- Cisco IOS command-line navigation
- Switch interface administration
- Network connectivity troubleshooting
- Interface status investigation
- Root cause analysis
- Configuration management
- End-to-end connectivity verification
- Technical documentation

## Lessons Learned

An administratively disabled switch port
does not necessarily indicate a faulty
Ethernet cable or damaged hardware.

Interface status and end-to-end connectivity
must both be verified following a repair.

In a production environment, authorization
must be obtained before enabling a
disabled switch interface.

## Final Outcome

Successfully restored network connectivity
between PC0 and PC2 by enabling
FastEthernet0/3.

This exercise represents hands-on technical
training in a simulated networking environment.

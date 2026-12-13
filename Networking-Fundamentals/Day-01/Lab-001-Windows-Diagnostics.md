
# Lab 001 — Windows Network Diagnostics

## Objective

Develop practical networking and troubleshooting
skills using Windows command-line utilities.

## Lab Environment

- Windows 11
- Windows Command Prompt
- Wireless network connection
- TCP/IP networking

## Technical Objectives

- Investigate network configuration.
- Verify local and external connectivity.
- Investigate DNS resolution.
- Examine ARP cache entries.
- Analyze IPv4 routing tables.
- Investigate default gateway behavior.
- Perform traceroute analysis.

## Exercise 1 — Network Configuration

Command:

    ipconfig /all

Examined the following configuration details:

- IPv4 address
- Physical MAC address
- Subnet mask
- Default gateway
- DHCP server
- DNS servers
- DHCP lease information

## Exercise 2 — Connectivity Testing

Commands:

    ping 127.0.0.1
    ping 8.8.8.8
    ping google.com

Successfully verified local TCP/IP stack
functionality and external connectivity.

The external IP connectivity test returned
four successful replies with 0% packet loss.

## Exercise 3 — DNS Troubleshooting

Command:

    nslookup google.com

Successfully resolved the domain name
to IPv4 and IPv6 addresses.

Demonstrated the difference between
IP connectivity and DNS resolution.

## Exercise 4 — ARP Cache Investigation

Command:

    arp -a

Examined dynamic IPv4-to-MAC address
mappings and identified the default
gateway's MAC address entry.

## Exercise 5 — Routing Table Analysis

Command:

    route print -4

Examined the IPv4 routing table and
identified the default route.

Investigated network destinations,
subnet masks, gateways, interfaces,
and routing metrics.

## Exercise 6 — Traceroute Analysis

Command:

    tracert -d 8.8.8.8

Successfully traced the network path
to the destination in eight hops.

All displayed traceroute probes
received responses.

## Troubleshooting Scenario

The default gateway did not respond
to direct ping requests, despite
external connectivity functioning normally.

### Investigation

- Verified external IP connectivity.
- Confirmed successful DNS resolution.
- Examined the ARP cache.
- Verified the default IPv4 route.
- Performed traceroute analysis.

### Probable Explanation

The default gateway may have been
configured to ignore ICMP Echo Requests
while continuing to forward network traffic.

The gateway responded to traceroute probes.

The exact gateway filtering policy
was not independently confirmed.

## Verification Results

| Test | Result |
|---|---|
| Local TCP/IP stack | Successful |
| Assigned IPv4 address | Successful |
| Default gateway ping | Timed out |
| External IP connectivity | Successful |
| DNS resolution | Successful |
| Gateway ARP mapping | Present |
| Default route | Present |
| Traceroute | Successful |

## Skills Demonstrated

- Windows network diagnostics
- TCP/IP fundamentals
- DNS investigation
- DHCP configuration analysis
- ARP cache analysis
- IPv4 routing fundamentals
- ICMP and TTL fundamentals
- Evidence-based troubleshooting
- Technical documentation

## Lessons Learned

A failed ping does not necessarily
indicate a network outage.

Multiple diagnostic commands should
be used before determining a root cause.

Technical conclusions must be supported
by observable evidence.

## Final Outcome

Successfully investigated and analyzed
Windows network configuration,
connectivity, DNS resolution,
ARP mappings, and routing behavior.

This project represents practical
technical training and non-disruptive
network diagnostics.

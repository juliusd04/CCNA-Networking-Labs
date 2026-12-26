# Day 11 – Configuring Static Routes

## Lab Overview

This lab focused on configuring static routes across multiple Cisco routers to establish communication between devices located on separate networks.

I configured router hostnames, IPv4 addresses, subnet masks, interface descriptions, and default gateways. I then manually configured static routes, examined routing tables, and verified bidirectional connectivity using ping and traceroute.

## Tools Used

- Cisco Packet Tracer
- Cisco IOS CLI
- PC Command Prompt

## Lab Objectives

- Configure router hostnames and interfaces.
- Assign IPv4 addresses and subnet masks.
- Configure default gateways on end devices.
- Examine directly connected and local routing table entries.
- Configure static routes using next-hop IP addresses.
- Establish communication between remote networks.
- Verify connectivity and packet forwarding paths.

## Network Topology

The network consists of:

- 3 Cisco 2911 routers
- 2 Cisco 2960-24TT switches
- 2 end devices
- 4 separate IPv4 networks

![Network Topology](Screenshot%202026-12-24%20221325.png)

### Logical Network Path

PC1 → SW1 → R1 → R2 → R3 → SW2 → PC2

### Network Addressing

| Network | Subnet Mask | Purpose |
|---------|-------------|---------|
| 192.168.1.0/24 | 255.255.255.0 | PC1 LAN |
| 192.168.12.0/24 | 255.255.255.0 | R1 to R2 |
| 192.168.13.0/24 | 255.255.255.0 | R2 to R3 |
| 192.168.3.0/24 | 255.255.255.0 | PC2 LAN |

### Device Addressing

| Device | Interface | IPv4 Address | Prefix |
|--------|-----------|--------------|--------|
| PC1 | FastEthernet0 | 192.168.1.1 | /24 |
| R1 | G0/1 | 192.168.1.254 | /24 |
| R1 | G0/0 | 192.168.12.1 | /24 |
| R2 | G0/0 | 192.168.12.2 | /24 |
| R2 | G0/1 | 192.168.13.2 | /24 |
| R3 | G0/0 | 192.168.13.3 | /24 |
| R3 | G0/1 | 192.168.3.254 | /24 |
| PC2 | FastEthernet0 | 192.168.3.1 | /24 |

## 1. Router Configuration

I configured all three routers with hostnames, IPv4 addresses, subnet masks, and interface descriptions. I enabled the required interfaces using the no shutdown command.

### R1 Configuration

```bash
enable
configure terminal
hostname R1

interface g0/1
ip address 192.168.1.254 255.255.255.0
description ## to SW1 ##
no shutdown

interface g0/0
ip address 192.168.12.1 255.255.255.0
description ## to R2 ##
no shutdown

do show ip interface brief
```

![R1 Interface Configuration](Screenshot%202026-12-24%20222152.png)

R1 connects the PC1 local area network to R2.

### R2 Configuration

```bash
enable
configure terminal
hostname R2

interface g0/0
ip address 192.168.12.2 255.255.255.0
description ## to R1 ##
no shutdown

interface g0/1
ip address 192.168.13.2 255.255.255.0
description ## to R3 ##
no shutdown

do show ip interface brief
```

![R2 Interface Configuration](Screenshot%202026-12-24%20222136.png)

R2 acts as an intermediate router, forwarding traffic between R1 and R3.

### R3 Configuration

```bash
enable
configure terminal
hostname R3

interface g0/0
ip address 192.168.13.3 255.255.255.0
description ## to R2 ##
no shutdown

interface g0/1
ip address 192.168.3.254 255.255.255.0
description ## to SW2 ##
no shutdown

do show ip interface brief
```

![R3 Interface Configuration](Screenshot%202026-12-24%20222118.png)

R3 connects R2 to the PC2 local area network.

### Interface Status Verification

I used the following command to verify the configured interfaces:

```bash
show ip interface brief
```

All six configured router interfaces successfully reached an up/up operational state.

Unused router interfaces remained administratively down.

The switches did not require additional configuration for this lab.

## 2. End Device Configuration

I manually configured both PCs with static IPv4 addresses, subnet masks, and default gateways.

### PC1 Configuration

- IPv4 Address: 192.168.1.1
- Subnet Mask: 255.255.255.0
- Default Gateway: 192.168.1.254

![PC1 IPv4 Configuration](Screenshot%202026-12-24%20222320.png)

![PC1 Default Gateway](Screenshot%202026-12-24%20222301.png)

### PC2 Configuration

- IPv4 Address: 192.168.3.1
- Subnet Mask: 255.255.255.0
- Default Gateway: 192.168.3.254

![PC2 IPv4 Configuration](Screenshot%202026-12-24%20222238.png)

![PC2 Default Gateway](Screenshot%202026-12-24%20222221.png)

The default gateways allow each PC to forward traffic destined for networks outside its local subnet to its respective router.

## 3. Initial Routing Table Analysis

Before configuring static routes, I examined the routing tables on all three routers using:

```bash
show ip route
```

At this stage, the routers contained directly connected and local routes associated with their configured interfaces.

### R1 Initial Routing Table

![R1 Initial Routing Table](Screenshot%202026-12-24%20222503.png)

### R2 Initial Routing Table

![R2 Initial Routing Table](Screenshot%202026-12-24%20222713.png)

### R3 Initial Routing Table

![R3 Initial Routing Table](Screenshot%202026-12-24%20222910.png)

### Routing Table Codes

| Code | Route Type | Description |
|------|------------|-------------|
| C | Connected | A network directly connected to a router interface |
| L | Local | The IPv4 address assigned to a router interface |
| S | Static | A route manually configured by an administrator |

Connected and local routes are automatically added to the routing table when an appropriately configured interface becomes operational.

However, the routers initially lacked routes to the remote LANs required for communication between PC1 and PC2.

## 4. Static Route Configuration

Static routes were manually configured to provide the routers with forwarding information for the remote networks.

The following command syntax was used:

```bash
ip route [destination network] [subnet mask] [next-hop IP address]
```

- Destination network: The remote network the router needs to reach.
- Subnet mask: Identifies the network portion of the destination address.
- Next-hop IP address: The address of the neighboring router to which traffic should be forwarded.

### R1 Static Route

R1 required a route to the PC2 network through R2.

```bash
configure terminal
ip route 192.168.3.0 255.255.255.0 192.168.12.2
do show ip route
```

![R1 Static Route](Screenshot%202026-12-24%20222639.png)

This route instructs R1 to forward traffic destined for the 192.168.3.0/24 network to R2.

### R2 Static Routes

R2 required routes to both remote LANs.

```bash
configure terminal
ip route 192.168.3.0 255.255.255.0 192.168.13.3
ip route 192.168.1.0 255.255.255.0 192.168.12.1
do show ip route
```

![R2 Static Routes](Screenshot%202026-12-24%20222841.png)

Traffic destined for the PC1 network is forwarded toward R1, while traffic destined for the PC2 network is forwarded toward R3.

### R3 Static Route

R3 required a route to the PC1 network through R2.

```bash
configure terminal
ip route 192.168.1.0 255.255.255.0 192.168.13.2
do show ip route
```

![R3 Static Route](Screenshot%202026-12-24%20223025.png)

This route instructs R3 to forward traffic destined for the 192.168.1.0/24 network to R2.

### Static Route Summary

| Router | Destination Network | Next-Hop Address |
|--------|---------------------|------------------|
| R1 | 192.168.3.0/24 | 192.168.12.2 |
| R2 | 192.168.1.0/24 | 192.168.12.1 |
| R2 | 192.168.3.0/24 | 192.168.13.3 |
| R3 | 192.168.1.0/24 | 192.168.13.2 |

A total of four static routes were configured to establish bidirectional communication between the two LANs.

## 5. Packet Forwarding Process

### PC1 to PC2

When PC1 sends traffic to PC2:

1. PC1 determines that the destination is outside its local subnet.
2. PC1 forwards the traffic to its default gateway, R1.
3. R1 examines its routing table and forwards the packet to R2.
4. R2 examines its routing table and forwards the packet to R3.
5. R3 identifies the destination network as directly connected.
6. R3 forwards the packet through SW2 to PC2.

### PC2 to PC1

Return traffic follows the reverse path:

PC2 → SW2 → R3 → R2 → R1 → SW1 → PC1

This demonstrates the importance of configuring both forward and return routes. Successful communication requires routers to know how to reach the destination network in both directions.

## 6. Connectivity Verification

After configuring the static routes, I tested connectivity between PC1 and PC2 using the ping command.

### PC1 to PC2

```bash
ping 192.168.3.1
```

The initial ping test experienced three request timeouts, with one successful reply.

I repeated the test and successfully received all four replies.

![PC1 Ping and Traceroute](Screenshot%202026-12-24%20223246.png)

The initial timeouts may have been caused by ARP resolution across the network segments. The exact cause was not independently verified.

### PC2 to PC1

```bash
ping 192.168.1.1
```

All four packets were successfully received with no packet loss.

![PC2 Ping and Traceroute](Screenshot%202026-12-24%20223340.png)

### Connectivity Results

| Source | Destination | Packets Received | Packet Loss | Average RTT |
|--------|-------------|------------------|-------------|-------------|
| PC1 | PC2 (Initial Test) | 1/4 | 75% | 0 ms |
| PC1 | PC2 (Second Test) | 4/4 | 0% | 1 ms |
| PC2 | PC1 | 4/4 | 0% | 0 ms |

The final ping tests confirmed successful bidirectional communication between the two remote networks.

## 7. Traceroute Verification

I used the tracert command to verify the routing path taken by packets in both directions.

### PC1 to PC2

```bash
tracert 192.168.3.1
```

| Hop | IP Address | Device |
|-----|------------|--------|
| 1 | 192.168.1.254 | R1 |
| 2 | 192.168.12.2 | R2 |
| 3 | 192.168.13.3 | R3 |
| 4 | 192.168.3.1 | PC2 |

### PC2 to PC1

```bash
tracert 192.168.1.1
```

| Hop | IP Address | Device |
|-----|------------|--------|
| 1 | 192.168.3.254 | R3 |
| 2 | 192.168.13.2 | R2 |
| 3 | 192.168.12.1 | R1 |
| 4 | 192.168.1.1 | PC1 |

Both traceroute tests successfully completed and confirmed that traffic traveled through all three routers before reaching the destination.

The Layer 2 switches did not appear as individual hops because they forward Ethernet frames without decrementing the IPv4 TTL.

## 8. Troubleshooting and Verification

During the configuration process, I encountered minor Cisco IOS command syntax errors and corrected them before continuing.

I also observed that some router interfaces initially displayed an up/down state before transitioning to up/up.

I verified the network by:

- Checking router interface status.
- Reviewing IPv4 addresses and subnet masks.
- Examining routing tables before and after static route configuration.
- Verifying next-hop IP addresses.
- Repeating connectivity tests after initial timeouts.
- Confirming the forwarding path using traceroute.

This reinforced the importance of verifying configurations throughout the implementation process.

## Commands Practiced

| Command | Purpose |
|---------|---------|
| enable | Enter privileged EXEC mode |
| configure terminal | Enter global configuration mode |
| hostname | Configure a device hostname |
| interface | Select a network interface |
| ip address | Assign an IPv4 address and subnet mask |
| description | Document an interface |
| no shutdown | Administratively enable an interface |
| show ip interface brief | Verify IP addresses and interface states |
| show ip route | Examine the routing table |
| ip route | Configure a static route |
| do | Execute EXEC commands from configuration mode |
| ping | Verify network connectivity |
| tracert | Identify the routing path to a destination |

## Skills Developed

- Static route configuration
- Multi-router network configuration
- IPv4 addressing and subnetting
- Next-hop IP address identification
- Routing table analysis
- Inter-network communication
- Default gateway configuration
- Cisco IOS configuration
- Network troubleshooting
- Connectivity and routing path verification

## Packet Tracer Lab File

The completed Cisco Packet Tracer lab file is included in this repository for hands-on review and replication.

[Download Completed Packet Tracer Lab](Day%2011%20Lab%20-%20Configuring%20Static%20Routes%20COMPLETED.pkt)

The file can be opened using Cisco Packet Tracer to examine the network topology, router configurations, static routes, and connectivity between remote networks.

### Instructions

1. Download the completed .pkt file from this repository.
2. Open the file using Cisco Packet Tracer.
3. Examine the network topology and device configurations.
4. Review the routing tables on R1, R2, and R3.
5. Perform ping and traceroute tests between PC1 and PC2.

## Key Takeaways

This lab strengthened my understanding of how routers forward packets between separate IPv4 networks.

I learned how to configure static routes using destination networks, subnet masks, and next-hop IP addresses. I also gained practical experience examining routing tables and understanding the importance of configuring both forward and return routes.

By using ping and traceroute, I successfully verified connectivity between remote networks and confirmed the path taken by packets across multiple routers.

This lab builds upon my previous experience with IPv4 addressing, Ethernet switching, and router interface configuration.

## Lab Reference

Jeremy's IT Lab – Free CCNA Course

Day 11: Configuring Static Routes

## Status

Completed – Static Route Configuration and Bidirectional Connectivity Verification

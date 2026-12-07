# Day 5/6 - Analyzing Ethernet Switching

## Lab Overview

This lab focuses on understanding how Ethernet switches operate within a local area network (LAN). Using Cisco Packet Tracer, I analyzed how switches dynamically learn MAC addresses, forward Ethernet frames, and flood broadcast traffic. I also examined how ARP and ICMP work together to establish communication between devices on the same network.

## Tools Used

- Cisco Packet Tracer
- Cisco IOS CLI
- Packet Tracer Simulation Mode
- PC Command Prompt

## Network Topology

The network consists of two Cisco 2960 switches and four PCs connected within the 192.168.1.0/24 network.

![Network Topology](Screenshot%202026-11-10%20181539.png)

| Device | IP Address | Connected Switch | Interface |
|--------|------------|------------------|-----------|
| PC1 | 192.168.1.1 | SW1 | Fa0/1 |
| PC2 | 192.168.1.2 | SW1 | Fa0/2 |
| PC3 | 192.168.1.3 | SW2 | Fa0/1 |
| PC4 | 192.168.1.4 | SW2 | Fa0/2 |

SW1 and SW2 are interconnected through their GigabitEthernet0/1 interfaces.

## Lab Objectives

- Understand Ethernet frame forwarding and flooding.
- Analyze ARP requests and replies.
- Observe ICMP traffic using Simulation Mode.
- Examine dynamically learned MAC addresses.
- Identify the interfaces associated with each MAC address.
- Clear dynamic MAC address entries from both switches.

## Lab Activities

### 1. Analyzing ARP Traffic

At the beginning of the lab, both switches had empty MAC address tables, and all PCs had empty ARP tables.

I initiated a ping from PC1 to PC3. Before the ICMP Echo Request could be transmitted, PC1 needed to resolve the destination IP address to a MAC address.

PC1 generated an ARP broadcast request, which was flooded by SW1 and SW2 throughout the local network. PC2, PC3, and PC4 received the broadcast, but only PC3 responded because its IP address matched the requested destination.

I used Packet Tracer Simulation Mode to observe the ARP request and reply as they traveled through the network.

![ARP Traffic Simulation](Screenshot%202026-11-10%20182056.png)

*ARP broadcast traffic traveling through both switches, followed by the ARP reply from PC3.*

### 2. Testing Connectivity with ICMP

After ARP resolution was completed, ICMP traffic traveled between PC1 and PC3 through both switches.

Traffic path:

PC1 → SW1 → SW2 → PC3

The ICMP Echo Reply followed the reverse path.

![ICMP Traffic Simulation](Screenshot%202026-11-10%20182101.png)

*ICMP traffic traveling between PC1 and PC3 in Simulation Mode.*

I verified connectivity using the following command on PC1:

```bash
ping 192.168.1.3
```

Results:

- Packets sent: 4
- Packets received: 4
- Packets lost: 0
- Packet loss: 0%
- Average round-trip time: 7 ms

![Successful Ping Test](Screenshot%202026-11-10%20182047.png)

*Successful connectivity test between PC1 and PC3 with zero packet loss.*

### 3. Examining the ARP Table

I used the following command on PC1 to examine its ARP table:

```bash
arp -a
```

The ARP table contained the following dynamically learned entry:

| IP Address | MAC Address | Type |
|------------|-------------|------|
| 192.168.1.3 | 0004.9a6e.d870 | Dynamic |

![PC1 ARP Table](Screenshot%202026-11-10%20182522.png)

*PC1's ARP table displaying the dynamically learned MAC address of PC3.*

This demonstrated how an end device maintains a mapping between an IPv4 address and its corresponding MAC address.

### 4. Analyzing MAC Address Tables

After generating additional network traffic, I accessed the CLI of both switches and examined their MAC address tables.

```bash
enable
show mac address-table
```

Both switches dynamically learned the MAC addresses of all four PCs.

#### SW1 MAC Address Table

| Device | MAC Address | Interface | Type |
|--------|-------------|-----------|------|
| PC1 | 00d0.d3ad.9cab | Fa0/1 | Dynamic |
| PC2 | 0060.5c56.14d3 | Fa0/2 | Dynamic |
| PC3 | 0004.9a6e.d870 | Gi0/1 | Dynamic |
| PC4 | 0001.647b.3119 | Gi0/1 | Dynamic |

![SW1 MAC Address Table](Screenshot%202026-11-10%20192127.png)

*SW1 displaying four dynamically learned MAC addresses, including two learned through its GigabitEthernet0/1 interface.*

#### SW2 MAC Address Table

| Device | MAC Address | Interface | Type |
|--------|-------------|-----------|------|
| PC1 | 00d0.d3ad.9cab | Gi0/1 | Dynamic |
| PC2 | 0060.5c56.14d3 | Gi0/1 | Dynamic |
| PC3 | 0004.9a6e.d870 | Fa0/1 | Dynamic |
| PC4 | 0001.647b.3119 | Fa0/2 | Dynamic |

![SW2 MAC Address Table](Screenshot%202026-11-10%20192440.png)

*SW2 displaying dynamically learned MAC addresses for both directly connected and remotely connected PCs.*

All four dynamically learned MAC addresses were associated with VLAN 1.

This demonstrated how switches learn source MAC addresses from incoming Ethernet frames and associate them with the interfaces on which the frames arrive.

I also observed that multiple MAC addresses can be associated with a single switch interface when additional devices are reachable through another switch.

### 5. Clearing Dynamic MAC Address Entries

I cleared the dynamically learned MAC addresses on both SW1 and SW2 using the following command:

```bash
clear mac address-table dynamic
```

I then verified that the entries had been removed by running:

```bash
show mac address-table
```

#### SW1 After Clearing Dynamic Entries

![SW1 Cleared MAC Address Table](Screenshot%202026-11-10%20192713.png)

*SW1 displaying an empty MAC address table after clearing its dynamic entries.*

#### SW2 After Clearing Dynamic Entries

![SW2 Cleared MAC Address Table](Screenshot%202026-11-10%20192626.png)

*SW2 displaying an empty MAC address table after clearing its dynamic entries.*

Both switches displayed empty MAC address tables following the operation.

As new Ethernet frames enter the switches, they can dynamically relearn source MAC addresses.

### 6. Cisco IOS Troubleshooting

While examining SW1, I initially attempted to execute the MAC address table command from interface configuration mode and received an invalid input error.

I resolved the issue by returning to privileged EXEC mode and executing the command successfully.

This reinforced my understanding of Cisco IOS command modes and the importance of executing commands in the appropriate mode.

## Commands Used

| Command | Purpose |
|---------|---------|
| `ping 192.168.1.3` | Verify connectivity between PC1 and PC3 |
| `arp -a` | Display the PC's ARP table |
| `enable` | Enter privileged EXEC mode |
| `show mac address-table` | Display learned MAC addresses and associated interfaces |
| `clear mac address-table dynamic` | Remove dynamically learned MAC address entries |
| `exit` | Return to the previous CLI mode |

## Key Takeaways

- Ethernet switches operate primarily at Layer 2 of the OSI model.
- Switches dynamically learn MAC addresses by examining the source MAC address of incoming frames.
- Broadcast frames are flooded through eligible interfaces within the same VLAN, excluding the incoming interface.
- Unknown unicast frames are flooded through eligible interfaces within the same VLAN, excluding the incoming interface.
- Known unicast frames are forwarded through the interface associated with the destination MAC address when that interface differs from the incoming interface.
- ARP resolves IPv4 addresses to MAC addresses within a local network.
- ARP tables and MAC address tables serve different purposes.
- Multiple MAC addresses can be learned through a single switch interface.
- Dynamic MAC address entries can be manually cleared and automatically relearned.

## Skills Demonstrated

- Ethernet LAN Switching
- Layer 2 Networking
- MAC Address Table Analysis
- ARP and ICMP Analysis
- Network Traffic Simulation
- Cisco IOS CLI
- Network Connectivity Troubleshooting

## Lab Source

Jeremy's IT Lab - CCNA 200-301 Course, Days 5 and 6: Ethernet LAN Switching.

# Day 09 – Interface Configuration

## Lab Overview

This lab focused on configuring router and switch interfaces using Cisco IOS in Cisco Packet Tracer. I configured device hostnames, assigned static IPv4 addresses, manually configured interface speed and duplex settings, added interface descriptions, and disabled unused switch ports.

I also performed network troubleshooting, verified connectivity between end devices, and observed ARP and ICMP communication using Packet Tracer Simulation Mode.

## Tools Used

- Cisco Packet Tracer
- Cisco IOS CLI
- PC Command Prompt
- Packet Tracer Simulation Mode

## Lab Objectives

- Configure router and switch hostnames.
- Assign IPv4 addresses and subnet masks.
- Manually configure interface speed and duplex settings.
- Configure interface descriptions.
- Disable unused network interfaces.
- Identify and troubleshoot interface configuration issues.
- Verify connectivity between end devices.
- Analyze ARP and ICMP communication.

## Network Topology

The network consists of one Cisco 2911 router, two Cisco 2960-24TT switches, and four end devices operating within the same IPv4 subnet.

![Network Topology](Screenshot%202026-12-15%20204012.webp)

### Network Addressing

- Network: 172.16.0.0/16
- Subnet Mask: 255.255.0.0
- Default Gateway: 172.16.255.254

| Device | Interface | IPv4 Address | Prefix |
|--------|-----------|--------------|--------|
| R1 | G0/0 | 172.16.255.254 | /16 |
| PC1 | FastEthernet0 | 172.16.0.1 | /16 |
| PC2 | FastEthernet0 | 172.16.0.2 | /16 |
| PC3 | FastEthernet0 | 172.16.0.3 | /16 |
| PC4 | FastEthernet0 | 172.16.0.4 | /16 |

## 1. Router Configuration

I configured the hostname of the router, assigned an IPv4 address to GigabitEthernet0/0, added an interface description, and enabled the interface.

```bash
enable
configure terminal
hostname R1
interface g0/0
ip address 172.16.255.254 255.255.0.0
description ## R1 to SW1 ##
no shutdown
do show ip interface brief
```

The interface successfully transitioned from administratively down to an up/up operational state.

![Router Configuration](Screenshot%202026-12-15%20204518.png)

## 2. End Device Configuration

I manually assigned static IPv4 addresses and subnet masks to all four PCs.

### PC1

![PC1 Configuration](Screenshot%202026-12-15%20205227.webp)

### PC2

![PC2 Configuration](Screenshot%202026-12-15%20205320.webp)

### PC3

![PC3 Configuration](Screenshot%202026-12-15%20205358.webp)

### PC4

![PC4 Configuration](Screenshot%202026-12-15%20205424.webp)

## 3. SW1 Interface Configuration

I configured SW1 with appropriate interface descriptions and manually configured the speed and duplex settings on interfaces connected to other networking devices.

```bash
enable
configure terminal
hostname SW1

interface g0/1
speed 1000
duplex full
description # to R1 #

interface g0/2
speed 100
duplex full
description # to SW2 #
```

Interfaces connected to end devices were left to automatically negotiate speed and duplex.

### Disabling Unused Interfaces

I used the interface range command to configure multiple interfaces simultaneously.

```bash
interface range f0/1-2
description # endhosts #

interface range f0/3-24
description # not in use #
shutdown
```

I then verified the interface status using:

```bash
do show interfaces status
```

![SW1 Final Interface Status](Screenshot%202026-12-15%20211259.png)

### SW1 Final Interface Configuration

| Interface | Connection | Speed | Duplex | Status |
|-----------|------------|-------|--------|--------|
| G0/1 | R1 | 1000 Mbps | Full | Connected |
| G0/2 | SW2 | 100 Mbps | Full | Connected |
| F0/1 | PC1 | Auto | Auto | Connected |
| F0/2 | PC2 | Auto | Auto | Connected |
| F0/3-24 | Unused | Auto | Auto | Disabled |

## 4. SW2 Interface Configuration

I configured SW2 with interface descriptions, manual speed and duplex settings, and administratively disabled unused interfaces.

The final interface configuration was verified using the show interfaces status command.

![SW2 Initial Interface Status](Screenshot%202026-12-15%20211406.png)

![SW2 Final Interface Status](Screenshot%202026-12-15%20212228.png)

### SW2 Final Interface Configuration

| Interface | Connection | Speed | Duplex | Status |
|-----------|------------|-------|--------|--------|
| G0/1 | SW1 | 100 Mbps | Full | Connected |
| G0/2 | Unused | Auto | Auto | Disabled |
| F0/1 | PC3 | Auto | Auto | Connected |
| F0/2 | PC4 | Auto | Auto | Connected |
| F0/3-24 | Unused | Auto | Auto | Disabled |

## 5. Network Troubleshooting

During the configuration process, I encountered and corrected multiple interface configuration issues.

### Interface Speed Mismatch

SW2's GigabitEthernet0/1 interface was initially configured at 1000 Mbps, while the corresponding interface on SW1 was configured at 100 Mbps.

This mismatch prevented the connection from operating correctly.

![Interface Speed Mismatch](Screenshot%202026-12-15%20212217.png)

I corrected the issue by configuring SW2's interface to match SW1.

```bash
interface g0/1
speed 100
duplex full
```

The interface successfully returned to a connected state.

This demonstrated the importance of verifying compatible speed and duplex settings on both ends of a network connection.

### Accidentally Disabled Active Interfaces

While configuring an interface range on SW2, I initially disabled all 24 FastEthernet interfaces, including the interfaces connected to PC3 and PC4.

I corrected the issue by selecting the two active interfaces and enabling them again.

```bash
interface range f0/1-2
no shutdown
description # to endhosts #
```

![Restoring Active Interfaces](Screenshot%202026-12-15%20211802.webp)

Both interfaces successfully returned to an operational state.

This reinforced the importance of verifying interface ranges before applying configuration changes.

### Cisco IOS Command Modes

I also encountered invalid and incomplete commands during the configuration process.

I corrected these issues by entering the appropriate configuration mode, using the correct command syntax, and using the do keyword to execute verification commands while remaining in configuration mode.

## 6. Basic Network Hardening

A total of 45 unused switch interfaces were administratively disabled.

| Device | Disabled Interfaces |
|--------|---------------------|
| SW1 | 22 |
| SW2 | 23 |
| Total | 45 |

Disabling unused switch interfaces is a basic network security practice that reduces opportunities for unauthorized physical network connections.

Interface descriptions also improve network documentation and make future troubleshooting easier.

## 7. Connectivity Verification

After configuring the network, I used PC4's command prompt to perform connectivity tests and verify network information.

### Ping Tests

```bash
ping 172.16.0.4
ping 172.16.0.1
ping 172.16.0.2
```

![Ping and ARP Verification](Screenshot%202026-12-15%20212951.png)

### Connectivity Results

| Source | Destination | Packets Received | Packet Loss | Average RTT |
|--------|-------------|------------------|-------------|-------------|
| PC4 | PC4 | 4/4 | 0% | 0 ms |
| PC4 | PC1 | 4/4 | 0% | 7 ms |
| PC4 | PC2 | 4/4 | 0% | 7 ms |

The successful ping tests between PC4, PC1, and PC2 confirmed connectivity across both switches.

The self-ping on PC4 verified that its local IPv4 stack responded successfully.

## 8. ARP Table Analysis

I used the arp -a command to examine dynamically learned IPv4-to-MAC address mappings on PC4.

```bash
arp -a
```

| IPv4 Address | MAC Address | Entry Type |
|--------------|-------------|------------|
| 172.16.0.1 | 0001.6484.DDAA | Dynamic |
| 172.16.0.2 | 0030.F21C.46E3 | Dynamic |

After communicating with PC1 and PC2, PC4 dynamically learned their MAC addresses and stored them in its ARP cache.

## 9. IP Configuration Verification

I used the ipconfig /all command to verify PC4's network configuration.

```bash
ipconfig /all
```

The output confirmed:

- IPv4 Address: 172.16.0.4
- Subnet Mask: 255.255.0.0
- Default Gateway: 172.16.255.254
- MAC Address: 00D0.9779.1524

![IP Configuration Verification](Screenshot%202026-12-15%20213153.png)

## 10. Packet Tracer Simulation

I used Simulation Mode to observe ARP and ICMP communication between devices.

### ARP Communication

![ARP Simulation](Screenshot%202026-12-15%20212727.webp)

The ARP request originated from PC4 and was broadcast through SW2 and SW1 to devices within the local broadcast domain.

PC1 responded with its MAC address, allowing PC4 to communicate directly with the destination device.

### ICMP Communication

![ICMP Simulation](Screenshot%202026-12-15%20212827.webp)

The ICMP Echo Request followed the path:

PC4 → SW2 → SW1 → PC1

The ICMP Echo Reply followed the reverse path:

PC1 → SW1 → SW2 → PC4

Because the devices were located within the same subnet, the ICMP traffic did not need to pass through the router.

## Commands Practiced

| Command | Purpose |
|---------|---------|
| enable | Enter privileged EXEC mode |
| configure terminal | Enter global configuration mode |
| hostname | Configure a device hostname |
| interface | Select an individual interface |
| interface range | Configure multiple interfaces |
| ip address | Assign an IPv4 address and subnet mask |
| speed | Manually configure interface speed |
| duplex full | Configure full-duplex communication |
| description | Document an interface |
| shutdown | Administratively disable an interface |
| no shutdown | Enable an interface |
| show ip interface brief | Verify IP addresses and interface states |
| show interfaces status | Verify switch interface settings |
| do | Execute EXEC commands from configuration mode |
| ping | Test network connectivity |
| arp -a | Display the ARP cache |
| ipconfig /all | Display detailed IP configuration |

## Skills Developed

- Cisco IOS configuration
- Router and switch interface management
- IPv4 addressing
- Ethernet speed and duplex configuration
- Network troubleshooting
- Interface status verification
- Basic network hardening
- Network documentation
- ARP and ICMP analysis
- Connectivity testing

## Key Takeaways

This lab strengthened my understanding of how router and switch interfaces are configured and managed within a local area network.

I gained additional experience troubleshooting interface speed mismatches, restoring disabled interfaces, and verifying network connectivity using Cisco IOS and end device commands.

I also learned how disabling unused switch ports and maintaining clear interface descriptions can contribute to network security and efficient network administration.

## Lab Reference

Jeremy's IT Lab – Free CCNA Course

Day 09: Interface Configuration

## Status

Completed – Interface Configuration and Connectivity Verification

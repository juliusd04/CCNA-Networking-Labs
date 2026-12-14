
# Day 08 – IPv4 Addressing and Router Configuration

## Lab Overview

This lab focuses on IPv4 addressing, Cisco IOS router configuration, and communication between separate networks. Using Cisco Packet Tracer, I configured three Gigabit Ethernet interfaces on a Cisco router, assigned static IPv4 addresses to end devices, and verified connectivity across different networks.

In addition to completing the router and end device configurations, I conducted independent experiments using traceroute, IP configuration commands, and Packet Tracer Simulation Mode to better understand Layer 3 communication and packet forwarding.

## Tools and Technologies

- Cisco Packet Tracer
- Cisco IOS Command Line Interface (CLI)
- Cisco 2911 Router
- Cisco 2960-24TT Switches
- IPv4 Addressing
- ICMP
- ARP
- Traceroute
- Packet Tracer Simulation Mode

## Network Topology

The network consists of one router, three switches, and three end devices distributed across three separate IPv4 networks.

- R1 connects all three networks through its Gigabit Ethernet interfaces.
- SW1 connects PC1 to R1.
- SW2 connects PC2 to R1.
- SW3 connects PC3 to R1.

![Network Topology](Screenshot%202026-12-12%20221513.webp)

### Logical Network Layout

```text
PC1 ---- SW1 ---- R1 ---- SW3 ---- PC3
                  |
                 SW2
                  |
                 PC2
```

## IPv4 Addressing Table

| Device | Interface | IPv4 Address | Subnet Mask | Prefix |
|---|---|---|---|---|
| R1 | G0/0 | 15.255.255.254 | 255.0.0.0 | /8 |
| R1 | G0/1 | 182.98.255.254 | 255.255.0.0 | /16 |
| R1 | G0/2 | 201.191.20.254 | 255.255.255.0 | /24 |
| PC1 | FastEthernet0 | 15.0.0.1 | 255.0.0.0 | /8 |
| PC2 | FastEthernet0 | 182.98.0.1 | 255.255.0.0 | /16 |
| PC3 | FastEthernet0 | 201.191.20.1 | 255.255.255.0 | /24 |

### Network Addressing

| Network Address | Traditional Address Class | Subnet Mask | Broadcast Address |
|---|---|---|---|
| 15.0.0.0/8 | Class A | 255.0.0.0 | 15.255.255.255 |
| 182.98.0.0/16 | Class B | 255.255.0.0 | 182.98.255.255 |
| 201.191.20.0/24 | Class C | 255.255.255.0 | 201.191.20.255 |

Each router interface was assigned the last usable IPv4 address of its respective network, while each PC was assigned the first usable address.

The lab demonstrates traditional classful addressing and different subnet mask lengths. Modern networks use Classless Inter-Domain Routing (CIDR) for more flexible address allocation.

**Note:** The public IPv4 address ranges in this lab are used exclusively within an isolated Packet Tracer simulation.

## Lab Objectives

- Configure a router hostname using Cisco IOS.
- Examine the initial status of router interfaces.
- Assign IPv4 addresses and subnet masks to router interfaces.
- Configure interface descriptions.
- Enable router interfaces and verify their operational status.
- Examine and save the running configuration.
- Configure static IPv4 addresses on end devices.
- Verify connectivity between separate networks.
- Analyze packet forwarding and routing behavior.

## 1. Initial Router Configuration

I accessed the router through its Cisco IOS CLI, entered privileged EXEC mode, and then entered global configuration mode.

```cisco
enable
configure terminal
hostname R1
do show ip interface brief
```

The hostname was changed from Router to R1.

The `show ip interface brief` command displayed the router interfaces and their initial operational status. All three Gigabit Ethernet interfaces were initially unassigned and administratively down.

![Initial Router Configuration](Screenshot%202026-12-12%20221527.png)

## 2. Router Interface IP Configuration

I assigned IPv4 addresses and subnet masks to each of the router's three Gigabit Ethernet interfaces.

```cisco
interface GigabitEthernet0/0
ip address 15.255.255.254 255.0.0.0

interface GigabitEthernet0/1
ip address 182.98.255.254 255.255.0.0

interface GigabitEthernet0/2
ip address 201.191.20.254 255.255.255.0
```

Each interface belongs to a different IPv4 network, allowing R1 to forward packets between its directly connected networks.

After assigning the addresses, I used the following command to verify the configuration:

```cisco
do show ip interface brief
```

The assigned IP addresses were displayed correctly, but the interfaces remained administratively down because they had not yet been enabled.

![Router Interface IP Configuration](Screenshot%202026-12-12%20221943.png)

## 3. Interface Descriptions and Activation

I configured descriptions on the router interfaces to identify their connected switches.

```cisco
interface GigabitEthernet0/0
description # to Switch 1 #

interface GigabitEthernet0/1
description # to Switch 2 #

interface GigabitEthernet0/2
description # to Switch 3 #
```

Interface descriptions improve documentation and make network administration and troubleshooting easier.

I then enabled each interface using the `no shutdown` command.

```cisco
interface GigabitEthernet0/0
no shutdown

interface GigabitEthernet0/1
no shutdown

interface GigabitEthernet0/2
no shutdown
```

After enabling the interfaces, I verified their status again.

```cisco
do show ip interface brief
```

### Interface Status Verification

| Interface | Initial Status | Final Status | Final Protocol |
|---|---|---|---|
| G0/0 | Administratively down | Up | Up |
| G0/1 | Administratively down | Up | Up |
| G0/2 | Administratively down | Up | Up |

All three Gigabit Ethernet interfaces successfully transitioned to an up/up state.

![Interface Activation and Verification](Screenshot%202026-12-12%20222330.png)

This demonstrated that assigning an IP address alone does not make a router interface operational. An administratively disabled interface must also be enabled.

## 4. Running Configuration Verification

I examined the router's running configuration using the following command:

```cisco
show running-config
```

The running configuration confirmed the router hostname, interface descriptions, IPv4 addresses, and subnet masks.

![Router Running Configuration](Screenshot%202026-12-12%20222728.png)

Verifying the running configuration is an important administrative practice because it allows network administrators to confirm that configuration changes have been applied correctly.

## 5. Saving the Router Configuration

After verifying the configuration, I saved it using:

```cisco
write memory
```

The router returned an `[OK]` message, confirming that the configuration was successfully saved.

![Saving Router Configuration](Screenshot%202026-12-12%20222743.png)

Saving the running configuration to the startup configuration ensures that the router retains its configuration after a restart.

## 6. End Device IPv4 Configuration

I manually assigned static IPv4 addresses and subnet masks to the FastEthernet interfaces of all three PCs.

### PC1 Configuration

- IPv4 Address: 15.0.0.1
- Subnet Mask: 255.0.0.0
- Default Gateway: 15.255.255.254

![PC1 IPv4 Configuration](Screenshot%202026-12-12%20222819.webp)

### PC2 Configuration

- IPv4 Address: 182.98.0.1
- Subnet Mask: 255.255.0.0
- Intended Default Gateway: 182.98.255.254

![PC2 IPv4 Configuration](Screenshot%202026-12-12%20222945.webp)

### PC3 Configuration

- IPv4 Address: 201.191.20.1
- Subnet Mask: 255.255.255.0
- Intended Default Gateway: 201.191.20.254

![PC3 IPv4 Configuration](Screenshot%202026-12-12%20222915.webp)

The default gateway allows an end device to communicate with destinations outside its local network.

## 7. Inter-Network Connectivity Testing

After configuring the router and end devices, I tested connectivity from PC1 to PC3 using the ping command.

```cmd
ping 201.191.20.1
```

Because PC1 and PC3 belong to different IPv4 networks, their communication requires packets to be forwarded through R1.

### Initial Ping Test

The first ping attempt produced the following results:

- Packets Sent: 4
- Packets Received: 3
- Packets Lost: 1
- Packet Loss: 25%
- Average Round-Trip Time: 5 ms
- Reply TTL: 127

![Initial Ping Test](Screenshot%202026-12-12%20223105.png)

The initial request timed out, while the remaining three requests were successful.

A possible explanation for the initial timeout is ARP resolution, which may have been required before the devices could successfully forward packets. The exact cause was not independently confirmed.

### Second Ping Test

I repeated the ping command to verify consistent connectivity.

- Packets Sent: 4
- Packets Received: 4
- Packets Lost: 0
- Packet Loss: 0%
- Average Round-Trip Time: 8 ms
- Reply TTL: 127

![Successful Ping Test](Screenshot%202026-12-12%20223444.png)

The second test confirmed successful communication between PC1 and PC3 with no packet loss.

### Connectivity Test Results

| Test | Packets Sent | Packets Received | Packet Loss | Average RTT |
|---|---|---|---|---|
| Initial Ping | 4 | 3 | 25% | 5 ms |
| Second Ping | 4 | 4 | 0% | 8 ms |

The documented ping results verify communication between the 15.0.0.0/8 and 201.191.20.0/24 networks.

---

## Independent Networking Experiments

Beyond the guided lab instructions, I performed additional command-line and simulation-based experiments to develop a better understanding of network communication, packet forwarding, and troubleshooting.

## 8. Traceroute and Layer 3 Path Analysis

I executed the traceroute command from PC1 to PC3 to examine the path taken by packets between the two networks.

```cmd
tracert 201.191.20.1
```

![Traceroute Results](Screenshot%202026-12-12%20223654.png)

### Traceroute Results

| Hop | IPv4 Address | Device | Round-Trip Time |
|---|---|---|---|
| 1 | 15.255.255.254 | R1 / Default Gateway | 4 ms |
| 2 | 201.191.20.1 | PC3 / Destination | 8 ms |

The first hop was PC1's default gateway, which is the GigabitEthernet0/0 interface on R1.

The second hop was the destination device, PC3.

Although the packets physically passed through SW1 and SW3, neither switch appeared in the traceroute results because they operate at Layer 2 and do not decrement the IPv4 Time to Live (TTL) field when switching frames.

### TTL Analysis

The ping replies returned a TTL value of 127.

Assuming an initial TTL of 128, this is consistent with the reply passing through one router before reaching PC1.

This experiment reinforced my understanding of how routers decrement TTL values and how traceroute identifies Layer 3 hops along a network path.

## 9. ICMP Packet Analysis Using Simulation Mode

I used Packet Tracer Simulation Mode to observe ICMP traffic as it traveled between PC1 and PC3.

The simulation event list allowed me to examine the sequence of devices involved in forwarding the packets.

![ICMP Simulation Events](Screenshot%202026-12-12%20223505.webp)

### ICMP Echo Request Path

```text
PC1 -> SW1 -> R1 -> SW3 -> PC3
```

### ICMP Echo Reply Path

```text
PC3 -> SW3 -> R1 -> SW1 -> PC1
```

![ICMP Packet Forwarding](Screenshot%202026-12-12%20223513.webp)

The simulation demonstrated the difference between Layer 2 switching and Layer 3 routing.

- PC1 sends traffic destined for a remote network to its default gateway.
- SW1 forwards the Ethernet frame toward R1.
- R1 examines the destination IPv4 address and forwards the packet through the appropriate outgoing interface.
- SW3 forwards the Ethernet frame to PC3.
- PC3 generates an ICMP Echo Reply that travels back through the network.

During normal routing, the source and destination IPv4 addresses remain unchanged, while Ethernet source and destination MAC addresses are rewritten as the packet moves between networks.

This experiment provided a visual representation of how switches and routers work together to deliver traffic across separate networks.

## 10. IP Configuration Analysis

I also executed the following command on PC1 to examine detailed network interface information.

```cmd
ipconfig /all
```

![Detailed IP Configuration](Screenshot%202026-12-12%20223747.png)

### PC1 Network Interface Information

| Property | Value |
|---|---|
| Interface | FastEthernet0 |
| IPv4 Address | 15.0.0.1 |
| Subnet Mask | 255.0.0.0 |
| Default Gateway | 15.255.255.254 |
| MAC Address | 0040.0B02.5A32 |
| IPv6 Link-Local Address | FE80::240:BFF:FE02:5A32 |
| DHCP Server | 0.0.0.0 |
| IPv4 DNS Server | 0.0.0.0 |

The command confirmed PC1's static IPv4 configuration and displayed additional information about its physical address, IPv6 link-local address, and network settings.

No DHCP or DNS server was configured for this lab.

This experiment reinforced how `ipconfig /all` can be used to verify network configurations and identify potential connectivity issues.

---

## Troubleshooting and Observations

### Incomplete Cisco IOS Command

During the initial router configuration, I entered the `hostname` command without specifying a hostname.

Cisco IOS returned an incomplete command message.

I corrected the command by providing the intended hostname:

```cisco
hostname R1
```

This reinforced the importance of correct command syntax when configuring network devices.

### Administratively Disabled Interfaces

After assigning IPv4 addresses, the router interfaces remained administratively down.

I enabled each interface using `no shutdown` and verified that all three interfaces transitioned to an up/up state.

### Initial ICMP Timeout

The first ping test experienced one timeout, resulting in 25% packet loss.

Repeating the test resulted in 0% packet loss, confirming successful connectivity.

This demonstrated the importance of repeating connectivity tests before concluding that a persistent network problem exists.

## Commands Used

### Cisco IOS Commands

| Command | Purpose |
|---|---|
| `enable` | Enter privileged EXEC mode |
| `configure terminal` | Enter global configuration mode |
| `hostname R1` | Configure the router hostname |
| `interface GigabitEthernet` | Enter interface configuration mode |
| `ip address` | Assign an IPv4 address and subnet mask |
| `description` | Configure an interface description |
| `no shutdown` | Enable a network interface |
| `do show ip interface brief` | Verify interface addresses and operational status from configuration mode |
| `show running-config` | Display the active router configuration |
| `write memory` | Save the running configuration |

### End Device Commands

| Command | Purpose |
|---|---|
| `ping` | Test network connectivity using ICMP |
| `tracert` | Identify Layer 3 hops toward a destination |
| `ipconfig /all` | Display detailed network interface configuration |

## Key Takeaways

- IPv4 addresses and subnet masks determine the network and host portions of an address.
- Routers enable communication between separate IP networks.
- End devices use a default gateway to reach destinations outside their local network.
- Router interfaces must be configured and enabled before they can forward traffic.
- Directly connected networks can communicate through a properly configured router without requiring additional static or dynamic routing protocols.
- Switches forward Ethernet frames using Layer 2 information, while routers forward packets using Layer 3 information.
- Traceroute identifies Layer 3 hops rather than every physical network device.
- Routers decrement the IPv4 TTL field when forwarding packets.
- Ping, traceroute, and IP configuration commands are valuable network troubleshooting tools.
- Saving network configurations is necessary to retain changes after a restart.

## Skills Demonstrated

- IPv4 Addressing
- Subnet Mask Identification
- Cisco IOS Configuration
- Router Interface Configuration
- Static IP Configuration
- Default Gateway Configuration
- Inter-Network Communication
- Layer 2 and Layer 3 Networking
- ICMP Traffic Analysis
- TTL and Traceroute Analysis
- Network Connectivity Verification
- Network Troubleshooting
- Configuration Management
- Technical Documentation
- Independent Networking Experimentation

## Lab Reference

Jeremy's IT Lab – CCNA 200-301

Day 08: IPv4 Addresses

The guided lab was completed using Cisco Packet Tracer. Additional command-line testing, simulation analysis, observations, and documentation were performed independently to reinforce the networking concepts covered in the lab.

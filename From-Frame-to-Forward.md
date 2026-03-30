# From Frame to Forward — Building a Functional Local Network
**GoMyCode · Computer Systems and Their Fundamentals**
**Adelugba Emmanuel Bringforthjoy**

---

## Network Overview

The company floor network consists of:

| Device | Count |
|--------|-------|
| Router (with internet access) | 1 |
| Switches | 2 |
| Employee PCs | 4 |
| Printer | 1 |
| Wi-Fi Access Point | 1 |
| Wireless devices (laptops/phones) | 2 |
| **Total devices** | **11** |

---

## Network Topology Diagram

```
                        ┌─────────────────────────────────────────────┐
                        │              INTERNET (WAN)                  │
                        └─────────────────┬───────────────────────────┘
                                          │ WAN Port
                                          │ IP: 203.0.113.1 (ISP-assigned)
                              ┌───────────┴──────────────┐
                              │         ROUTER            │
                              │   LAN IP: 192.168.10.1    │
                              │   Default Gateway         │
                              │   NAT enabled             │
                              └──────┬──────────┬─────────┘
                                     │          │
                               LAN Port 1    LAN Port 2
                                     │          │
                         ┌───────────┴─┐      ┌─┴────────────────┐
                         │  SWITCH 1   │      │    SWITCH 2       │
                         │ (Wired PCs) │      │ (Printer + AP)    │
                         └──┬──┬──┬───┘      └──┬────────┬───────┘
                            │  │  │             │        │
                          PC1 PC2 PC3         PRINTER   Wi-Fi AP
                            |                           /     \
                          PC4                      LAPTOP    PHONE
```

---

## Part 1: MAC & Frame Handling

### 1A — MAC Address Assignment

MAC addresses are globally unique 48-bit hardware identifiers burned into each network interface card (NIC). They are written as 6 pairs of hexadecimal digits separated by colons.

| Device | Role | MAC Address |
|--------|------|-------------|
| Router | LAN Interface | `AA:BB:CC:00:00:01` |
| Switch 1 | Management | `AA:BB:CC:00:01:00` |
| Switch 2 | Management | `AA:BB:CC:00:02:00` |
| PC1 | Employee Workstation | `AA:BB:CC:10:00:01` |
| PC2 | Employee Workstation | `AA:BB:CC:10:00:02` |
| PC3 | Employee Workstation | `AA:BB:CC:10:00:03` |
| PC4 | Employee Workstation | `AA:BB:CC:10:00:04` |
| Printer | Network Printer | `AA:BB:CC:20:00:01` |
| Wi-Fi Access Point | Wireless AP | `AA:BB:CC:30:00:01` |
| Laptop (Wireless) | Employee Laptop | `AA:BB:CC:40:00:01` |
| Phone (Wireless) | Employee Phone | `AA:BB:CC:40:00:02` |

> **Note:** The prefix `AA:BB:CC` represents the Organisationally Unique Identifier (OUI) — the manufacturer's identifier. The remaining 24 bits are device-specific. In real deployments, MAC addresses are assigned by the hardware manufacturer.

---

### 1B — Ethernet Frame Structure (PC1 → Printer)

When PC1 sends a print job to the Printer, the data is encapsulated in an **Ethernet II frame** at the Data Link Layer (Layer 2).

#### Frame Structure Diagram

```
 ┌──────────────┬─────────────┬──────────────┬──────────────┬──────────────────────────────────┬───────┐
 │  Preamble    │    Dest MAC │   Src MAC    │  EtherType   │           Payload (Data)          │  FCS  │
 │  8 bytes     │   6 bytes   │   6 bytes    │   2 bytes    │         46 – 1500 bytes           │4 bytes│
 └──────────────┴─────────────┴──────────────┴──────────────┴──────────────────────────────────┴───────┘
```

#### Field-by-Field Breakdown: PC1 → Printer

| Field | Size | Value (this scenario) | Purpose |
|-------|------|-----------------------|---------|
| **Preamble** | 8 bytes | `10101010...10101011` | Synchronises sender and receiver clocks; last byte (`10101011`) signals start of frame |
| **Destination MAC** | 6 bytes | `AA:BB:CC:20:00:01` (Printer) | Identifies the intended recipient on the local network segment |
| **Source MAC** | 6 bytes | `AA:BB:CC:10:00:01` (PC1) | Identifies the sender |
| **EtherType** | 2 bytes | `0x0800` (IPv4) | Indicates the Layer 3 protocol carried in the payload |
| **Payload** | 46–1500 bytes | IP packet containing the print job data | The actual data being transmitted |
| **FCS** | 4 bytes | CRC-32 checksum | Error detection — receiver recalculates CRC and discards frame if values differ |

#### Step-by-Step: What happens when PC1 sends to Printer

```
1. PC1 application generates a print job (data).

2. Layer 3 (Network): Data is wrapped in an IP packet.
      Src IP: 192.168.10.11  Dst IP: 192.168.10.50

3. Layer 2 (Data Link): IP packet is wrapped in an Ethernet frame.
      Src MAC: AA:BB:CC:10:00:01
      Dst MAC: AA:BB:CC:20:00:01
      (PC1 knows the printer's MAC via ARP — see below)

4. ARP (if MAC is unknown):
      PC1 broadcasts: "Who has IP 192.168.10.50?"
      Printer replies: "I do — my MAC is AA:BB:CC:20:00:01"
      PC1 caches this in its ARP table.

5. Frame is sent to Switch 1.

6. Switch 1 reads the Destination MAC (AA:BB:CC:20:00:01).
   Switch checks its MAC address table:
   - If found: forwards frame only to the port connected to the Printer.
   - If not found: floods frame to all ports except the one it arrived on.

7. Printer receives the frame, checks FCS for errors,
   strips the frame, and passes the IP packet to Layer 3.
```

---

### 1C — Collision Avoidance and Handling

#### Wired Ethernet — CSMA/CD (Carrier Sense Multiple Access / Collision Detection)

Modern switched Ethernet networks (using switches, not hubs) operate in **full-duplex** mode, which means each device has a dedicated collision domain. Collisions **cannot occur** in a switched network.

In legacy **hub-based** networks, CSMA/CD applied:

```
CSMA/CD Process:
┌─────────────────────────────────────────────────────────┐
│                                                         │
│  1. CARRIER SENSE: Device listens to the medium.        │
│     If busy → wait until idle.                          │
│                                                         │
│  2. MULTIPLE ACCESS: Any device can transmit when       │
│     the channel is idle.                                │
│                                                         │
│  3. COLLISION DETECTION: While transmitting, the        │
│     device monitors the signal.                         │
│     If it detects a collision (garbled signal):         │
│       a. Stop transmitting.                             │
│       b. Send a JAM signal to notify all devices.       │
│       c. Wait a RANDOM backoff time (Binary Exponential │
│          Backoff algorithm).                            │
│       d. Retry transmission.                            │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

> **In our network:** Switch 1 and Switch 2 create separate collision domains per port. Full-duplex links mean CSMA/CD is not needed. Collisions are impossible on the wired segment.

---

#### Wi-Fi (Wireless) — CSMA/CA (Carrier Sense Multiple Access / Collision Avoidance)

Wi-Fi cannot detect collisions while transmitting (signals would overpower the receiver's ability to hear other transmissions). Instead, it **avoids** collisions proactively:

```
CSMA/CA Process:
┌─────────────────────────────────────────────────────────┐
│                                                         │
│  1. CARRIER SENSE: Device checks if channel is idle.   │
│     If busy → wait.                                     │
│                                                         │
│  2. DIFS (Distributed Inter-Frame Space):               │
│     Wait a mandatory idle period (DIFS) after channel   │
│     becomes idle to ensure it stays clear.              │
│                                                         │
│  3. RANDOM BACKOFF: Each device picks a random wait     │
│     time (contention window) and counts down only       │
│     while channel is idle.                              │
│     First device to reach zero wins and transmits.      │
│                                                         │
│  4. ACK (Acknowledgement):                              │
│     Receiver sends an ACK after successful reception.   │
│     If no ACK → assume collision → retry with a larger  │
│     contention window (exponential backoff).            │
│                                                         │
│  5. RTS/CTS (optional):                                 │
│     Request to Send / Clear to Send exchange reserves   │
│     the channel, solving the Hidden Node Problem.       │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

| Feature | Ethernet (CSMA/CD) | Wi-Fi (CSMA/CA) |
|---------|-------------------|-----------------|
| Approach | Detect and recover | Prevent before they happen |
| Transmission mode | Full-duplex (modern) | Half-duplex |
| Acknowledgements | Not required | Required |
| Collision domain | Per switch port | Shared wireless medium |

---

## Part 2: IP Addressing & Subnetting

### 2A — Address Space Selection

**Private IP range chosen:** `192.168.10.0/24`  
Total addresses: 256 (254 usable hosts)

The network is **subnetted into two /25 subnets** to logically separate wired devices from wireless devices. This improves security (wireless traffic isolated), simplifies routing policies, and follows best practice for network design.

---

### 2B — Subnetting: /24 → Two /25 Subnets

```
Original: 192.168.10.0 /24
          Network bits: 24  |  Host bits: 8  |  Hosts: 254

Subnet Mask /25 = 255.255.255.128
Split at bit 25 (borrow 1 host bit for subnetting)

┌──────────────────────────────────────────────────────┐
│  Subnet A (Wired)    192.168.10.0   /25               │
│  Range:    192.168.10.1  – 192.168.10.126             │
│  Broadcast: 192.168.10.127                            │
│  Usable hosts: 126                                    │
│                                                       │
│  Devices: Router LAN, Switch 1, Switch 2,             │
│           PC1–PC4, Printer, AP management IP          │
├──────────────────────────────────────────────────────┤
│  Subnet B (Wireless) 192.168.10.128 /25               │
│  Range:    192.168.10.129 – 192.168.10.254            │
│  Broadcast: 192.168.10.255                            │
│  Usable hosts: 126                                    │
│                                                       │
│  Devices: Laptop, Phone (and future wireless clients) │
└──────────────────────────────────────────────────────┘
```

---

### 2C — IP Address Assignment Table

#### Subnet A — Wired (192.168.10.0/25)

| Device | MAC Address | IP Address | Role |
|--------|-------------|------------|------|
| Router (LAN) | `AA:BB:CC:00:00:01` | `192.168.10.1` | **Default Gateway** |
| Switch 1 | `AA:BB:CC:00:01:00` | `192.168.10.2` | Management only |
| Switch 2 | `AA:BB:CC:00:02:00` | `192.168.10.3` | Management only |
| PC1 | `AA:BB:CC:10:00:01` | `192.168.10.11` | Employee workstation |
| PC2 | `AA:BB:CC:10:00:02` | `192.168.10.12` | Employee workstation |
| PC3 | `AA:BB:CC:10:00:03` | `192.168.10.13` | Employee workstation |
| PC4 | `AA:BB:CC:10:00:04` | `192.168.10.14` | Employee workstation |
| Printer | `AA:BB:CC:20:00:01` | `192.168.10.50` | Shared network printer |
| Wi-Fi AP | `AA:BB:CC:30:00:01` | `192.168.10.51` | AP management interface |

#### Subnet B — Wireless (192.168.10.128/25)

| Device | MAC Address | IP Address | Role |
|--------|-------------|------------|------|
| Laptop | `AA:BB:CC:40:00:01` | `192.168.10.130` | Wireless employee laptop |
| Phone | `AA:BB:CC:40:00:02` | `192.168.10.131` | Wireless employee phone |

#### Router — WAN Interface

| Interface | IP Address | Source |
|-----------|------------|--------|
| WAN (to Internet) | `203.0.113.10` | Assigned by ISP |
| LAN Gateway | `192.168.10.1` | Statically configured |

---

### 2D — Default Gateway

The **default gateway** is the router's LAN IP address: **`192.168.10.1`**

All devices on both subnets configure this as their default gateway. When a device wants to send data to any IP address outside its own subnet (including the internet), it forwards the packet to the default gateway, which is the router.

```
Configuration on each device:
  IP Address:   192.168.10.xx
  Subnet Mask:  255.255.255.128 (/25)
  Default GW:   192.168.10.1
  DNS Server:   8.8.8.8 (Google DNS) or ISP-provided
```

---

### 2E — The Role of DHCP

**DHCP (Dynamic Host Configuration Protocol)** automates IP address assignment so devices don't need to be configured manually.

#### How DHCP works in this network (DORA process)

```
┌────────────────────────────────────────────────────────────┐
│                   DORA HANDSHAKE                            │
│                                                             │
│  1. DISCOVER  ──────────────────────────────────────►      │
│     Device boots up, sends broadcast:                      │
│     "Is there a DHCP server? I need an IP address."        │
│                                                             │
│  2. OFFER     ◄──────────────────────────────────────      │
│     Router's DHCP server responds:                         │
│     "You can have IP 192.168.10.12 for 24 hours."          │
│                                                             │
│  3. REQUEST   ──────────────────────────────────────►      │
│     Device confirms: "I accept 192.168.10.12."             │
│                                                             │
│  4. ACK       ◄──────────────────────────────────────      │
│     Router confirms: "It's yours. Lease expires in 24h."   │
│                                                             │
└────────────────────────────────────────────────────────────┘
```

#### DHCP also provides:
- **IP address** (from a defined pool)
- **Subnet mask** (255.255.255.128)
- **Default gateway** (192.168.10.1)
- **DNS server address** (e.g., 8.8.8.8)
- **Lease duration** (how long the IP is held)

#### DHCP Pools in this setup

| Pool | Range | For |
|------|-------|-----|
| Wired pool | 192.168.10.10 – 192.168.10.100 | PCs, Printer |
| Wireless pool | 192.168.10.130 – 192.168.10.200 | Laptop, Phone, future wireless clients |

> The router, switches, printer, and AP retain **static IPs** — they must always be reachable at the same address. DHCP is enabled only for dynamic client devices.

---

## Part 3: Routing & Packet Forwarding

### Scenario: Wireless Laptop visits `www.example.com`

The Laptop (IP: `192.168.10.130`) opens a browser and requests `http://www.example.com` (external server IP: `93.184.216.34`).

---

### 3A — Full Packet Path: Source to Destination

```
┌─────────────────────────────────────────────────────────────┐
│  STEP 1: DNS RESOLUTION                                      │
│                                                             │
│  Laptop asks: "What is the IP of www.example.com?"          │
│  DNS query sent to 8.8.8.8 (Google DNS).                    │
│  Response: www.example.com = 93.184.216.34                  │
│                                                             │
│  (DNS query also travels through steps 2–6 below,          │
│   we'll track the HTTP request for clarity)                 │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│  STEP 2: LAPTOP BUILDS THE IP PACKET                        │
│                                                             │
│  Source IP:       192.168.10.130 (Laptop, private)          │
│  Destination IP:  93.184.216.34  (example.com, public)      │
│  Protocol:        TCP (port 80 / HTTP)                      │
│  TTL:             128 (decremented at each router hop)      │
│                                                             │
│  Laptop checks: Is 93.184.216.34 on my subnet?              │
│  My subnet: 192.168.10.128/25 → range .129 to .254          │
│  93.184.216.34 is NOT on my subnet.                         │
│  → Forward to DEFAULT GATEWAY: 192.168.10.1                 │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│  STEP 3: FRAME TO THE ACCESS POINT (Layer 2)                │
│                                                             │
│  Laptop wraps the IP packet in a Wi-Fi frame:               │
│    Src MAC:  AA:BB:CC:40:00:01  (Laptop)                    │
│    Dst MAC:  AA:BB:CC:30:00:01  (Access Point)              │
│                                                             │
│  Frame travels over the wireless medium (802.11).           │
│  CSMA/CA ensures the channel is clear before transmitting.  │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│  STEP 4: ACCESS POINT BRIDGES TO WIRED NETWORK              │
│                                                             │
│  AP strips the 802.11 wireless frame.                       │
│  Re-encapsulates the IP packet in an Ethernet frame:        │
│    Src MAC:  AA:BB:CC:30:00:01  (AP, acting as bridge)      │
│    Dst MAC:  AA:BB:CC:00:00:01  (Router LAN interface)      │
│                                                             │
│  The IP packet inside is UNCHANGED.                         │
│  Frame travels over Ethernet to Switch 2, then the Router.  │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│  STEP 5: ROUTER RECEIVES THE PACKET (Layer 3)               │
│                                                             │
│  Router strips the Ethernet frame.                          │
│  Reads the IP header:                                       │
│    Src IP: 192.168.10.130                                   │
│    Dst IP: 93.184.216.34                                    │
│                                                             │
│  Router checks its ROUTING TABLE:                           │
│    ┌──────────────────┬──────────────┬────────────────┐     │
│    │ Destination      │ Next Hop     │ Interface      │     │
│    ├──────────────────┼──────────────┼────────────────┤     │
│    │ 192.168.10.0/25  │ direct       │ LAN port 1     │     │
│    │ 192.168.10.128/25│ direct       │ LAN port 2     │     │
│    │ 0.0.0.0/0        │ 203.0.113.1  │ WAN port       │     │
│    └──────────────────┴──────────────┴────────────────┘     │
│                                                             │
│  93.184.216.34 does not match any specific route.           │
│  Default route (0.0.0.0/0) matches everything else.         │
│  → Forward to ISP gateway: 203.0.113.1 via WAN port.        │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│  STEP 6: NAT — Network Address Translation                  │
│                                                             │
│  Before sending to the internet, the router applies NAT:    │
│                                                             │
│  ORIGINAL packet:                                           │
│    Src IP:   192.168.10.130   (private — not routable)      │
│    Src Port: 54321                                          │
│    Dst IP:   93.184.216.34                                  │
│    Dst Port: 80                                             │
│                                                             │
│  AFTER NAT (Source NAT / Masquerade):                       │
│    Src IP:   203.0.113.10    (router's public IP — routable)│
│    Src Port: 40001           (unique port assigned by NAT)  │
│    Dst IP:   93.184.216.34   (unchanged)                    │
│    Dst Port: 80              (unchanged)                    │
│                                                             │
│  NAT TABLE entry created:                                   │
│    192.168.10.130:54321 ↔ 203.0.113.10:40001               │
│                                                             │
│  The internet sees traffic from 203.0.113.10 only.         │
│  The Laptop's private IP is hidden.                         │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│  STEP 7: PACKET TRAVELS ACROSS THE INTERNET                 │
│                                                             │
│  Packet hops through multiple ISP routers.                  │
│  Each router reads the destination IP (93.184.216.34),      │
│  checks its routing table, forwards to the next hop.        │
│  TTL decrements at each hop; if TTL = 0, packet dropped.    │
│                                                             │
│  Eventually arrives at the web server running example.com.  │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│  STEP 8: RETURN JOURNEY — NAT REVERSE TRANSLATION           │
│                                                             │
│  Web server sends HTTP response:                            │
│    Src IP:   93.184.216.34                                  │
│    Dst IP:   203.0.113.10:40001  (router's public IP)       │
│                                                             │
│  Router receives the response, checks its NAT table:        │
│    203.0.113.10:40001 → 192.168.10.130:54321               │
│                                                             │
│  Router rewrites destination:                               │
│    Dst IP:   192.168.10.130  (Laptop's private IP)          │
│    Dst Port: 54321                                          │
│                                                             │
│  Forwards the packet back to the Laptop via Wi-Fi AP.       │
│  Laptop receives the web page. ✅                           │
└─────────────────────────────────────────────────────────────┘
```

---

### 3B — How the IP Header is Used by Routers

The IP header is the key to Layer 3 forwarding. Every router along the path reads and uses it:

```
IPv4 Header (20 bytes minimum):
 ┌────────┬────────┬────────────────────────────────────────┐
 │Version │  IHL   │  TOS / DSCP      │   Total Length      │
 │  (4)   │  (4)   │    (8 bits)      │     (16 bits)       │
 ├────────┴────────┴──────────────────┴─────────────────────┤
 │        Identification (16)   │ Flags (3) │ Fragment (13) │
 ├──────────────────────────────┴───────────┴───────────────┤
 │    TTL (8)    │  Protocol (8)   │  Header Checksum (16)  │
 ├───────────────┴─────────────────┴────────────────────────┤
 │                  Source IP Address (32 bits)              │
 ├──────────────────────────────────────────────────────────┤
 │                Destination IP Address (32 bits)           │
 └──────────────────────────────────────────────────────────┘
```

| Header Field | What the Router Does with It |
|---|---|
| **Destination IP** | Looks up in routing table to determine next hop |
| **Source IP** | Used for NAT mapping; logged for return traffic |
| **TTL (Time to Live)** | Decrements by 1 at every hop; if TTL reaches 0, router drops packet and sends ICMP "Time Exceeded" back to source — prevents infinite routing loops |
| **Protocol** | Tells the router what upper layer protocol is inside (TCP=6, UDP=17, ICMP=1) |
| **Header Checksum** | Router verifies integrity of the IP header; recalculates after modifying TTL |
| **Flags / Fragment** | Router may fragment an oversized packet if the MTU of the outbound link is smaller |

---

### 3C — How the Router Decides the Next Hop (Longest Prefix Match)

```
Algorithm: Longest Prefix Match (LPM)

Router's routing table:
┌──────────────────────┬───────────────┬────────────┐
│ Destination Network  │ Next Hop      │ Interface  │
├──────────────────────┼───────────────┼────────────┤
│ 192.168.10.0  /25    │ Direct        │ LAN eth0   │
│ 192.168.10.128/25    │ Direct        │ LAN eth1   │
│ 0.0.0.0       /0     │ 203.0.113.1   │ WAN eth2   │
└──────────────────────┴───────────────┴────────────┘

For destination 93.184.216.34:
  Try 192.168.10.0/25    → 93.184.216.34 does NOT match ✗
  Try 192.168.10.128/25  → 93.184.216.34 does NOT match ✗
  Try 0.0.0.0/0          → matches EVERYTHING ✓ (default route)

Winner: forward to 203.0.113.1 (ISP gateway) via WAN.

If multiple routes matched (they don't here), the MOST SPECIFIC one
(longest prefix / highest mask length) wins.
```

---

### 3D — The Role of NAT (Network Address Translation)

NAT is the mechanism that allows an entire private network (192.168.10.0/25) to share a **single public IP address** (203.0.113.10) when accessing the internet.

#### Why NAT is needed

IPv4 addresses are limited (~4.3 billion total). Private IP ranges (RFC 1918) are not routable on the public internet — no router on the internet knows how to reach `192.168.x.x`. NAT solves this by translating private addresses to the router's single public IP.

#### PAT (Port Address Translation) — the specific variant used here

```
Internal Device          Router (NAT)               Internet
─────────────────────────────────────────────────────────────

Laptop        ───────►  192.168.10.130:54321
                         NAT rewrites to:
                         203.0.113.10:40001  ──────►  example.com

Phone         ───────►  192.168.10.131:62000
                         NAT rewrites to:
                         203.0.113.10:40002  ──────►  example.com

PC1           ───────►  192.168.10.11:49123
                         NAT rewrites to:
                         203.0.113.10:40003  ──────►  google.com

All three look like ONE source to the internet (203.0.113.10)
but the port number distinguishes each session in the NAT table.
```

#### NAT Translation Table

| Inside Local | Inside Global | Outside IP | Outside Port |
|---|---|---|---|
| 192.168.10.130:54321 | 203.0.113.10:40001 | 93.184.216.34 | 80 |
| 192.168.10.131:62000 | 203.0.113.10:40002 | 93.184.216.34 | 80 |
| 192.168.10.11:49123 | 203.0.113.10:40003 | 142.250.80.46 | 443 |

**Benefits of NAT:**
- Conserves public IPv4 addresses (entire LAN uses one public IP)
- Provides implicit security — external hosts cannot initiate connections to internal devices without port forwarding
- Hides internal network structure from the internet

**Limitations:**
- Breaks end-to-end IP transparency (a core internet design principle)
- Adds processing overhead at the router
- Complicates some applications (VoIP, P2P) that embed IP addresses in payload data

---

## Summary

| Part | Topic | Key Deliverable |
|------|-------|----------------|
| 1A | MAC Addressing | 11 unique MAC addresses assigned |
| 1B | Frame Structure | Full Ethernet II frame breakdown for PC1→Printer |
| 1C | Collision Handling | CSMA/CD (wired, legacy) vs CSMA/CA (Wi-Fi) |
| 2A–2C | IP Addressing | 192.168.10.0/24 subnetted into /25 wired + /25 wireless |
| 2D | DHCP | DORA process; dynamic pools for clients, static for infrastructure |
| 3A | Packet Path | 8-step full journey from Laptop to example.com and back |
| 3B | IP Header | TTL, Dst IP, checksum roles at each router hop |
| 3C | Routing | Longest Prefix Match + default route (0.0.0.0/0) |
| 3D | NAT | PAT translates private:port → public:port; NAT table maps sessions |

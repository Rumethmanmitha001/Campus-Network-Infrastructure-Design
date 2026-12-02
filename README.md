# Campus Network Infrastructure Design

**Multi-Campus Network Simulation | Cisco Packet Tracer**

A personal networking project connecting a **Main Campus** and **Branch Campus**. It uses a **Core–Distribution–Access** design, departmental **VLANs**, **inter-VLAN routing**, and a **serial WAN with RIPv2**. The network also includes centralized servers, Wi-Fi, printers, and IP phones.

## Network Topology

![packet-tracer/image.png](packet-tracer/image.png)

> Add your actual topology screenshot at `packet-tracer/full-topology.png` so the image appears on GitHub.

## Technologies

Cisco Packet Tracer · VLANs · 802.1Q Trunking · Router-on-a-Stick · RIPv2 · Serial WAN · DHCP Relay · DNS · HTTP · FTP · Email (SMTP/POP3) · Wireless LAN

## Devices

| Device | Quantity |
|---|---:|
| Cisco 1941 routers | 2 |
| Cisco 3560 multilayer switches | 4 |
| Cisco 2960 switches | 6 |
| Wired PCs | 16 |
| Servers (DHCP, FTP, Email, Web/DNS) | 4 |
| Access points | 2 |
| Wireless laptops / smartphones | 4 / 2 |
| Printers / IP phones | 2 / 2 |

## VLAN & IP Addressing

| Campus | VLAN | Department | Subnet | Gateway |
|---|---:|---|---|---|
| Main | 10 | Admin | 192.168.10.0/24 | 192.168.10.1 |
| Main | 20 | Academic | 192.168.20.0/24 | 192.168.20.1 |
| Main | 30 | Laboratory | 192.168.30.0/24 | 192.168.30.1 |
| Branch | 40 | Student | 192.168.40.0/24 | 192.168.40.1 |
| Branch | 50 | Staff | 192.168.50.0/24 | 192.168.50.1 |
| Main | 60 | Servers | 192.168.60.0/24 | 192.168.60.1 |
| Main | 70 | Student Wi-Fi | 192.168.70.0/24 | 192.168.70.1 |
| Branch | 80 | Wi-Fi | 192.168.80.0/24 | 192.168.80.1 |

*Voice VLANs 90 (Main) and 95 (Branch) are optional extensions.*

## How the Network Works

1. **Access layer:** PCs and printers connect to Cisco 2960 switches in their departmental VLANs.
2. **Distribution/core:** Cisco 3560 switches carry VLAN traffic over 802.1Q trunks.
3. **Inter-VLAN routing:** Router subinterfaces provide each VLAN's default gateway.
4. **Inter-campus WAN:** `R-MAIN S0/1/0 (10.10.10.1/30)` connects to `R-BR S0/1/0 (10.10.10.2/30)`; **RIPv2** exchanges routes.
5. **Central services:** DHCP, DNS, Web, FTP, and Email servers run at the Main Campus.

### Example Cisco IOS Configuration

**Switch — VLAN and trunk**:

```cisco
vlan 10
 name MAIN_ADMIN
interface fa0/1-24
 switchport mode access
 switchport access vlan 10
interface fa0/3
 switchport mode trunk
```

**Main router — VLAN gateway and DHCP relay:**

```cisco
interface gigabitEthernet0/1.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
 ip helper-address 192.168.60.10
```

**RIPv2 — example on the Main Router:**

```cisco
router rip
 version 2
 no auto-summary
 network 10.0.0.0
 network 192.168.10.0
 network 192.168.20.0
 network 192.168.30.0
 network 192.168.60.0
 network 192.168.70.0
 passive-interface default
 no passive-interface serial0/1/0
```

> These snippets demonstrate the configuration approach; full device-specific settings belong in `configs/`.

## Network Services

| Service | Server IP | Purpose |
|---|---|---|
| DHCP | 192.168.60.10 | Automatic IP address allocation |
| FTP | 192.168.60.12 | File transfer |
| Email | 192.168.60.13 | SMTP and POP3 messaging |
| Web + DNS | 192.168.60.14 | Website and name resolution |

**Local test domain:** `www.campus.test` → `192.168.60.14`.

**Wireless:** `MAIN-STUDENT-WIFI` (VLAN 70) and `BRANCH-WIFI` (VLAN 80). IP phones are present; working VoIP calls require additional configuration.

## Testing & Verification

Run these checks in Packet Tracer:

```text
show vlan brief
show interfaces trunk
show ip interface brief
show ip route rip
show ip protocols
ping 10.10.10.2
ping 192.168.60.10
```

From PCs, test the **default gateway**, another VLAN, a PC at the other campus, and `www.campus.test`. Also test DHCP address/gateway assignment, browser access, FTP login, email delivery, and Wi-Fi association.

**Evidence so far:** The Branch Router learned Main Campus routes using RIP and successfully pinged the Main Campus DHCP server (5/5). Other end-to-end services should be marked complete only after successful testing.

See `docs/Testing-Results.md` and `screenshots/` for test records and evidence.

## Repository Structure

```text
Campus-Network-Infrastructure-Design/
├── README.md
├── packet-tracer/
│   ├── Campus-Network-Design.pkt
│   └── full-topology.png
├── configs/                 # Router and switch configurations
├── docs/                    # IP plan, services, tests, troubleshooting
└── screenshots/             # Packet Tracer test evidence
```

## How to Run

1. Install **Cisco Packet Tracer**.
2. Download or clone this repository.
3. Open `packet-tracer/Campus-Network-Design.pkt`.
4. Inspect the topology and configurations, then run the tests above.

## Future Improvements

ACLs and port security · Layer 3 SVI routing · Site-to-site VPN · Redundant links · VoIP calling · Network monitoring

---

**Project Type:** Personal Cisco Packet Tracer networking project

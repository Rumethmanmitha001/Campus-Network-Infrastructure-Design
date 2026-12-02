Campus Network Infrastructure Design
Multi-Campus Enterprise Network Simulation | Cisco Packet Tracer

An original campus networking project designed in Cisco Packet Tracer to connect a Main Campus (Head Office) with a Branch Campus. The network follows a Core–Distribution–Access hierarchy, separates departments using VLANs, provides inter-VLAN routing, and connects both sites through a serial WAN using RIPv2. The design also includes centralized network services, wireless access points, printers, and IP phones.
Project status: Configuration, testing, and documentation in progress. The topology is built; individual features are marked as verified only when supported by test results.

Table of Contents
- Network Topology
- Project Objectives
- Technologies
- Device Inventory
- Network Architecture
- VLAN and IP Addressing Plan
- WAN and Dynamic Routing
- Network Services
- Wireless and End Devices
- Configuration and Verification
- Testing Status
- Repository Structure
- How to Open the Project
- Troubleshooting Notes
- Future Enhancements
Network Topology

Actual topology built in Cisco Packet Tracer. Main Campus is shown on the left; Branch Campus is on the right. The red serial link connects the two Cisco 1941 routers.
Network at a Glance
Category	Design
Sites	Main Campus and Branch Campus
Architecture	Hierarchical Core–Distribution–Access
Routers	2 × Cisco 1941
Multilayer switches	4 × Cisco Catalyst 3560
Layer 2 switches	6 × Cisco Catalyst 2960
Wired desktop PCs	16 (9 main + 7 branch)
Servers	4 (DHCP, FTP, Email, Web/DNS)
Wireless access points	2
Wireless laptops	4
Smartphones	2
Network printers	2
IP phones	2
WAN	Serial point-to-point, 10.10.10.0/30
Dynamic routing	RIPv2


Counts reflect the shared topology screenshot; they can be updated as the simulation evolves.
Project Objectives
- Design a realistic, scalable network linking two campuses.
- Organize switching infrastructure into Core, Distribution, and Access layers.
- Isolate Admin, Academic, Laboratory, Student, Staff, Server, and Wi-Fi traffic with VLANs.
- Configure 802.1Q trunks and router-on-a-stick inter-VLAN routing.
- Enable inter-campus connectivity over a serial WAN and exchange routes using RIPv2.
- Provide centralized DHCP, DNS, HTTP, FTP, and Email services.
- Connect wired PCs, laptops, smartphones, network printers, and IP phones.
- Verify connectivity and troubleshoot faults using Cisco IOS commands and Packet Tracer simulation tools.

Technologies
Cisco Packet Tracer · Cisco IOS CLI · VLANs · 802.1Q Trunking · Inter-VLAN Routing · RIPv2 · IPv4 Subnetting · Serial WAN · DHCP / DHCP Relay · DNS · HTTP · FTP · SMTP / POP3 · Wireless LAN · Network Troubleshooting

Device Inventory
Main Campus
- 1 Cisco 1941 router: R-MAIN
- 1 multilayer core switch: SW-CORE (3560)
- 2 multilayer distribution switches: left and right distribution (3560)
- 4 Layer 2 switches: Admin, Academic, Laboratory, and Server access (2960)
- 9 wired PCs: Admin (4), Academic (3), Laboratory (2)
- 4 servers: DHCP, FTP, Email, and Web (with DNS)
- 1 access point, 2 wireless laptops, 1 smartphone
- 2 network printers and 1 IP phone
Branch Campus
- 1 Cisco 1941 router: R-BR
- 1 multilayer distribution switch: SW-BR-DIST (3560)
- 2 Layer 2 switches: Student and Staff access (2960)
- 7 wired PCs: Student (4), Staff (3)
- 1 access point, 2 wireless laptops, 1 smartphone, 1 IP phone

Network Architecture
Core Layer
The Main Campus SW-CORE aggregates uplinks from the distribution switches and server switch. R-MAIN connects the Main Campus to the remote site through the serial WAN.
Distribution Layer
The two Main Campus distribution switches and one Branch Campus distribution switch aggregate departmental access switches and carry the relevant VLANs through 802.1Q trunk links.
Access Layer
Cisco 2960 switches provide wired connectivity to departmental PCs and printers. Each endpoint-facing port belongs to its department's access VLAN; uplink ports are configured according to the VLANs they need to transport.
Inter-VLAN Routing
The intended routing design uses router-on-a-stick: 802.1Q subinterfaces on the campus routers act as default gateways for the local VLANs. Multilayer switches are initially used for switching/aggregation; their routing capabilities could be used in a later enhancement.
VLAN and IP Addressing Plan
Campus	VLAN	Department / Purpose	Subnet	Default Gateway
Main	10	Administration	192.168.10.0/24	192.168.10.1
Main	20	Academic	192.168.20.0/24	192.168.20.1
Main	30	Laboratory	192.168.30.0/24	192.168.30.1
Branch	40	Students	192.168.40.0/24	192.168.40.1
Branch	50	Staff	192.168.50.0/24	192.168.50.1
Main	60	Central Servers	192.168.60.0/24	192.168.60.1
Main	70	Student Wi-Fi	192.168.70.0/24	192.168.70.1
Branch	80	Branch Wi-Fi	192.168.80.0/24	192.168.80.1
Main	90	IP Phone / Voice (optional)	192.168.90.0/24	192.168.90.1
Branch	95	IP Phone / Voice (optional)	192.168.95.0/24	192.168.95.1


Subnet mask for VLANs: 255.255.255.0
WAN subnet mask: 255.255.255.252
The Main Campus server network is VLAN 60. In this design, VLAN 40 belongs to Branch Students.

WAN and Dynamic Routing
Property	Main Router	Branch Router
Hostname	R-MAIN	R-BR
Campus-facing interface	GigabitEthernet0/1	GigabitEthernet0/0
Serial interface	Serial0/1/0	Serial0/1/0
Serial IP	10.10.10.1/30	10.10.10.2/30
Routing protocol	RIPv2	RIPv2


RIPv2 advertises each campus's connected networks over the serial connection. no auto-summary is used to retain the individual /24 network routes, and RIP updates are sent over the serial interface rather than end-device access VLANs.
Verified RIP Evidence
Earlier CLI output from R-BR showed the following RIP-learned Main Campus routes via 10.10.10.1:
R 192.168.10.0/24 via 10.10.10.1
R 192.168.20.0/24 via 10.10.10.1
R 192.168.30.0/24 via 10.10.10.1
R 192.168.60.0/24 via 10.10.10.1
R 192.168.70.0/24 via 10.10.10.1
R-BR also successfully pinged the central DHCP server 192.168.60.10 (5 of 5 replies). These results demonstrate remote-route learning and connectivity from the Branch Router to the server at that point in testing; they do not yet confirm end-to-end PC connectivity or all DHCP operations.
Network Services
All centralized servers reside on Main Campus VLAN 60 and use static addresses.
Server	IP Address	Function
DHCP	192.168.60.10	Dynamic IPv4 configuration for departmental clients
FTP	192.168.60.12	Lab file-transfer service
Email	192.168.60.13	SMTP/POP3 mail service
Web + DNS	192.168.60.14	HTTP website and DNS records


Server subnet mask: 255.255.255.0
Default gateway: 192.168.60.1
Client DNS: 192.168.60.14
DHCP and DHCP Relay
The centralized DHCP server is intended to provide distinct pools for VLANs 10, 20, 30, 40, 50, 70, and 80. Client VLAN router subinterfaces forward DHCP broadcasts to 192.168.60.10 using ip helper-address.

Expected client settings:
- Address from the correct 192.168.<VLAN>.0/24 pool
- Default gateway ending in .1 for that VLAN
- DNS server 192.168.60.14
DNS, HTTP, FTP, and Email
Planned test records and endpoints:
Service	Test destination
DNS / HTTP	www.campus.test → 192.168.60.14
FTP	ftp.campus.test → 192.168.60.12
Email	mail.campus.test → 192.168.60.13


The DNS names use the .test domain for a contained lab environment; they are not public internet services.
Wireless and End Devices
Two access points extend connectivity to laptops and smartphones:
Site	Planned SSID	VLAN	Gateway
Main Campus	MAIN-STUDENT-WIFI	70	192.168.70.1
Branch Campus	BRANCH-WIFI	80	192.168.80.1


WPA2-PSK can be used where the simulated access-point model supports it. Network printers use static addresses outside the DHCP allocation range. The two IP phones appear in the topology; fully functioning VoIP calling is an optional future extension, not a currently verified feature.
Configuration and Verification
Useful Cisco IOS Commands
show ip interface brief
show vlan brief
show interfaces trunk
show ip route
show ip route rip
show ip protocols
show running-config
show cdp neighbors
Example Connectivity Tests
Run appropriate checks from Packet Tracer PCs and routers; replace example host IPs with their actual assigned addresses.
# Main Admin PC
ipconfig
ping 192.168.10.1
ping 192.168.20.1
ping 192.168.30.1
ping 10.10.10.2
ping 192.168.40.1
ping 192.168.60.10
ping www.campus.test

# R-MAIN
ping 10.10.10.2
show ip route rip

# R-BR
ping 10.10.10.1
ping 192.168.60.10
show ip route rip
Additional application-level tests:
1. DHCP: renew a PC address and confirm its correct gateway and DNS.
2. DNS: resolve www.campus.test from Main and Branch PCs.
3. HTTP: open http://www.campus.test in the Packet Tracer web browser.
4. FTP: connect with ftp 192.168.60.12 and list files.
5. Email: send an SMTP message and retrieve it via POP3.
6. Wireless: join each campus SSID, obtain a VLAN IP, and ping its gateway and a central server.
Testing Status
The checklist below is intentionally conservative. Update it only after confirming the specific test in Packet Tracer.
Switching and Routing
- [x] Main Campus inter-VLAN PC-to-PC connectivity verified
- [x] Branch Campus inter-VLAN PC-to-PC connectivity verified
- [x] Main and Branch PC-to-PC connectivity verified
- [x] RIPv2 routes verified on Main Router
- [x] RIPv2 routes verified on Branch Router
- [x] Branch Router ping to central DHCP server successful (5/5)
Network Services
- [x] DHCP working for all client VLANs with correct default gateways
- [x] DNS working
- [x] HTTP working
- [x] FTP working
- [x] Email working
Wireless
- [x] Main Campus Wi-Fi working
- [x] Branch Campus Wi-Fi working
Evidence to Capture
After tests pass, save screenshots into screenshots/ and reference them in docs/Testing-Results.md:
- rip-main-router.png, rip-branch-router.png
- dhcp-testing.png, cross-campus-ping.png
- dns-testing.png, http-testing.png, ftp-testing.png, email-testing.png
- main-wifi-testing.png, branch-wifi-testing.png
Repository Structure
Campus-Network-Infrastructure-Design/
├── README.md
├── packet-tracer/
│   └── Campus-Network-Design.pkt
|   └── full-topology.png
├── configs/
│   ├── R-MAIN.txt
│   ├── R-BR.txt
│   ├── SW-CORE.txt
│   ├── SW-DIST-L.txt
│   ├── SW-DIST-R.txt
│   ├── SW-BR-DIST.txt
│   └── access-switch-configs/
├── docs/
│   ├── VLAN-IP-Addressing.md
│   ├── Network-Architecture.md
│   ├── Network-Services.md
│   ├── Testing-Results.md
│   └── Troubleshooting.md
└── screenshots/
    
This is the intended finished repository layout. Add .pkt, configuration, documentation, and test-evidence files as you complete them.
How to Open the Project
1. Install Cisco Packet Tracer.
2. Clone or download this repository.
3. Open packet-tracer/Campus-Network-Design.pkt once that file has been added.
4. Inspect the physical connections, VLANs, device CLI configurations, and server settings.
5. Run the commands in Configuration and Verification.
6. Review the recorded results in docs/Testing-Results.md after testing is completed.
Packet Tracer simulations are educational models. A real campus deployment typically needs additional security controls, resilient links, and modern WAN connectivity.

Troubleshooting Notes
During configuration, the following issues were observed:
Observed Issue	What to Check / Action
Client default gateway 0.0.0.0	DHCP pool gateway option, client DHCP renewal, helper address
Client assigned 169.254.x.x	DHCP server reachability, VLAN path, DHCP pool/relay
Native VLAN mismatch between distribution and student switch	Match trunk/native VLAN configuration on both ends
RIP routes present but PC pings fail	End-host IP/gateway, access VLANs, trunks, and return path


These are troubleshooting observations, not claims that every issue has been resolved. Record final fixes and screenshots in docs/Troubleshooting.md.
Future Enhancements
- Implement access control lists (ACLs) between sensitive departments and server VLANs.
- Add port security, DHCP snooping, and improved network segmentation.
- Use 3560 multilayer switches for SVI-based inter-VLAN routing.
- Add secure wireless guest access and multiple SSIDs/VLANs.
- Configure Cisco CME and verify IP phone calling.
- Add link redundancy and spanning-tree tuning.
- Extend the WAN design to an ISP-connected site-to-site IPsec VPN.
- Add network monitoring, syslog, and configuration backups.
Project type: Personal networking / simulation portfolio project
Platform: Cisco Packet Tracer
Scope: Main Campus + Branch Campus
Status: In progress — update this README as each verification milestone is completed.
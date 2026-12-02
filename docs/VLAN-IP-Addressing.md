
# VLAN and IP Addressing Plan

## Main Campus

| VLAN | Department | Network | Gateway |
|------|------------|---------|---------|
| 10 | Admin | 192.168.10.0/24 | 192.168.10.1 |
| 20 | Academic | 192.168.20.0/24 | 192.168.20.1 |
| 30 | Laboratory | 192.168.30.0/24 | 192.168.30.1 |
| 60 | Servers | 192.168.60.0/24 | 192.168.60.1 |
| 70 | Student Wi-Fi | 192.168.70.0/24 | 192.168.70.1 |

## Branch Campus

| VLAN | Department | Network | Gateway |
|------|------------|---------|---------|
| 40 | Student | 192.168.40.0/24 | 192.168.40.1 |
| 50 | Staff | 192.168.50.0/24 | 192.168.50.1 |
| 80 | Branch Wi-Fi | 192.168.80.0/24 | 192.168.80.1 |

## WAN Connection

Network: 10.10.10.0/30

Main Router: 10.10.10.1
Branch Router: 10.10.10.2

Routing Protocol: RIPv2

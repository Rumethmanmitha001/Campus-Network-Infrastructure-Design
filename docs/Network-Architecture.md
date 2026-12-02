
# Network Architecture

## Project Overview

This project connects a Main Campus and
Branch Campus using Cisco Packet Tracer.

## Hierarchical Network Design

### Core Layer
- Main Core Multilayer Switch
- Main Campus Router

### Distribution Layer
- Main Left Distribution Switch
- Main Right Distribution Switch
- Branch Multilayer Switch

### Access Layer
- Departmental 2960 switches
- Desktop computers
- Network printers
- Wireless access points
- IP phones

## WAN Connectivity

The campuses connect through a serial WAN.

Network: 10.10.10.0/30
Routing Protocol: RIPv2

## Inter-VLAN Routing

Router-on-a-Stick with 802.1Q
subinterfaces provides inter-VLAN routing.

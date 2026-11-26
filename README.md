# Cisco VLAN Configuration, Trunking & Inter-VLAN Routing

## Project Overview

This project demonstrates the configuration of Virtual LANs (VLANs), Access Ports, Trunk Ports, and Inter-VLAN Routing using Cisco Packet Tracer.

The purpose of this lab is to divide a network into two separate departments, Production and Sales, using VLAN technology and enable communication between different VLANs through a router.

## Network Topology

The network consists of:

- 2 Cisco Catalyst 3560-24PS Switches
- 1 Router
- 6 End Devices (PCs)
- VLAN 10 – Production Department
- VLAN 20 – Sales Department

## Network Design

### VLAN Configuration

| VLAN ID | Department | Network |
|---|---|---|
| VLAN 10 | Production | 10.0.0.0/8 |
| VLAN 20 | Sales | 192.168.1.0/24 |

### IP Addressing Table

| Device | VLAN | IP Address | Subnet Mask |
|---|---|---|---|
| P1 | 10 | 10.1.1.1 | 255.0.0.0 |
| P2 | 10 | 10.1.1.2 | 255.0.0.0 |
| P3 | 10 | 10.1.1.3 | 255.0.0.0 |
| S1 | 20 | 192.168.1.1 | 255.255.255.0 |
| S2 | 20 | 192.168.1.2 | 255.255.255.0 |
| S3 | 20 | 192.168.1.3 | 255.255.255.0 |

## Technologies & Concepts Used

- Cisco Packet Tracer
- VLAN Configuration
- Access Port Configuration
- IEEE 802.1Q Trunking
- Inter-Switch Trunking
- Router-on-a-Stick
- Inter-VLAN Routing
- IP Addressing and Subnetting
- Network Connectivity Testing

## Configuration Tasks

### 1. VLAN Creation

Created two VLANs on both switches:

- VLAN 10 – Production
- VLAN 20 – Sales

### 2. Access Port Configuration

Assigned end-device switch ports to their respective VLANs.

- Production PCs were assigned to VLAN 10.
- Sales PCs were assigned to VLAN 20.

### 3. Trunk Port Configuration

Configured trunk links between SW-1 and SW-2 using IEEE 802.1Q encapsulation.

The trunk link allows VLAN 10 and VLAN 20 traffic to travel between both switches.

### 4. Router Configuration

Connected a router to SW-1 and configured router subinterfaces for both VLANs.

Router-on-a-Stick was used to enable communication between different VLANs.

### 5. Inter-VLAN Routing

Configured default gateways for both VLAN networks to allow communication between Production and Sales departments.

## Verification Commands

The following Cisco IOS commands were used to verify the network configuration:

**VLAN Verification**

show vlan brief


**Trunk Verification**

show interfaces trunk


**Interface Status**

show ip interface brief


**Configuration Verification**

show running-config


**Connectivity Testing**

ping 10.1.1.3
ping 192.168.1.1


## Expected Results

- VLAN 10 and VLAN 20 are configured on both switches.
- Access ports are assigned to the correct VLANs.
- Trunk links carry traffic for both VLANs.
- PCs within the same VLAN can communicate across switches.
- Router-on-a-Stick enables communication between different VLANs.
- End-to-end connectivity is verified using ping tests.

## Project Screenshots

The Screenshots folder contains:

1. Complete Network Topology
2. VLAN Configuration on SW-1
3. VLAN Configuration on SW-2
4. Trunk Port Verification
5. Router Interface Configuration
6. Same-VLAN Connectivity Testing
7. Inter-VLAN Connectivity Testing
8. Router Running Configuration

## Learning Outcomes

Through this practical lab, I gained hands-on experience in:

- Creating and managing VLANs.
- Configuring switch access ports.
- Configuring 802.1Q trunk links.
- Connecting multiple switches.
- Implementing Router-on-a-Stick.
- Understanding Inter-VLAN Routing.
- Troubleshooting network connectivity.
- Verifying network configurations using Cisco IOS commands.

## Tools Used

- Cisco Packet Tracer
- Cisco Catalyst 3560-24PS Switches
- Cisco Router
- PC End Devices

---

**Project Category:** Networking / CCNA Practical Lab

**Level:** Intermediate

**Author:** [Your Name]

**Software:** Cisco Packet Tracer

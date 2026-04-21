from pathlib import Path

readme = """# DesX Enterprise Network Security Design

A Cisco Packet Tracer enterprise network security project for **DesX Zolutions Ltd**, a medium-sized architectural firm requiring secure connectivity across multiple departments and shared services.

The project demonstrates the design and implementation of a segmented enterprise network using hierarchical topology principles, dynamic routing, centralised services, administrative hardening, Zone-Based Firewall policies, and Access Control Lists.

## Repository Description

Cisco Packet Tracer enterprise network security project implementing segmented departmental routing, OSPF, DHCP, AAA, SSH hardening, Zone-Based Firewall policies, and ACL-based access control.

## Project Objectives

- Design a scalable enterprise network for multiple departments.
- Segment departments using subnetting and controlled routing.
- Implement dynamic routing using OSPF.
- Configure centralised DHCP, DNS, Web, Email, and AAA services.
- Secure administrative access using SSH and AAA authentication.
- Enforce traffic control between Inside, DMZ, and Outside zones using a Zone-Based Firewall.
- Restrict interdepartmental communication using extended Access Control Lists.
- Validate the design using connectivity, routing, firewall, and ACL verification tests.

## Network Scenario

DesX Zolutions Ltd required a secure enterprise network to support approximately **160 users** across several business departments. The network needed to support internal communication, access to shared services, simulated internet connectivity, and controlled interdepartmental access.

The design separates the network into departmental subnets and trust zones to reduce unnecessary exposure between users, services, and external networks.

## Network Architecture

The network follows a hierarchical structure:

| Layer | Purpose |
|---|---|
| Edge Layer | Connects the internal enterprise network to the simulated ISP and hosts the Zone-Based Firewall. |
| Distribution Layer | Aggregates departmental routing and provides internal traffic control. |
| Access Layer | Connects departmental PCs, switches, wireless access points, and local subnet gateways. |

## Trust Zones

The network is divided into three main trust zones:

| Zone | Description |
|---|---|
| Outside | Simulated ISP and external public network. |
| DMZ | Public-facing services such as Web and Email servers. |
| Inside | Internal departments, routers, switches, DHCP, DNS, and AAA services. |

## Departments and Services

The network includes several departmental areas and shared services:

- Design Department
- Project Management Department
- Finance Department
- Human Resources Department
- IT Department
- Conference Room Network
- Inside Server Room
- DMZ Server Network
- Simulated ISP / External Network

## Key Technologies Used

- Cisco Packet Tracer
- Cisco 2911 routers
- Cisco 2950 switches
- OSPF dynamic routing
- Variable Length Subnet Masking
- DHCP relay / IP helper addresses
- DNS server configuration
- Web server configuration
- Email server configuration
- AAA / TACACS+ authentication
- SSH remote management
- Zone-Based Firewall
- Extended Access Control Lists
- WPA2-PSK wireless security

## Security Controls Implemented

### 1. Network Segmentation

The network uses subnetting to separate departments and services. This limits unnecessary communication between departments and supports clearer access control.

### 2. OSPF Routing

OSPF is used to dynamically advertise internal routes between routers. This avoids excessive static routing and improves scalability as departments or subnets are added.

### 3. Centralised DHCP

A central DHCP server provides IP addressing to departmental clients. IP helper addresses are configured on routers to forward DHCP requests from local subnets to the DHCP server.

### 4. AAA Authentication

A central AAA server is used to authenticate administrative access to network devices. Local fallback credentials are also configured to prevent administrative lockout if the AAA server becomes unavailable.

### 5. SSH Device Management

Routers and switches are hardened to use SSH for remote administration instead of insecure remote access methods. Management access is restricted to authorised users.

### 6. Zone-Based Firewall

A Zone-Based Firewall is configured on the edge router to control traffic between the Inside, DMZ, and Outside zones.

The firewall policies allow internal users to access authorised services while blocking unauthorised traffic from the Outside zone into the internal network.

### 7. Departmental ACLs

Extended ACLs are applied to enforce the interdepartmental access matrix. These rules allow authorised communication while blocking unauthorised lateral movement between departments.

## Verification Performed

The implementation was verified using Packet Tracer testing and command-line checks, including:

- Interface status verification.
- OSPF neighbour and routing table checks.
- DHCP lease confirmation.
- DNS and web service access tests.
- Email server configuration checks.
- SSH login verification.
- AAA authentication testing.
- Zone-Based Firewall traffic tests.
- ACL-based allowed and denied ping tests.
- Simulated internet access from internal hosts.

## Recommended Repository Structure

```text
desx-enterprise-network-security/
│
├── README.md
├── LICENSE
├── .gitignore
│
├── packet-tracer/
│   └── DesX_Enterprise_Network_Simulation.pkt
│
├── report/
│   └── DesX_Network_Security_Assessment_Report.docx
│
├── configs/
│   ├── edge-router-config.txt
│   ├── internal-distribution-router-config.txt
│   ├── internal-router-1-config.txt
│   ├── internal-router-2-config.txt
│   ├── internal-router-3-config.txt
│   └── switch-configs/
│
├── evidence/
│   ├── topology.png
│   ├── ospf-verification.png
│   ├── dhcp-verification.png
│   ├── aaa-ssh-verification.png
│   ├── zbf-verification.png
│   └── acl-verification.png
│
└── docs/
    ├── ip-addressing-scheme.md
    ├── access-control-policy.md
    └── implementation-summary.md

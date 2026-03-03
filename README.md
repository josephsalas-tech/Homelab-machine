# Homelab Infrastructure – Proxmox-Based Virtualization Environment

## Overview

This repository documents the physical and virtual infrastructure that powers all of my IT labs and projects. The homelab is built around a dedicated Proxmox virtualization host and is designed to simulate small enterprise and school district IT environments.

Rather than running isolated virtual machines on a laptop, I use a centralized hypervisor to replicate real-world infrastructure design, service segmentation, and system administration workflows.

This homelab serves as the foundation for:

- Active Directory Lab
- osTicket Help Desk Lab
- Pi-hole DNS Filtering
- VLAN-Segmented Enterprise Network
- VPN and remote access testing
- Future monitoring and logging projects

---

## Physical Infrastructure

![homelab machine](https://github.com/user-attachments/assets/30b1acc5-23f6-4d1e-bed2-81a42bb87cbf)


**Host System:**
- Dedicated desktop hardware
- Running Proxmox VE as a Type-1 hypervisor
- Connected to VLAN 40 (Homelab / Infrastructure network)

The system is intentionally separated from standard user devices to simulate production-style server infrastructure.


## Virtualization Platform – Proxmox VE

---<img width="1913" height="906" alt="proxmox dashboard" src="https://github.com/user-attachments/assets/7d9ded39-0159-44dc-aea3-9fce5e33a337" />

Proxmox VE is used as the centralized virtualization platform for all lab environments.

### Why Proxmox?

I chose Proxmox because it provides:

- Type-1 bare-metal virtualization
- Support for multiple concurrent VMs
- Network bridge configuration for VLAN testing
- Snapshot capability for safe experimentation
- Web-based administrative interface
- Realistic enterprise-style hypervisor experience

Using Proxmox allows me to:

- Simulate multi-server environments
- Isolate services by VLAN
- Restore from configuration mistakes using snapshots
- Test authentication, DNS, and network dependencies across systems

---

## Hosted Virtual Machines

Examples of deployed lab systems:

- Windows Server (Domain Controller – JS3homelab)
- Windows 10 Pro (Domain-joined client)
- osTicket Help Desk Server
- Pi-hole DNS Server
- Linux utility systems
- TrueNAS SCALE (Network storage)

Each VM supports a specific lab scenario and integrates into the broader VLAN-segmented network design.

---

## Network Integration

The Proxmox host resides on:

- VLAN 40 – Homelab / Server Network

This allows:

- Controlled inter-VLAN testing
- DNS and Active Directory validation across subnets
- Segmented infrastructure simulation
- Secure isolation from guest and IoT networks

The virtualization layer directly integrates with:

- TP-Link Omada ER605 router/firewall
- Managed switch VLAN configuration
- Access point SSID-to-VLAN mapping

---

## Design Philosophy

This homelab is not built for experimentation alone. It is intentionally structured to replicate:

- Enterprise identity management
- Help desk workflows
- Segmented network architecture
- Infrastructure documentation standards
- Change management and validation processes

Each project built within this environment follows:

1. Deployment
2. Configuration
3. Validation
4. Documentation
5. Scenario-based testing

---

## Why This Matters

Understanding virtualization infrastructure is foundational for:

- Help Desk Technicians
- IT Support Specialists
- Systems Administrators
- Network Technicians
- School District IT roles

This homelab demonstrates hands-on experience with:

- Hypervisor management
- VM lifecycle control
- Infrastructure planning
- Service dependency troubleshooting
- Controlled lab simulation

---

## Resume / LinkedIn Summary

Designed and maintained a Proxmox-based homelab infrastructure supporting multiple virtualized services including Active Directory, DNS filtering, ticketing systems, and VLAN-segmented network testing to simulate enterprise IT environments.

# Enterprise Network Configuration

## Project Overview

The goal of this project is to design, configure, and secure a multi-site enterprise network using Cisco Packet Tracer.

The network connects three company locations — Budapest, Debrecen, and Szolnok — through WAN connections, allowing communication between different departments and providing access to centralized network services and external resources.

The project focuses on implementing essential enterprise networking technologies, configuring network infrastructure, and ensuring secure and reliable communication across all sites.

![Topology and tasks](NetConf.jpg)

## Technologies and Skills Practiced

- **Basic Device Configuration and Security** – Hostnames, passwords, local user accounts, banners, and secure device access.
- **VLAN Configuration** – Network segmentation into separate departments and functional areas.
- **Trunk Links** – Carrying multiple VLANs between switches and routers.
- **Port Security** – Limiting unauthorized device connections using MAC address restrictions.
- **Inter-VLAN Routing** – Enabling communication between VLANs using Router-on-a-Stick.
- **EtherChannel (LACP)** – Combining physical links into a single logical connection for improved bandwidth and redundancy.
- **Spanning Tree Protocol (Rapid PVST+)** – Preventing Layer 2 loops and providing a redundant switching topology.
- **WAN Configuration** – Establishing serial connections between the three company locations.
- **OSPF Dynamic Routing** – Exchanging routing information automatically between routers.
- **DHCP and DHCP Relay** – Providing dynamic IP configuration to clients across multiple VLANs and locations.
- **Wireless LAN Configuration** – Implementing a secured guest Wi-Fi network using WPA2-PSK.
- **DNS and HTTP Services** – Providing internal name resolution and web hosting.
- **NAT/PAT** – Allowing internal devices to access external networks through a shared public IP address.
- **Access Control Lists (ACLs)** – Restricting administrative access and isolating the guest network.
- **Syslog and NTP** – Centralized event logging and network-wide time synchronization.

## Project Environment

- **Simulation Software:** Cisco Packet Tracer 9.0.1
- **Locations:** Budapest, Debrecen, Szolnok
- **Network Devices:** Cisco routers and switches
- **Centralized Services:** DHCP, DNS, HTTP, Syslog, and NTP

## Learning Objectives

By completing this project, you can gain practical experience in designing, configuring, securing, and troubleshooting a multi-site enterprise network. The assignment combines Layer 2 switching, Layer 3 routing, network services, wireless connectivity, and access control into one integrated network environment.
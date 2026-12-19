# networking-project
Cisco Packet Tracer networking project
# Project 1: Small Office Network

## Overview
Designed and configured a small office network using Cisco Packet Tracer.

The network separates Sales and IT departments using VLANs and enables communication between them through inter-VLAN routing.

## Technologies Used
- Cisco Packet Tracer
- Cisco IOS CLI
- VLAN
- 802.1Q Trunking
- Router-on-a-Stick
- DHCP
- SSH

## Network Architecture

- VLAN 10 – Sales
- VLAN 20 – IT
- VLAN 99 – Management

## IP Addressing

| VLAN       | Network         | Gateway      |
|------------|-----------------|--------------|
| Sales      | 192.168.10.0/24 | 192.168.10.1 |
| IT         | 192.168.20.0/24 | 192.168.20.1 |
| Management | 192.168.99.0/24 | 192.168.99.1 |

## Configurations Implemented

- Created and configured three VLANs.
- Configured access ports and trunking.
- Implemented inter-VLAN routing using router-on-a-stick.
- Configured DHCP pools for automatic IP allocation.
- Configured SSH for secure remote management.
- Disabled unused switch ports.

## Testing and Verification

- Verified VLAN configuration.
- Verified trunk connectivity.
- Tested DHCP address allocation.
- Tested communication within VLANs.
- Tested inter-VLAN connectivity using ping.
- Verified SSH access.

## What I Learned

- Understanding VLAN segmentation.
- Configuring Cisco switches and routers through CLI.
- Implementing inter-VLAN routing.
- Troubleshooting DHCP and network connectivity.
- Securing network devices using SSH.

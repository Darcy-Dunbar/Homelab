# Homelab
Proxmox - OPNsense on repurposed laptop

## Goal
Build a homelab by repurposing a spare laptop into Proxmox host running an OPNsense Firewall VM, to learn virtualisation, networking and firewall managment.

## Hardware
-Spare Laptop - Hp Laptop Model 14s - dq3026TU - 8GB RAM upgrade - screen broken.
-USB to Ethernet adapter ( for seperate WAN / LAN)
-Network switch - 5-Port Gigabit desktop Switch
- 14.6gb USB stick for installer

## Network Plan
NBN Modem -> Laptop (Proxmox) -> OPNsensee VM -> Switch -> Home devices
-Proxmox IP: 192.168.1.10 (planned)
-OPNsense LAN: 192.168.1.1 (planned)

## Progress Log

### 08/12/2026
- Downloaded Proxmox VE ISO
- Flashed ISO to USB using Rufus (x64)
- Disconnected broken screen and connected monitor via HDMI cable

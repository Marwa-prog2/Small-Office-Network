
# Small Office Network – Cisco Packet Tracer

## Project Overview

Designed and configured a small office Local Area Network (LAN) using Cisco Packet Tracer.

## Network Topology

- 1 Cisco 2911 Router
- 1 Cisco 2960 Switch
- 4 PCs:
  - PC-Admin1
  - PC-Admin2
  - PC-IT1
  - PC-IT2

![Small Office Network Topology](topology.png)

## Network Configuration

- **Network Address:** `192.168.10.0/24`
- **Default Gateway:** `192.168.10.1`
- **DHCP Pool:** `OFFICE-LAN`
- **DNS Server:** `8.8.8.8`
- **Excluded DHCP Range:** `192.168.10.1 - 192.168.10.9`

## Implementation

- Configured the router interface.
- Configured DHCP on the router.
- Assigned IP addresses automatically to all four PCs.
- Connected all devices through a Cisco 2960 switch.

## Testing and Verification

- Tested connectivity between PCs using `ping`.
- Tested connectivity between PCs and the default gateway.
- All recorded ping tests succeeded with **0% packet loss**.

## Project Files

- `Small-Office-Network.pkt` – Cisco Packet Tracer project file.
- `topology.png` – Network topology screenshot.

## Tools and Technologies

- Cisco Packet Tracer
- Cisco IOS CLI
- IPv4
- DHCP
- LAN Networking

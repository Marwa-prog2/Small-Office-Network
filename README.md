# Small Office Network – Cisco Packet Tracer

## Project Overview
Designed and configured a small office local area network (LAN) using Cisco Packet Tracer.

## Network Topology
- 1 Cisco 2911 Router
- 1 Cisco 2960 Switch
- 4 PCs:
  - PC-Admin1
  - PC-Admin2
  - PC-IT1
  - PC-IT2

## Network Configuration
- Network Address: `192.168.10.0/24`
- Default Gateway: `192.168.10.1`
- DHCP Pool: `OFFICE-LAN`
- DNS Server: `8.8.8.8`
- Excluded DHCP Range: `192.168.10.1 – 192.168.10.9`

## Implementation
- Configured router interface and LAN connectivity.
- Configured DHCP on the router.
- Assigned IP addresses automatically to all four PCs.
- Connected all devices through a Cisco 2960 switch.

## Testing and Verification
- Verified connectivity between PCs using `ping`.
- Verified connectivity between PCs and the router.
- All recorded ping tests succeeded with 0% packet loss.

## Project Files
- `Small-Office-Network.pkt` – Cisco Packet Tracer project file.
- `topology.png` – Network topology screenshot.

## Tools
- Cisco Packet Tracer
- Cisco IOS CLI
- IPv4
- DHCP
- LAN Networking
## Network Topology

![Small Office Network Topology](topology.png)

# pfSense Setup and Configuration

## Overview
pfSense is the **router/firewall** for the homelab.  
It provides network segmentation, routing between VLANs, and acts as the gateway for all clients.  
The VM is hosted in VirtualBox with multiple NICs mapped to **internal networks**.

---

## VM Configuration
- **Base OS**: pfSense CE
- **VirtualBox Adapters**:
  - Adapter 1 → **WAN** → NAT (internet access through host)
  - Adapter 2 → **LAN (Mgmt VLAN)** → `intnet-mgmt`
  - Adapter 3 → **CLIENT VLAN** → `intnet-client`

## Network Topology
| Interface | pfSense Name | VirtualBox Network | Subnet | IP Address |
|-----------|--------------|--------------------|--------|------------|
| Adapter 1 | WAN          | NAT                | 10.0.2.0/24 | DHCP (from VirtualBox) |
| Adapter 2 | LAN          | intnet-mgmt        | 10.10.10.0/24 | 10.10.10.1 |
| Adapter 3 | CLIENT       | intnet-client      | 10.10.20.0/24 | 10.10.20.1 |


## Initial Setup
1. Installed pfSense with default options.
2. Assigned interfaces at the pfSense console:
   - `em0` → WAN
   - `em1` → LAN
   - `em2` → CLIENT (OPT1)
3. Set static IPs for LAN and CLIENT:
   - LAN: `10.10.10.1/24`
   - CLIENT: `10.10.20.1/24`


## Firewall Rules
By default, new interfaces block all traffic. Configured the following:

- **LAN (Mgmt VLAN)**  
  - Allow All (default)
- **CLIENT VLAN**  
  - Allow All rule: Source = CLIENT net → Destination = any → Protocol = any  
  - Enables clients to reach pfSense, other VLANs, and the internet.


## DHCP Relay
Instead of pfSense handling DHCP directly, it forwards requests to **DC01**:
- Enabled under **Services → DHCP Relay**.
- Checked interface: **CLIENT**.
- Upstream server: `10.10.10.10` (DC01).
- Disabled DHCP server service on pfSense to avoid conflicts.


## NAT Configuration
- pfSense is set to **Automatic Outbound NAT**.  
- This ensures traffic from both 10.10.10.0/24 and 10.10.20.0/24 is NATed out to WAN.


## Verification
- Windows and Ubuntu clients on CLIENT VLAN successfully receive IPs from DC01 (`10.10.20.x` range).
- Clients can reach:
  - `10.10.20.1` (pfSense CLIENT interface).
  - `10.10.10.10` (DC01).
  - External IPs (e.g., `8.8.8.8`).
  - External domains (e.g., `google.com`), via DNS on DC01.


## Notes
- Added a custom DNS record in DC01 so `pfsense.lab.local` resolves to `10.10.20.1`.
- pfSense WebGUI is accessible at:
  - `https://10.10.10.1` (LAN/mgmt)
  - `https://10.10.20.1` (CLIENT)
- No WAN WebGUI access is enabled (security best practice).

# Homelab Changelog

This file documents the evolution of my homelab environment — each phase adds new infrastructure, services, or experiments.  
The goal is to reflect both the technical build-out and the learning journey.


## [2025-08-23] Foundation
- **pfSense Router/Firewall** deployed as the core of the lab
  - WAN → VirtualBox NAT for internet access
  - LAN (Mgmt VLAN) → 10.10.10.0/24
  - CLIENT VLAN → 10.10.20.0/24
- Verified inter-VLAN connectivity and internet routing.


## [2025-08-30] Core Services
- **Windows Server (DC01)** deployed on Mgmt VLAN:
  - Promoted to Domain Controller (`lab.local`)
  - Configured as primary **DNS Server**
  - Installed **DHCP role** with scope for 10.10.20.0/24
  - Integrated pfSense as a DHCP Relay
- Created **custom DNS records** (e.g. `pfsense.lab.local`).


## [2025-09-1] Clients
- Deployed first **Windows 10 client**:
  - Joined to `lab.local`
  - Verified domain logon with `LAB\Administrator`
- Deployed **Ubuntu client**:
  - Configured DHCP from DC01
  - Corrected gateway/DNS to ensure internet + domain resolution
- Tested connectivity across VLANs and internet.


## [2025-09-2] AD Domain Security Baseline
- Implemented **baseline security GPOs**:
  - Account lockout policy
  - PowerShell logging (script block + module logging)
  - Basic auditing (logon/logoff, Kerberos, policy change)
- Verified GPO enforcement on Windows client(s).

## [2025-09-10] Backdated Documentation — Core Buildout
- Created **repo structure** for homelab documentation:
  - `README.md` with objectives, skills, tools, and repo map
  - `CHANGELOG.md` for ongoing evolution
  - `basics/` folder for foundational services
  - `projects/` folder for focused builds
  - `assets/` folder for screenshots and diagrams
- Added detailed documentation:
  - `basics/pfsense.md` → pfSense setup, interfaces, firewall, DHCP relay
  - `basics/active-directory.md` → AD DS, DNS, DHCP roles, OU structure, baseline GPOs
  - `basics/dhcp-dns.md` → DHCP scope details, DNS zones, forwarders, reverse lookups


## Planned Next Steps
- Add **Admin VM** in Mgmt VLAN for privileged management.
- Add **Ansible control node** to automate client baseline configuration.
- Deploy **Security Onion** for log collection.
- Begin **attack simulations with Kali Linux** in Client VLAN.

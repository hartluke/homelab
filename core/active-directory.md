# Active Directory Setup (DC01)

## Overview
Active Directory (AD) provides centralized authentication and policy management for the homelab.  
DC01 is the primary **Domain Controller (DC)**, running:
- Active Directory Domain Services (AD DS)
- DNS Server
- DHCP Server

This setup allows all clients to authenticate against the domain, receive DHCP leases, and resolve internal and external names.

---

## VM Configuration
- **OS**: Windows Server 2019
- **Hostname**: DC01
- **VirtualBox Adapter**: `intnet-mgmt` (Mgmt VLAN)
- **Static IP**: `10.10.10.10`
- **Gateway**: `10.10.10.1` (pfSense LAN)
- **DNS**: `10.10.10.10` (self-referencing)

---

## Domain Setup
1. Installed **AD DS** and **DNS Server** roles via Server Manager.
2. Promoted DC01 to a domain controller:
   - New forest: `lab.local`
3. Rebooted into domain controller mode.
4. Verified login with `LAB\Administrator`.

---

## DNS Configuration
- Integrated with AD (zone: `lab.local`).
- Automatically created records:
  - `dc01.lab.local` → `10.10.10.10`
- Forwarders configured to external resolvers:
  - `8.8.8.8` (Google)
  - `1.1.1.1` (Cloudflare)
- Added custom record:
  - `pfsense.lab.local` → `10.10.20.1`

---

## DHCP Configuration
- Installed **DHCP Server** role on DC01.
- Authorized DHCP server in AD.
- Created **scope for CLIENT VLAN**:
  - Range: `10.10.20.50 – 10.10.20.199`
  - Subnet mask: `255.255.255.0`
  - Gateway (Option 003): `10.10.20.1` (pfSense CLIENT interface)
  - DNS (Option 006): `10.10.10.10` (DC01)
- Scope activated and tested.
- pfSense configured as **DHCP Relay** on CLIENT interface:
  - Relays to `10.10.10.10`.

---

## Verification
- Windows client successfully joined to `lab.local` domain.
- Ubuntu client received DHCP lease and correct gateway/DNS.
- DNS resolution works for:
  - Internal names (`dc01.lab.local`, `pfsense.lab.local`)
  - External names (`google.com` via forwarders)

---

## Group Policy (Baseline)
Created a **Security Baseline GPO** linked at domain root:
- **Account Lockout**: 5 attempts → 30 min lockout.
- **Auditing**: logon/logoff, Kerberos, policy changes.
- **PowerShell Logging**: script block + module logging.
- **USB Block**: deny removable storage.
- **Disable cmd.exe for domain users** (kept local Administrator exempt).

---

## Organizational Units (OU)
- `OU=Users` → domain users (jdoe, asmith, etc.)
- `OU=Admins` → privileged accounts (admin01)
- `OU=Workstations` → Windows clients
- `OU=Servers` → DC01 and future servers (Security Onion, file server, etc.)

---

## Notes
- Clients must use **DC01 (10.10.10.10)** as DNS to join the domain.
- DHCP leases properly hand out gateway = pfSense and DNS = DC01.
- GPOs apply only to **domain accounts**, not local accounts.

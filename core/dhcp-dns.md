# DHCP and DNS Configuration

## Overview
DHCP and DNS are core services in the homelab, running on **DC01**.  
- **DHCP**: assigns IP addresses and options to clients in the CLIENT VLAN.  
- **DNS**: provides name resolution for both internal (`*.lab.local`) and external domains.  

This allows seamless domain joining, Group Policy application, and internet access for all clients.

---

## DHCP Configuration

### Server
- **Host**: DC01 (Windows Server 2019)
- **Role**: DHCP Server (IPv4 only)
- **Authorization**: Authorized in Active Directory

### Scope: CLIENT VLAN
| Setting       | Value                       |
|---------------|-----------------------------|
| Name          | ClientScope                 |
| Subnet        | 10.10.20.0/24               |
| Range         | 10.10.20.50 – 10.10.20.199 |
| Exclusions    | 10.10.20.1 – 10.10.20.49 (reserved) |
| Gateway (003) | 10.10.20.1 (pfSense CLIENT) |
| DNS (006)     | 10.10.10.10 (DC01)          |
| Lease Time    | 8 days (default)            |

### Integration with pfSense
- pfSense **DHCP server disabled**.  
- pfSense **DHCP Relay** enabled on CLIENT interface:  
  - Forwarding to `10.10.10.10` (DC01).

### Verification
- Windows and Ubuntu clients receive leases automatically.  
- Clients receive correct gateway + DNS.  
- Domain join tested successfully.

---

## DNS Configuration

### Zone Setup
- **Primary Forward Lookup Zone**: `lab.local` (AD-integrated)
- **Records Created**:
  - `dc01.lab.local` → 10.10.10.10
  - `pfsense.lab.local` → 10.10.20.1
  - Workstations auto-register upon domain join (e.g. `win10-user01.lab.local`)

### Forwarders
- Configured in DNS Manager → Properties → Forwarders tab:
  - `8.8.8.8` (Google)
  - `1.1.1.1` (Cloudflare)
- Ensures external resolution works (e.g. `google.com`).

### Reverse Lookup Zones
- Zone: `10.10.10.x Subnet` → PTR for DC01  
- Zone: `10.10.20.x Subnet` → PTR for CLIENT machines  
- Provides reverse lookup capability (IP → hostname).

---

## Testing

### DHCP
On Windows client:
```
powershell
ipconfig /release
ipconfig /renew
ipconfig /all
```

On Ubuntu client:
```
dhclient -v
ip addr show
```

### DHCP
On Windows client:
```
nslookup dc01.lab.local
nslookup google.com
```

On Ubuntu client:
```
dig dc01.lab.local
dig google.com
```

## Notes
  - Clients must use 10.10.10.10 for DNS (not pfSense).
  - Custom records can be created for lab convenience (e.g., siem.lab.local → Security Onion VM).
  - Reverse zones improve troubleshooting/logging in SIEM tools.
  - Next steps: add dynamic updates so clients register automatically, and configure DHCP scope options for WINS/NTP if needed.
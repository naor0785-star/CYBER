# Lesson Plan: DHCP Configuration & LAN Segmentation on Windows Server

## Overview
This lesson covers configuring DHCP on Windows Server in a VMware environment, solving DHCP conflicts between VMware NAT and Windows Server through LAN Segmentation, and practical troubleshooting.

---

## Stage 1: Environment Setup & Prerequisites

### Theoretical Knowledge
- **Virtualization Networking Modes**: VMware provides NAT (Network Address Translation), Bridged, and LAN Segment network adapters
- **DHCP Basics**: Dynamic Host Configuration Protocol automatically assigns IP addresses, subnet masks, gateways, and DNS servers to clients
- **IP Address Conflicts**: When multiple DHCP servers exist on the same broadcast domain, clients may receive conflicting leases (race condition)

### Tasks
- [ ] Verify VMware Workstation is installed and functional
- [ ] Prepare three VMs: Windows Server (DC), Windows 10 Client, Kali Linux
- [ ] Ensure each VM has minimum 4GB RAM (8GB+ recommended for host)
- [ ] Verify network connectivity between VMs before DHCP configuration

---

## Stage 2: Install DHCP Role on Windows Server

### Theoretical Knowledge
- **Server Roles vs Features**: Roles provide network services (DHCP, DNS, AD DS); Features add supporting functionality
- **DHCP Server Authorization**: In Active Directory environments, DHCP servers must be authorized to prevent rogue DHCP servers
- **DHCP Scope**: A range of IP addresses available for lease to clients, including associated options (gateway, DNS, lease duration)

### Tasks
- [ ] Open Server Manager → Manage → Add Roles and Features
- [ ] Select "DHCP Server" role → Install
- [ ] Complete post-install configuration: "Complete DHCP Configuration" wizard
- [ ] Authorize DHCP Server in Active Directory (if domain-joined)
- [ ] Verify DHCP console appears in Tools → DHCP

---

## Stage 3: Configure DHCP Scope

### Theoretical Knowledge
- **Scope Parameters**:
  - **IP Range**: Start/End addresses within the subnet
  - **Subnet Mask/CIDR**: Defines network portion (e.g., 255.255.255.0 = /24)
  - **Default Gateway**: Router IP for inter-subnet traffic
  - **DNS Servers**: Primary (AD-integrated DNS) + Secondary (public DNS like 8.8.8.8)
- **Exclusions**: Reserved IP ranges for static assignments (servers, printers, network devices)
- **Lease Duration**: Default 8 days; controls how long clients retain IPs before renewal

### Tasks
- [ ] Open DHCP Console → IPv4 → Right-click → New Scope
- [ ] Name scope (e.g., "DHCP for Everyone")
- [ ] Define IP range matching server subnet (e.g., 10.10.10.100 - 10.10.10.200)
- [ ] Set Subnet Mask (255.255.255.0 / /24)
- [ ] Add Exclusions for static IPs (server, gateway, future servers)
- [ ] Set Lease Duration (default 8 days)
- [ ] Configure Scope Options:
  - [ ] Router (Default Gateway) = Server IP (e.g., 10.10.10.1)
  - [ ] DNS Servers = Server IP (primary) + 8.8.8.8 (secondary)
- [ ] Activate Scope

---

## Stage 4: DNS Integration with DHCP

### Theoretical Knowledge
- **AD-Integrated DNS**: Stores internal host records (A/PTR) for domain-joined computers
- **DNS Forwarding/Recursion**: Internal DNS resolves local names; forwards external queries to root hints or forwarders
- **DHCP Option 006 (DNS Servers)**: Clients receive DNS server IPs via DHCP; primary should be AD DNS for domain resolution, secondary for internet resolution

### Key Concept
> **Why Two DNS Servers?**
> - Primary (Server IP): Resolves internal names (domain controllers, file servers, workstations)
> - Secondary (8.8.8.8): Resolves external names (google.com, walla.co.il) when internal DNS lacks forwarders/root hints
> - Without secondary DNS → clients can resolve internal names but fail internet browsing

### Tasks
- [ ] Verify DNS console shows server's own A record
- [ ] Confirm DHCP Scope Option 006 includes both DNS IPs
- [ ] Test: Client nslookup internal name → resolves via primary DNS
- [ ] Test: Client nslookup external name → resolves via secondary DNS

---

## Stage 5: Problem Analysis - DHCP Conflict (Race Condition)

### Theoretical Knowledge
- **DHCP DORA Process**: Discover (broadcast) → Offer (unicast/broadcast) → Request (broadcast) → Acknowledge (unicast)
- **Broadcast Domain**: All devices on same Layer 2 segment receive broadcasts
- **Race Condition**: Multiple DHCP servers respond to Discover; client accepts first Offer → unpredictable IP assignment
- **APIPA (169.254.x.x)**: Link-local address when DHCP fails; indicates no DHCP server reached

### The Conflict
```
VMware NAT DHCP ←→ Windows Server DHCP
       ↑                    ↑
   Broadcast           Broadcast
       ↓                    ↓
   Client receives TWO offers → Race condition → Unstable IP assignment
```

### Tasks
- [ ] Identify symptoms: Clients getting 169.254.x.x or wrong subnet IPs
- [ ] Verify VMware Virtual Network Editor → NAT adapter → "Use local DHCP service" is enabled
- [ ] Document current network topology (which VM on which adapter)

---

## Stage 6: Solution - LAN Segmentation

### Theoretical Knowledge
- **LAN Segment**: Isolated Layer 2 network within VMware; no DHCP service, no external connectivity
- **Network Segmentation**: Separating traffic by function (management, user, server, DMZ)
- **Multi-homed Servers**: Multiple NICs connecting to different network segments

### Architecture Design
| VM | NIC 1 (External) | NIC 2 (Internal LAN Segment) |
|----|------------------|------------------------------|
| Windows Server | NAT (Internet access) | LAN Segment (DHCP Server) |
| Windows 10 Client | — | LAN Segment (DHCP Client) |
| Kali Linux | NAT (Internet/updates) | LAN Segment (Attack platform) |

### Why This Works
- VMware **does not provide DHCP** on LAN Segments
- Only Windows Server hands out IPs → eliminates race condition
- Kali retains NAT for internet access (updates, tools) while attacking LAN Segment
- Server can be offline for isolated lab work; Kali still has internet via NAT

### Tasks
- [ ] Create LAN Segment in VMware: Edit → Virtual Network Editor → Add Network → Select "LAN Segment"
- [ ] Name segment (e.g., "LabLAN")
- [ ] Configure Windows Server:
  - [ ] Add 2nd NIC → Connect to "LabLAN"
  - [ ] Set static IP on LabLAN NIC (e.g., 10.10.10.1/24)
- [ ] Configure Windows 10:
  - [ ] Remove NAT NIC (or disable)
  - [ ] Add NIC → Connect to "LabLAN"
  - [ ] Set to DHCP
- [ ] Configure Kali Linux:
  - [ ] Keep NAT NIC (eth0) for internet
  - [ ] Add 2nd NIC (eth1) → Connect to "LabLAN"
  - [ ] Set static IP on eth1 (e.g., `sudo ifconfig eth1 10.10.10.50/24`)

---

## Stage 7: Verification & Troubleshooting

### Theoretical Knowledge
- **DHCP Lease Verification**: `ipconfig /all` shows lease obtained/expires, DHCP server IP
- **Connectivity Tests**: Ping (ICMP), DNS resolution (nslookup), Gateway reachability
- **Interface Reset**: `ifconfig ethX down/up` or `ipconfig /release /renew` forces fresh DHCP negotiation
- **Common Issues**:
  - **Network Cable Unplugged**: Virtual NIC disabled → Enable in VM settings / Network Connections
  - **Wrong Subnet**: Static IP doesn't match DHCP scope subnet
  - **Firewall Blocking**: Windows Firewall blocking ICMP/DHCP (UDP 67/68)

### Tasks
- [ ] On Windows 10: `ipconfig /release && ipconfig /renew` → Verify DHCP lease from Server
- [ ] On Windows 10: `ping <Server-IP>` → Verify LAN Segment connectivity
- [ ] On Kali: `ping <Server-IP>` and `ping <Windows10-IP>` → Verify cross-VM connectivity
- [ ] On Kali: `nslookup google.com` → Verify internet via NAT NIC
- [ ] On Windows 10: `nslookup <domain-controller>` → Verify internal DNS resolution
- [ ] Troubleshoot any 169.254.x.x addresses (interface reset, verify LAN Segment assignment)

---

## Stage 8: Real-World Context & Security Implications

### Theoretical Knowledge
- **Enterprise Network Segmentation**:
  - **DMZ**: Public-facing servers (web, mail) isolated from internal network
  - **Server VLAN**: Domain controllers, file servers, databases
  - **User VLAN**: Workstations, printers
  - **Management VLAN**: Switches, routers, iDRAC/iLO
- **Attacker Perspective**:
  - **DHCP Spoofing**: Rogue DHCP server → MITM via gateway/DNS redirection
  - **DHCP Starvation**: Exhaust scope → Denial of Service
  - **Dynamic IPs**: Harder to track vs static IPs (forensic challenge)
- **Documentation Importance**: IPAM (IP Address Management), network diagrams, change logs

### Tasks
- [ ] Discuss: How would you detect a rogue DHCP server?
- [ ] Discuss: Why segment Kali (attacker) on separate NIC?
- [ ] Document: Network topology diagram with IPs, VLANs, DHCP scopes

---

## Stage 9: Next Lesson Preview - Brute Force Attack

### Theoretical Knowledge
- **Password Hashes**: Stored in SAM (local) or NTDS.dit (AD); extracted via tools (secretsdump, mimikatz)
- **Offline Brute Force**: Hashcat/John the Ripper attack hashes offline (no account lockout)
- **Hash Types**: NTLM (Windows), LM (legacy), Kerberos (AS-REQ/AS-REP)
- **Wordlists**: rockyou.txt, custom dictionaries, rule-based mutations

### Upcoming Tasks
- [ ] Extract hashes from Windows 10 / Server
- [ ] Configure Hashcat with appropriate hash mode (1000 = NTLM)
- [ ] Run dictionary attack → analyze cracked passwords
- [ ] Discuss mitigation: Password policies, LAPS, MFA, monitoring

---

## Summary Checklist

| Stage | Completed |
|-------|-----------|
| 1. Environment Setup | ☐ |
| 2. DHCP Role Installation | ☐ |
| 3. DHCP Scope Configuration | ☐ |
| 4. DNS Integration | ☐ |
| 5. Conflict Analysis | ☐ |
| 6. LAN Segmentation Implementation | ☐ |
| 7. Verification & Troubleshooting | ☐ |
| 8. Real-World Context | ☐ |
| 9. Next Lesson Prep | ☐ |

---

## Key Commands Reference

```powershell
# Windows Server / Client
ipconfig /all
ipconfig /release
ipconfig /renew
nslookup <name>
ping <ip>

# VMware Virtual Network Editor
# Edit → Virtual Network Editor → Change Settings → Add Network → LAN Segment

# Kali Linux
sudo ifconfig eth1 10.10.10.50 netmask 255.255.255.0
sudo ifconfig eth1 down && sudo ifconfig eth1 up
ip a
```

---

## Common Pitfalls & Fixes

| Issue | Cause | Fix |
|-------|-------|-----|
| 169.254.x.x IP | No DHCP reachable | Verify LAN Segment NIC enabled; Server DHCP active |
| "Network Cable Unplugged" | Virtual NIC disabled | VM Settings → Network Adapter → Connected ✓ |
| Slow VM performance | Insufficient host RAM | Allocate 8GB+ per VM; close unused VMs |
| DHCP not in Tools | Install incomplete | Wait for "Installation succeeded"; restart Server Manager |
| Can't ping across VMs | Wrong subnet / Firewall | Verify same subnet; disable firewall temporarily for test |
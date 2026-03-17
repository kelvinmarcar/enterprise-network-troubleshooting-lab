# Enterprise Network Troubleshooting Lab

Hands-on enterprise network troubleshooting lab demonstrating structured incident investigation across a simulated corporate infrastructure.

This project focuses on systematic diagnosis of DNS failures, hostname resolution issues, firewall verification, routing validation, and infrastructure-level troubleshooting using a professional OSI-layer approach.

---

## Project Overview

This lab simulates a small enterprise network environment where client systems experience DNS and hostname resolution failures while basic network connectivity remains functional.

The objective was to identify the root cause through structured troubleshooting, validate infrastructure services, implement corrective actions, and verify full recovery.

---

## Lab Environment

### Infrastructure

- pfSense Firewall – 192.168.10.1
- Windows Server 2025 (DNS / Active Directory) – 192.168.10.20
- Windows 11 Client – 192.168.10.10
- Ubuntu Server – 192.168.10.30
- Ubuntu Desktop – 192.168.10.40

**Domain:** `lab.local`

**Virtualization platform:** UTM

All systems use **static IP addressing**.

---

## Technologies Used

- pfSense Firewall
- Windows Server 2025
- Active Directory
- DNS
- Windows 11
- Ubuntu Server
- Ubuntu Desktop
- TCP/IP networking
- Linux networking tools

---

## Initial Symptoms

The Windows client showed DNS-related issues while general network communication remained available.

Observed behavior included:

- DNS queries timing out
- Internal hostname resolution failing
- Web access by hostname failing
- Direct IP communication still working

This indicated the problem was related to **name resolution**, not complete network failure.

---

## Troubleshooting Process

The investigation followed a structured diagnostic workflow:

1. Verified the full lab topology
2. Confirmed client IP configuration
3. Verified server network configuration
4. Reproduced the DNS failure
5. Confirmed gateway connectivity
6. Reviewed routing table output
7. Verified DNS server reachability
8. Reviewed pfSense firewall status
9. Checked Linux network diagnostics
10. Verified DNS forwarder configuration
11. Identified DNS misconfiguration on the client
12. Applied the corrective DNS settings
13. Verified full network and name resolution functionality

---

## Root Cause Analysis

The root cause was an incorrect DNS configuration on the Windows client.

The client was configured to use an invalid DNS server:

- Preferred DNS Server: `192.168.10.99`

Because of this:

- external DNS queries failed
- internal hostname resolution failed
- web access by hostname failed

At the same time, IP-based connectivity still worked, confirming the issue was isolated to DNS rather than routing or firewall behavior.

An additional DNS-related issue was identified during validation:

- the Ubuntu server hostname did not initially resolve because no DNS host record existed for it in the internal DNS zone

This was corrected by creating a DNS host record for:

- `ubuntusrv` → `192.168.10.30`

---

## Resolution

The issue was resolved by correcting the DNS settings on the Windows client.

### Correct DNS configuration

- Preferred DNS Server: `192.168.10.20`
- Alternate DNS Server: `8.8.8.8`

Additional validation steps included:

- verifying DNS forwarders on the Windows Server
- confirming pfSense firewall accessibility
- confirming Linux network configuration
- creating a host record for the Ubuntu server in DNS

---

## Final Verification

After the correction, the following tests succeeded:

- `nslookup google.com`
- `ping google.com`
- `ping ubuntusrv`

This confirmed:

- external DNS resolution working
- internal hostname resolution working
- stable network connectivity across the lab environment

---

## Key Skills Demonstrated

- Network troubleshooting
- DNS diagnostics
- Root cause analysis
- Windows network configuration
- Linux network diagnostics
- Infrastructure verification
- Firewall validation
- Enterprise troubleshooting methodology

---

## Documentation

Full project documentation:

[Enterprise Network Troubleshooting Lab.pdf](documentation/Enterprise%20Network%20Troubleshooting%20Lab.pdf)

---

## Screenshots

### Lab Baseline
![Lab Topology](screenshots/01-lab-topology-overview.png)
![Client IPConfig](screenshots/02-client-ipconfig.png)
![Server Network Configuration](screenshots/03-server-network-configuration.png)

### Problem Reproduction
![DNS Query Timeout](screenshots/04-dns-query-timeout.png)
![Internal Hostname Resolution Failure](screenshots/05-internal-hostname-resolution-failure.png)
![Web Server Unreachable](screenshots/06-web-server-unreachable.png)

### Diagnostic Investigation
![Gateway Connectivity Test](screenshots/07-gateway-connectivity-test.png)
![Routing Table Analysis](screenshots/08-routing-table-analysis.png)
![DNS Server Connectivity Test](screenshots/09-dns-server-connectivity-test.png)

### Infrastructure Verification
![pfSense Firewall Status](screenshots/10-pfsense-firewall-status.png)
![Linux Network Diagnostics](screenshots/11-linux-network-diagnostics.png)
![DNS Forwarder Configuration](screenshots/12-dns-forwarder-configuration.png)

### Root Cause and Resolution
![DNS Misconfiguration](screenshots/13-root-cause-dns-misconfiguration.png)
![DNS Configuration Correction](screenshots/14-dns-configuration-correction.png)
![Final Network Verification](screenshots/15-final-network-verification.png)

---

## Author

Kelvin Jacob Marcar  
ICT Technician | CompTIA Security+ | Active Directory, Microsoft 365, and IT Infrastructure Labs
<img width="468" height="645" alt="image" src="https://github.com/user-attachments/assets/4e61c938-3006-490f-84a6-1ad6a382c466" />

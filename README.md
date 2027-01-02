# SOC Lab Journal

A hands-on cybersecurity home lab built on Proxmox VE to develop practical skills in security operations, threat detection, incident investigation, infrastructure hardening, and security engineering.

I document the design decisions, implementation procedures, technical failures, remediation strategies, and validation results throughout the development of this environment.
## Lab Architecture

The lab runs on an Intel NUC 12 Pro using Proxmox VE as the virtualization platform. Virtual machines operate within a segmented lab network, with remote administrative access provided through Tailscale and SSH.

| VM ID | System | Role |
| --- | --- | --- |
| 101 | Windows Server 2019 | Active Directory Domain Controller and DNS |
| 102 | Windows 10 | Domain-Joined Workstation |
| 103 | Security Onion | Network Security Monitoring (Planned) |
| 104 | Ubuntu Server | Splunk Enterprise SIEM |

### Network Configuration

| Component | Configuration |
| --- | --- |
| Virtualization Platform | Proxmox VE |
| Lab Network | 192.168.100.0/24 |
| Isolated Bridge | vmbr1 |
| Active Directory Domain | soclabs.local |
| Domain Controller | 192.168.100.10 |
| Windows Workstation | 192.168.100.11 |
| Splunk Server | 192.168.100.12 |
| Remote Access | Tailscale and SSH |
| Network Filtering | nftables and UFW |
| Splunk Web | HTTPS / TCP 8000 |
| Log Ingestion | TCP 9997 |

## Technologies

| Category | Technologies |
| --- | --- |
| Virtualization | Proxmox VE |
| SIEM | Splunk Enterprise |
| Operating Systems | Windows Server 2019, Windows 10, Ubuntu Server, Debian |
| Identity Management | Active Directory Domain Services, DNS |
| Network Security | nftables, UFW, Tailscale, SSH |
| Cryptography | OpenSSL, TLS 1.3, X.509, Private PKI |
| Post-Quantum Cryptography | X25519MLKEM768 Hybrid Key Exchange |
| Security Monitoring | Windows Event Logs, Splunk Universal Forwarder, SPL |
| Recovery | Proxmox Snapshots, Configuration Backups, KV Store Backups |

## Table of Contents
- [Security Exercises](#security-exercises)
- [Security Architecture & Hardening](#security-architecture--hardening)
- [Lab Setup & Configuration](#steps-lab-setup--configuration)
- [Troubleshooting Logs](#errors-troubleshooting-logs)
- [Folder Structure](#folder-structure)

### Security Exercises

- [Exercise 01 – Investigating Failed Windows Logins](exercise-01-investigating-failed-windows-logins.md)

### Security Architecture & Hardening

This section highlights the security controls I implemented, the risks they address, and how I validated their effectiveness throughout the development of my SOC lab.

#### Network Security

- [Secure Remote Access with Tailscale](step-02-tailscale-setup.md)
- [Network Segmentation Using an Isolated Virtual Bridge](step-03-vmbr1-bridge.md)
- [Host-Based Firewall Configuration](step-08-configuring-firewalls.md)
- [Network Isolation and Traffic Filtering with nftables](step-11-nftables-network-isolation.md)
- [SIEM Migration to an Isolated Lab Network](step-12-migrating-splunk-to-lab.md)

#### System Hardening & Access Control

- [Secure Software Acquisition and Integrity Verification](step-19-software-integrity-verification.md)
- [Least Privilege and Non-Root Service Execution](step-20-splunk-least-privilege-systemd.md)
- [Splunk Enterprise Security Upgrade](step-21-splunk-enterprise-upgrade.md)

#### Cryptography & Public Key Infrastructure (PKI)

- [Cryptographic Security Baseline](step-16-cryptographic-security-baseline.md)
- [Post-Quantum Cryptography Compatibility Assessment](step-22-post-quantum-compatibility-assessment.md)
- [Hybrid Post-Quantum TLS 1.3 Implementation](step-23-hybrid-post-quantum-tls.md)
- [Private Certificate Authority and PKI Deployment](step-24-private-pki-deployment.md)
- [Custom TLS Certificate Deployment](step-25-splunk-custom-tls-certificates.md)
- [Browser-Based Hybrid Post-Quantum TLS Validation](step-26-post-quantum-browser-validation.md)

#### Security Monitoring & Log Integrity

- [Centralized Windows Event Log Collection](step-13-implementing-centralized-windows-event-log-collection-with-splunk.md)
- [Timestamp Accuracy and Clock Skew Remediation](step-14-investigating-missing-windows-events-and-correcting-clock-skew-in-splunk.md)
- [Post-Upgrade SIEM and Log Ingestion Validation](step-27-post-upgrade-siem-validation.md)

#### Disaster Recovery & Change Management

- [System Baselines and Recovery Snapshots](step-15-post-ingestion-baseline.md)
- [Upgrade Compatibility and Dependency Assessment](step-17-splunk-upgrade-compatibility.md)
- [Pre-Upgrade Disaster Recovery Strategy](step-18-pre-upgrade-disaster-recovery.md)
### Steps (Lab Setup & Configuration)

- [Step 01 – Proxmox Install & Repo Fix](error-01-proxmox-update.md)
- [Step 02 – Tailscale Remote Access Setup](step-02-tailscale-setup.md)
- [Step 03 – vmbr1 Bridge for Isolated Lab Network](step-03-vmbr1-bridge.md)
- [Step 04 – Active Directory Domain Services Setup](step-04-ad-ds-setup.md)
- [Step 05 – Windows 10 Client VM Setup](step-05-win10-client-setup.md)
- [Step 06 – DNS Domain Join](step-06-dns-domain-join.md)
- [Step 07 – AD DS Domain Join](step-07-ad-ds-domain-join.md)
- [Step 08 – Configuring Firewalls](step-08-configuring-firewalls.md)
- [Step 09 – Splunk Server Setup](step-09-splunk-server-setup.md)
- [Step 10 – Splunk HTTPS & Static IP Fix](step-10-splunk-https-static-ip.md)
- [Step 11 – Network Isolation with nftables](step-11-nftables-network-isolation.md)
- [Step 12 – Migrating Splunk to the Lab Network](step-12-migrating-splunk-to-lab.md)
- [Step 13 – Implementing Centralized Windows Event Log Collection with Splunk](step-13-implementing-centralized-windows-event-log-collection-with-splunk.md)
- [Step 14 – Investigating Missing Windows Events and Correcting Clock Skew in Splunk](step-14-investigating-missing-windows-events-and-correcting-clock-skew-in-splunk.md)
- [Step 15 – Establishing a Post-Ingestion Lab Baseline and Recovery Snapshots](step-15-post-ingestion-baseline.md)
- [Step 16 – Establishing a Cryptographic Security Baseline](step-16-cryptographic-security-baseline.md)
- [Step 17 – Assessing Splunk Upgrade Compatibility](step-17-splunk-upgrade-compatibility.md)
- [Step 18 – Implementing a Pre-Upgrade Disaster Recovery Strategy](step-18-pre-upgrade-disaster-recovery.md)
- [Step 19 – Secure Software Acquisition and Integrity Verification](step-19-software-integrity-verification.md)
- [Step 20 – Implementing Least Privilege and Native systemd Management](step-20-splunk-least-privilege-systemd.md)
- [Step 21 – Splunk Enterprise Upgrade](step-21-splunk-enterprise-upgrade.md)
- [Step 22 – Post-Quantum Compatibility Assessment](step-22-post-quantum-compatibility-assessment.md)
- [Step 23 – Implementing Hybrid Post-Quantum TLS](step-23-hybrid-post-quantum-tls.md)
- [Step 24 – Private PKI Deployment](step-24-private-pki-deployment.md)
- [Step 25 – Deploying Custom TLS Certificates to Splunk Web](step-25-splunk-custom-tls-certificates.md)
- [Step 26 – Post-Quantum Browser Validation](step-26-post-quantum-browser-validation.md)
- [Step 27 – Post-Upgrade SIEM Validation](step-27-post-upgrade-siem-validation.md)
### Errors (Troubleshooting Logs)

- [Error 01 – Proxmox Package Database Update Failure](error-01-proxmox-update.md)
- [Error 02 – VirtIO Driver Missing During Windows Server Setup](error-02-virtio-driver.md)
- [Error 03 – VirtIO NIC Driver Missing](error-03-virtio-nic.md)
- [Error 04 – VirtIO Driver “No Signed Device Drivers” During Windows 10 Client Setup](error-04-virtio-driver-nosigned.md)
- [Error 05 – DNS Resolution Fails with IPv6 (nslookup Timeout)](error-05-dns-ipv6.md)
- [Error 06 – DNS Resolution Failure](error-06-dns-resolution.md)
- [Error 07 - Windows 10 Domain Login Failure After Applying nftables Rules](error-07-nftables-domain-login-failure.md)
- [Error 08 – Invalid Splunk Web Configuration Directive](error-08-invalid-splunk-web-configuration.md)
- [Error 09 – Post-Quantum TLS Handshake Failure](error-09-post-quantum-tls-handshake-failure.md)
- [Error 10 – Splunk Certificate Trust Failure](error-10-splunk-certificate-trust-failure.md)

---

## Folder Structure

The repository root contains `README.md`, `LICENSE`, and the Markdown entries linked above. Each entry keeps its screenshots in a numbered folder.

| Entry | Markdown file | Screenshot folder |
| --- | --- | --- |
| Step 01 and Error 01 | `error-01-proxmox-update.md` | `Error-1/` |
| Steps 02–15 | `step-02-tailscale-setup.md` through `step-15-post-ingestion-baseline.md` | `Step-2/` through `Step-15/` |
| Errors 02–06 | `error-02-virtio-driver.md` through `error-06-dns-resolution.md` | `Error-2/` through `Error-6/` |
| Future security exercises | `exercise-01-title.md` | `Exercise-1/` |

## How to Add a New Entry

1. Create a Markdown file in the repository root using `exercise-XX-title.md`, `step-XX-title.md`, or `error-XX-title.md`.
2. Put screenshots in the matching folder. Use numbered, descriptive filenames such as `01-proxmox-configuration-backup.png`.
3. Copy the relevant template below and replace the placeholders. Match each image path to the filename and capitalization on disk.
4. Add a relative link under the appropriate heading in the table of contents. When publishing the first exercise, replace the placeholder text with the exercise link.
5. Preview the entry and check that its links and screenshots open on GitHub.

---

## Format Templates

### Security Exercise Template

```markdown
# Exercise X – Title

## Objective

What activity did I want to detect or investigate?

## Lab Setup

Which hosts, log sources, and tools did I use?

## Actions Taken

1. **Describe the action**
    - Explain what I did and what I expected to see.\
      ![Describe the evidence](Exercise-X/01-example.png)

## Findings

Which events, timestamps, or query results supported my conclusion?

## Lesson Learned

What would I change in the next exercise?
```

### Step Template

```markdown
# Step X – Title

## Context (what I was doing)

What was I setting up, and why?

## Actions Taken

1. **Describe the action**
    - Explain what I changed and how I checked it.\
      ![Describe the result](Step-X/01-example.png)

## Result

What did I verify, and what remains unresolved?

## Lesson Learned

What did I learn from this step?
```

### Error Template

```markdown
# Error X – Title

## Context (what I was doing)

What was I trying to do when the error occurred?

## Error Message

Include the exact message and explain its impact.

![Describe the error](Error-X/01-example.png)

## Root Cause

What evidence identified the cause? If the cause is still unknown, say so.

## Fix Applied

1. Describe the change.
2. Explain how I verified the fix.

## Lesson Learned

How would I recognize or prevent this issue next time?
```

## Tips for Links & Images

| Purpose | Markdown example |
| --- | --- |
| Link to an entry | `[Step 15](step-15-post-ingestion-baseline.md)` |
| Open a screenshot folder | `[Step 15 screenshots](Step-15/)` |
| Open an image at full size | `[![Storage utilization](Step-15/04-storage-utilization-verification.png)](Step-15/04-storage-utilization-verification.png)` |
| Jump to a heading | `[Step 15 lesson](step-15-post-ingestion-baseline.md#lesson-learned)` |

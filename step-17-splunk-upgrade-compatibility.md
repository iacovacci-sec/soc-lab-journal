# Step 17 – Assessing Splunk Upgrade Compatibility

## Context (what I was doing)

During my previous cryptographic security assessment, I established that my existing Splunk Enterprise deployment successfully negotiated TLS 1.2 but failed when attempting to establish a TLS 1.3 connection using hybrid post-quantum key exchange.

Before upgrading Splunk Enterprise from version 10.0.0 to 10.4.7, I wanted to assess the compatibility of my existing environment and identify potential upgrade risks.

Because Splunk serves as the central log collection and analysis platform within my SOC lab, an unsuccessful upgrade could interrupt security monitoring, affect indexed data or introduce configuration problems.

My assessment focused on the following areas:

- Virtual machine configuration and resource allocation
- Operating system and kernel compatibility
- CPU architecture and available instruction sets
- Storage capacity and utilization
- Installed Splunk applications
- Splunk KV Store health and configuration
- Active licensing configuration
- Debian package upgrade simulation
- Existing service ownership and permissions

## Actions Taken

1. **Verified the Splunk virtual machine and host resources**

   I started the Splunk virtual machine from my Proxmox host and verified its operational status.

   I also inspected the virtual machine architecture, network configuration and available physical host memory.

   ```bash
   qm start 104

   qm status 104

   qm config 104 | grep -E '^(bios|efidisk|tpmstate|machine|net)'

   free -h
   ```

   I recorded the following information.

   | Component | Configuration |
   | --- | --- |
   | Virtual Machine ID | 104 |
   | Virtual Machine Status | Running |
   | Machine Type | q35 |
   | Network Adapter | VirtIO |
   | Network Bridge | vmbr1 |
   | VM Network Firewall Flag | Enabled |
   | Proxmox Host Memory | 30 GiB |
   | Available Host Memory | 19 GiB |
   | Host Swap Usage | 0 B |

   The virtual machine started successfully and the Proxmox host had approximately 19 GiB of available memory at the time of inspection.

   ![Splunk virtual machine startup and Proxmox host memory verification](Step-17/01-splunk-vm-startup.png)

2. **Reviewed virtual machine configuration and storage capacity**

   I inspected the complete virtual machine configuration, existing recovery snapshots and Proxmox storage utilization.

   ```bash
   qm config 104

   qm listsnapshot 104

   pvesm status
   ```

   The Splunk virtual machine had the following resource allocation.

   | Component | Configuration |
   | --- | --- |
   | Virtual Machine Name | Splunk-Server |
   | CPU Type | Host |
   | CPU Sockets | 1 |
   | Virtual CPU Cores | 4 |
   | Allocated Memory | 8192 MiB |
   | Virtual Disk | 100 GiB |
   | Disk Interface | VirtIO |
   | Storage Backend | local-lvm |
   | Machine Type | q35 |
   | Network Bridge | vmbr1 |

   I also reviewed the existing snapshots.

   | Snapshot | Purpose |
   | --- | --- |
   | `baseline_pre_log_ingestion` | Recovery point before Windows log ingestion |
   | `baseline_post_log_ingestion` | Recovery point following successful log ingestion and security configuration |

   Both previous recovery points were present.

   I then reviewed the available Proxmox storage resources.

   | Storage | Type | Utilization | Status |
   | --- | --- | --- | --- |
   | local | Directory | 37.54% | Active |
   | local-lvm | LVM-Thin | 7.76% | Active |

   The storage assessment provided a reference for planning additional recovery snapshots and a full virtual machine backup before performing the upgrade.

   ![Splunk virtual machine configuration, existing recovery snapshots and Proxmox storage utilization](Step-17/02-vm-configuration-storage.png)

3. **Assessed CPU architecture and system compatibility**

   I connected to the Splunk server and inspected the installed Debian package, Linux kernel, GNU C Library version and processor capabilities.

   ```bash
   dpkg -l | grep -i splunk

   uname -r

   ldd --version | head -1

   lscpu | grep -E 'Model name|Architecture|CPU\(s\)'

   grep -m1 '^flags' /proc/cpuinfo | grep -oE 'avx2|avx|aes|sse4_2'
   ```

   I recorded the following system information.

   | Component | Detected Value |
   | --- | --- |
   | Installed Splunk Version | 10.0.0 |
   | Package Architecture | amd64 |
   | Linux Kernel | 5.15.0-152-generic |
   | GNU C Library | 2.35 |
   | CPU Architecture | x86_64 |
   | Processor | 12th Gen Intel Core i7-1260P |
   | Available Virtual CPUs | 4 |

   I also confirmed that the following CPU instruction sets were available inside the virtual machine.

   | Instruction Set | Status |
   | --- | --- |
   | SSE4.2 | Available |
   | AES-NI | Available |
   | AVX | Available |
   | AVX2 | Available |

   The virtual machine was configured with the host CPU type, and the guest operating system could access the processor features inspected during this assessment.

   Verifying these capabilities from inside the guest allowed me to confirm which CPU instructions were available to the applications running within the virtual machine.

   I then inspected the existing Splunk installation size, data directory and installed applications.

   ```bash
   sudo du -sh /opt/splunk

   sudo du -sh /opt/splunk/var/lib/splunk

   sudo ls /opt/splunk/etc/apps/
   ```

   | Directory | Disk Usage |
   | --- | --- |
   | `/opt/splunk` | 5.7 GiB |
   | `/opt/splunk/var/lib/splunk` | 498 MiB |

   The application inventory included components such as the following.

   - Search and Reporting
   - Splunk Dashboard Studio
   - Splunk Monitoring Console
   - Splunk Secure Gateway
   - Splunk HTTP Input
   - Splunk Deployment Server Configuration
   - Python Upgrade Readiness App
   - Splunk Rapid Diag

   I documented the existing application inventory to provide a reference for identifying missing applications or unexpected changes following the upgrade.

   This inventory established which application directories were present. Individual application compatibility would require separate validation.

   ![Installed Splunk package, Linux kernel, CPU instruction sets, disk usage and application inventory](Step-17/03-system-hardware-compatibility.png)

4. **Verified Splunk KV Store health**

   Before performing the upgrade, I inspected the health of the Splunk Key Value Store (KV Store).

   I wanted to establish whether the existing database was operational and determine whether any migration or version upgrade was already in progress.

   ```bash
   sudo /opt/splunk/bin/splunk show kvstore-status --verbose
   ```

   I recorded the following results.

   | KV Store Attribute | Value |
   | --- | --- |
   | Server Version | 7.0.18 |
   | Feature Compatibility Version | 7.0 |
   | Status | Ready |
   | Backup and Restore Status | Ready |
   | Storage Engine | WiredTiger |
   | Replication Status | KV Store Captain |
   | Standalone | Enabled |
   | Listening Port | 8191 |
   | Version Upgrade in Progress | 0 |

   The KV Store reported a ready status, and no version upgrade was in progress.

   I also observed the following certificate validation warning.

   ```text
   WARNING: Server Certificate Hostname Validation is disabled.
   Please see server.conf/[sslConfig]/cliVerifyServerName for details.
   ```

   I documented this as an additional security finding involving Splunk CLI certificate hostname validation.

   This warning was separate from the Splunk Web certificate chain verification errors identified during Step 16.

   ![Splunk KV Store health, database version, replication status and backup readiness](Step-17/04-kvstore-health-status.png)

5. **Verified the effective KV Store configuration**

   I used Splunk's built-in `btool` utility to inspect the effective KV Store configuration.

   ```bash
   sudo /opt/splunk/bin/splunk btool server list kvstore |
   grep -Ei 'disabled|storageEngine'
   ```

   The relevant configuration values were as follows.

   ```ini
   disabled = false
   storageEngine = wiredTiger
   storageEngineMigration = false
   ```

   | Configuration | Value |
   | --- | --- |
   | KV Store Disabled | False |
   | Storage Engine | WiredTiger |
   | Storage Engine Migration | False |

   The effective configuration confirmed that the KV Store was enabled and configured to use WiredTiger.

   These findings were consistent with the operational status returned by the previous health check.

   ![Effective KV Store configuration showing WiredTiger and enabled database functionality](Step-17/05-kvstore-configuration.png)

6. **Verified the active Splunk license**

   I inspected the existing licensing configuration to establish which license group was active before the upgrade.

   ```bash
   sudo /opt/splunk/bin/splunk btool server list license |
   grep -i active_group
   ```

   The command returned the following configuration.

   ```ini
   active_group = Free
   ```

   This confirmed that my Splunk installation was operating under the Splunk Free license group.

   I recorded the licensing configuration so I could compare it against the deployment following the upgrade.

   ![Splunk licensing configuration confirming the active Free license group](Step-17/06-splunk-license-verification.png)

7. **Confirmed the installed Ubuntu operating system**

   During a subsequent SSH connection from the Proxmox host, I reviewed the Ubuntu login banner and system information.

   ```bash
   ssh splunkadmin@192.168.100.12
   ```

   The login banner confirmed the following operating system details.

   | Component | Value |
   | --- | --- |
   | Operating System | Ubuntu 22.04.5 LTS |
   | Kernel | 5.15.0-152-generic |
   | Architecture | x86_64 |
   | Memory Usage | 10% |
   | Swap Usage | 0% |
   | System Load | 0.18 |

   I also observed that the server was unable to contact the Ubuntu release information service.

   ```text
   Failed to connect to https://changelogs.ubuntu.com/meta-release-lts.
   Check your Internet connection or proxy settings.
   ```

   This was consistent with the restricted network connectivity of my isolated SOC lab.

   The login banner also indicated that the available package information was more than a week old. I therefore could not use the displayed update count to establish the server's current patch status.

   I planned to transfer the Splunk upgrade package into the isolated environment through the Proxmox host and verify its integrity before installation.

   ![Ubuntu Server operating system version, kernel architecture and system resource utilization](Step-17/07-ubuntu-version-verification.png)

8. **Simulated the Splunk Enterprise upgrade**

   After transferring the upgrade package into the isolated environment, I performed a simulated installation using the Debian Advanced Package Tool (APT).

   This allowed me to inspect the proposed package changes without installing the upgrade or downloading additional packages.

   ```bash
   sudo apt-get --simulate --no-download install \
   ./splunk-10.4.7-9ef1278f727f-linux-amd64.deb
   ```

   The simulation returned the following results.

   ```text
   The following packages will be upgraded:
     splunk

   1 upgraded, 0 newly installed, 0 to remove and 0 not upgraded.

   Inst splunk [10.0.0] (10.4.7 local-deb [amd64])
   Conf splunk (10.4.7 local-deb [amd64])
   ```

   | Upgrade Assessment | Result |
   | --- | --- |
   | Existing Version | 10.0.0 |
   | Target Version | 10.4.7 |
   | Packages to Upgrade | 1 |
   | Additional Packages | 0 |
   | Packages to Remove | 0 |
   | Dependency Errors Reported | None |
   | Actual Installation Performed | No |

   APT recognized the package as an upgrade to the existing installation and reported no dependency errors during the simulation.

   I then inspected the existing Splunk process ownership, installation directory permissions, service status, package database and available filesystem capacity.

   ```bash
   ps -C splunkd -o user,group,pid,comm

   ls -ld /opt/splunk

   systemctl is-active splunk

   sudo dpkg --audit

   df -h /
   ```

   The following results were recorded.

   | Component | Result |
   | --- | --- |
   | Splunk Service Status | Active |
   | Splunk Process Owner | root |
   | Splunk Process Group | root |
   | Installation Directory Owner | splunk |
   | Installation Directory Group | splunk |
   | Package Audit | No issues reported |
   | Root Filesystem Size | 48 GiB |
   | Used Storage | 16 GiB |
   | Available Storage | 30 GiB |
   | Filesystem Utilization | 35% |

   Although Proxmox allocated a 100 GiB virtual disk to the server, the Ubuntu root filesystem had approximately 48 GiB of configured capacity.

   I also identified an important security issue during this assessment. The Splunk installation directory belonged to the dedicated `splunk` account, but the running `splunkd` processes were executing as `root`.

   I documented this finding for remediation before performing the actual upgrade.

   ![Simulated Splunk upgrade, package audit, process ownership and available filesystem capacity](Step-17/08-upgrade-simulation-disk-capacity.png)

## Result

I completed a pre-upgrade compatibility assessment of my existing Splunk Enterprise deployment.

The assessment established the following baseline.

| Assessment Category | Result | Status |
| --- | --- | --- |
| Operating System | Ubuntu 22.04.5 LTS | Verified |
| System Architecture | x86_64 | Verified |
| CPU Allocation | 4 vCPUs | Verified |
| Memory Allocation | 8 GiB | Verified |
| CPU Instruction Sets | SSE4.2, AES-NI, AVX, AVX2 | Verified |
| GNU C Library | 2.35 | Verified |
| Available Root Filesystem Storage | 30 GiB | Verified |
| Installed Splunk Version | 10.0.0 | Verified |
| Target Splunk Version | 10.4.7 | Verified |
| Application Inventory | Recorded | Documented |
| Individual Application Compatibility | Further validation required | Pending |
| KV Store Version | 7.0.18 | Verified |
| KV Store Health | Ready | Verified |
| KV Store Storage Engine | WiredTiger | Verified |
| License Group | Free | Verified |
| Package Upgrade Simulation | Successful | Passed |
| Package Database Audit | No issues reported | Passed |
| Splunk Process Ownership | root | Remediation Required |
| CLI Certificate Hostname Validation | Disabled | Remediation Required |

The package simulation identified no dependency conflicts or additional package requirements.

However, the assessment also identified several areas requiring attention before completing the migration.

- Establishing a dedicated pre-upgrade recovery point
- Creating and verifying a complete virtual machine backup
- Preserving the existing KV Store data
- Correcting excessive Splunk service privileges
- Reviewing certificate validation settings
- Validating application functionality following the upgrade

The successful package simulation provided evidence that the package manager could plan the upgrade. Full application compatibility, database migration and operational functionality would still require validation following installation.

I deferred the actual upgrade until the appropriate disaster recovery and system hardening measures were in place.

## Lesson Learned

I learned that preparing for a SIEM upgrade requires examining the entire environment supporting the application.

Reviewing the operating system, CPU instruction sets, database health, licensing configuration and available storage helped me identify potential compatibility issues before modifying the deployment.

I also learned the importance of distinguishing between virtual hardware allocation and the resources available inside a guest operating system. Although the virtual machine had a 100 GiB virtual disk, the configured Ubuntu root filesystem had approximately 48 GiB of usable capacity.

The assessment also revealed an existing privilege management issue that I had not previously identified. Splunk was running with root privileges despite having a dedicated service account.

This finding reinforced the value of incorporating security configuration reviews into routine system maintenance and upgrade planning.

Finally, performing a simulated installation allowed me to evaluate the proposed package changes while preserving the existing operational environment.

These findings provided the foundation for developing a disaster recovery strategy and implementing least privilege before proceeding with the Splunk Enterprise upgrade.

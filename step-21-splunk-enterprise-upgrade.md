# Step 21 – Splunk Enterprise Upgrade

## Context (what I was doing)

After establishing disaster recovery options, verifying software integrity, and implementing least-privilege service execution, I proceeded with upgrading Splunk Enterprise from version 10.0.0 to 10.4.7.

The objective was to modernize the SIEM's underlying cryptographic capabilities in preparation for hybrid post-quantum TLS implementation while preserving existing security controls and operational functionality.

### Environment

| Component | Configuration |
|---|---|
| Hypervisor | Proxmox VE |
| Virtual Machine | 104 – Splunk-Server |
| Operating System | Ubuntu Server 22.04.5 LTS |
| IP Address | 192.168.100.12 |
| Original Version | Splunk Enterprise 10.0.0 |
| Target Version | Splunk Enterprise 10.4.7 |
| Architecture | AMD64 |
| Service Manager | systemd |
| Service Account | splunk |

### Prerequisites

- [Step 18 – Pre-Upgrade Disaster Recovery](step-18-pre-upgrade-disaster-recovery.md)
- [Step 19 – Software Integrity Verification](step-19-software-integrity-verification.md)
- [Step 20 – Splunk Least Privilege and systemd](step-20-splunk-least-privilege-systemd.md)
- [Error 08 – Invalid Splunk Web Configuration](error-08-invalid-splunk-web-configuration.md)

## Actions Taken

1. **Upgraded Splunk Enterprise to version 10.4.7.**

   I performed an in-place upgrade using the previously downloaded and SHA-512 verified Debian package.

   ```text
   splunk-10.4.7-9ef1278f727f-linux-amd64.deb
   ```

   During installation, the package manager confirmed that the existing version was being replaced.

   ```text
   Unpacking splunk (10.4.7) over (10.0.0) ...
   Setting up splunk (10.4.7) ...
   ```

   Several warnings appeared during installation involving non-empty directories associated with the previous installation, including legacy Python 3.9 dependencies.

   An additional message indicated that a Python 3.7 site-packages directory could not be located.

   ```text
   find: '/opt/splunk/lib/python3.7/site-packages':
   No such file or directory
   ```

   These messages did not prevent package installation from completing.

   The systemd configuration was reloaded, and package verification returned the expected version.

   ```text
   splunk 10.4.7
   ===== PACKAGE INSTALLATION COMPLETE =====
   ```

   ![Splunk Enterprise package upgrade](Step-21/01-splunk-package-upgrade.png)

2. **Verified that least-privilege configurations were preserved.**

   Before starting the upgraded service, I checked whether the installation had modified file ownership or service account settings.

   ```bash
   sudo find /opt/splunk -xdev ! -user splunk | wc -l
   ```

   The command returned `0`, confirming that every checked entry within the installation filesystem was owned by the dedicated Splunk account.

   I then verified the systemd service configuration.

   ```bash
   sudo systemctl show Splunkd.service -p User -p Group
   ```

   ```text
   User=splunk
   Group=splunk
   ```

   I also verified the operating system account specified in the Splunk launch configuration.

   ```bash
   sudo grep '^SPLUNK_OS_USER' /opt/splunk/etc/splunk-launch.conf
   ```

   ```text
   SPLUNK_OS_USER=splunk
   ```

   Finally, I confirmed that the service remained inactive before startup.

   ```bash
   systemctl is-active Splunkd.service
   ```

   ```text
   inactive
   ```

   ![Post-upgrade ownership and least-privilege verification](Step-21/02-post-upgrade-permission-verification.png)

3. **Verified the upgraded Splunk version and cryptographic library.**

   After starting the upgraded service, I verified the installed Splunk version using the dedicated service account.

   ```bash
   sudo -u splunk /opt/splunk/bin/splunk version
   ```

   ```text
   Splunk 10.4.7 (build 9ef1278f727f)
   ```

   I then checked the OpenSSL version bundled with Splunk.

   ```bash
   sudo -u splunk /opt/splunk/bin/splunk cmd openssl version
   ```

   ```text
   OpenSSL 3.5.9 29 Sep 2026 (Library: OpenSSL 3.5.9 29 Sep 2026)
   ```

   Identifying the bundled OpenSSL version established the cryptographic baseline for subsequent post-quantum compatibility testing.

   I reviewed the systemd service status.

   ```bash
   systemctl status Splunkd.service --no-pager
   ```

   The service reported an active and running state.

   I also observed that the upgraded installation was using Python 3.13, replacing the previously observed Python 3.9 runtime.

   ![Splunk version, OpenSSL version and systemd service verification](Step-21/03-splunk-version-service-verification.png)

4. **Validated KV Store health following the upgrade.**

   I checked the KV Store to verify its operational state and determine whether a version upgrade was still in progress.

   ```bash
   sudo -u splunk /opt/splunk/bin/splunk show kvstore-status --verbose |
   grep -Ei 'status|serverVersion|versionUpgradeInProgress'
   ```

   The following results were returned.

   | Parameter | Value |
   |---|---|
   | backupRestoreStatus | Ready |
   | migrationStatus | NotStarted |
   | replicationStatus | KV store captain |
   | status | ready |
   | versionUpgradeInProgress | 0 |
   | serverVersion | 8.0.37 |

   The KV Store had transitioned from version 7.0.18 to 8.0.37 and reported a ready state with no version upgrade in progress.

   The CLI also returned a certificate hostname validation warning, which remained an outstanding security configuration issue.

5. **Verified Windows forwarder connectivity.**

   I inspected established TCP connections on the Splunk receiving port.

   ```bash
   sudo ss -tnp | grep ':9997'
   ```

   Both Windows systems had established connections to the upgraded Splunk server.

   | Source | IP Address | Destination Port | Status |
   |---|---|---|---|
   | Windows Server – Domain Controller | 192.168.100.10 | 9997 | Established |
   | Windows 10 Client | 192.168.100.11 | 9997 | Established |

   This confirmed that both forwarders had reconnected following the upgrade. End-to-end event ingestion would be validated separately through Splunk searches.

   ![Post-upgrade KV Store health and Windows forwarder connectivity](Step-21/04-kvstore-forwarder-verification.png)

## Result

Successfully upgraded Splunk Enterprise from version 10.0.0 to 10.4.7 while preserving the previously implemented least-privilege service configuration.

### Component Comparison

| Component | Before Upgrade | After Upgrade |
|---|---|---|
| Splunk Enterprise | 10.0.0 | 10.4.7 |
| Python Runtime | 3.9 | 3.13 |
| KV Store | 7.0.18 | 8.0.37 |
| Service Manager | systemd | systemd |
| Configured Service Account | splunk | splunk |
| Forwarder Connections | 2 | 2 |

### Post-Upgrade Validation

| Validation Check | Result |
|---|---|
| Package installation | Passed |
| Installed version verification | Passed |
| File ownership verification | Passed |
| Least-privilege configuration | Preserved |
| systemd service startup | Passed |
| Bundled OpenSSL version | 3.5.9 |
| KV Store readiness | Passed |
| Windows forwarder connectivity | Passed |
| Certificate hostname validation | Outstanding |
| End-to-end event ingestion | Pending separate validation |
| Post-quantum TLS negotiation | Pending compatibility testing |

The upgraded environment was ready for further cryptographic compatibility assessment.

## Lesson Learned

A successful package installation is only one component of a successful SIEM upgrade.

I learned the importance of independently validating service account configurations, filesystem ownership, cryptographic dependencies, database health, and network connectivity after a major software change.

This upgrade also demonstrated the importance of distinguishing between application-level cryptographic libraries and operating system libraries when assessing post-quantum readiness.

Verifying these components individually established a reliable baseline for the next phase of the cryptographic migration.

# Step 20 – Implementing Least Privilege and Native systemd Management

## Context (what I was doing)

During my pre-upgrade compatibility assessment, I discovered that Splunk Enterprise was executing under the Linux `root` account despite the existence of a dedicated `splunk` service account.

The installation directory belonged to the dedicated service account, but the running Splunk daemon processes retained root privileges.

I also identified that Splunk was being managed through a legacy System V (SysV) initialization script that systemd automatically converted into a compatibility service.

Before upgrading Splunk Enterprise from version 10.0.0 to 10.4.7, I decided to address these configuration issues and establish a more restrictive service execution model.

This work focused on implementing the principle of least privilege and improving Linux service management within my SOC environment.

My objectives included the following.

- Identify the existing Splunk service startup mechanism
- Investigate excessive process privileges
- Audit installation directory ownership
- Preserve the existing startup configuration
- Correct file and directory ownership
- Replace legacy SysV service management with native systemd management
- Configure Splunk to execute under a dedicated service account
- Verify continued SIEM functionality following remediation

## Actions Taken

1. **Identified the existing Splunk service management configuration**

   I began by inspecting the operational status of the existing Splunk service and confirming that the application was running.

   ```bash
   systemctl status splunk --no-pager

   sudo /opt/splunk/bin/splunk status

   sudo ss -lntp | grep -E ':(8000|8089|9997)\b'
   ```

   The service returned the following information.

   ```text
   splunk.service - LSB: Start splunk
   Loaded: loaded (/etc/init.d/splunk; generated)
   Active: active (running)
   ```

   The service documentation also referenced the following systemd component.

   ```text
   systemd-sysv-generator
   ```

   This indicated that Splunk was using a legacy initialization script located at `/etc/init.d/splunk`.

   The systemd service was being generated automatically from the existing SysV startup configuration.

   I also verified that the expected Splunk network services were listening.

   | Port | Purpose | Status |
   | --- | --- | --- |
   | TCP 8000 | Splunk Web | Listening |
   | TCP 8089 | Splunk Management API | Listening |
   | TCP 9997 | Splunk Forwarder Receiver | Listening |

   I recorded this operational state as a baseline for comparison following the service migration.

   ![Legacy Splunk SysV service configuration and active network listeners](Step-20/01-legacy-splunk-service.png)

2. **Discovered excessive service privileges**

   I inspected the operating system user and group associated with the running Splunk daemon processes.

   ```bash
   ps -C splunkd -o user,group,pid,comm

   ls -ld /opt/splunk

   systemctl is-active splunk
   ```

   The process inspection returned the following results.

   ```text
   USER    GROUP    PID    COMMAND
   root    root     1034   splunkd
   root    root     1040   splunkd
   root    root     1277   splunkd
   root    root     1695   splunkd
   root    root     1696   splunkd
   ```

   The installation directory returned the following ownership information.

   ```text
   drwxr-xr-x 12 splunk splunk 4096 Jan 1 11:29 /opt/splunk
   ```

   I identified a discrepancy between the installation directory ownership and the privileges assigned to the running application.

   | Security Attribute | Existing Configuration |
   | --- | --- |
   | Splunk Process Owner | root |
   | Splunk Process Group | root |
   | Installation Directory Owner | splunk |
   | Installation Directory Group | splunk |
   | Service Status | Active |
   | Observed Root-Owned Splunk Daemons | 5 |

   Running a network-accessible application with root privileges increases the potential impact of an application compromise.

   Because Splunk processes security event data, accepts incoming network connections and provides an administrative web interface, I wanted to restrict its operating system privileges to those required for normal functionality.

   ![Discovery of root-owned Splunk daemon processes despite dedicated installation directory ownership](Step-20/02-root-process-discovery.png)

3. **Audited the service account, startup configuration and filesystem ownership**

   I verified that a dedicated Linux service account already existed for Splunk.

   ```bash
   id splunk
   ```

   The command returned the following information.

   ```text
   uid=1001(splunk) gid=1001(splunk) groups=1001(splunk)
   ```

   I then inspected the active Splunk launch configuration.

   ```bash
   sudo cat /opt/splunk/etc/splunk-launch.conf |
   grep -vE '^(#|$)'
   ```

   The following configuration was present.

   ```ini
   SPLUNK_HOME=/opt/splunk
   SPLUNK_SERVER_NAME=Splunkd
   PYTHONHTTPSVERIFY=0
   PYTHONUTF8=1
   ENABLE_CPUSHARES=true
   ```

   I observed that the active configuration did not contain an explicit `SPLUNK_OS_USER` assignment.

   I then inspected the existing systemd service definition.

   ```bash
   sudo systemctl cat splunk
   ```

   The generated service was located at the following path.

   ```text
   /run/systemd/generator.late/splunk.service
   ```

   The relevant service configuration included the following directives.

   ```ini
   [Unit]
   SourcePath=/etc/init.d/splunk
   Description=LSB: Start splunk

   [Service]
   Type=forking
   Restart=no
   ExecStart=/etc/init.d/splunk start
   ExecStop=/etc/init.d/splunk stop
   ```

   I inspected the legacy initialization script for commands associated with changing the execution account.

   ```bash
   sudo grep -nE 'USER|su |runuser|SPLUNK_HOME' /etc/init.d/splunk
   ```

   The search returned no matching lines.

   I then performed a recursive ownership assessment of the Splunk installation directory.

   ```bash
   sudo find /opt/splunk -xdev ! -user splunk | wc -l
   ```

   The command returned the following result.

   ```text
   6473
   ```

   This identified 6,473 filesystem entries within the inspected installation filesystem that were not owned by the dedicated `splunk` account.

   | Audit Item | Finding |
   | --- | --- |
   | Dedicated Service Account | Present |
   | Dedicated Service Group | Present |
   | Explicit SPLUNK_OS_USER Assignment | Absent |
   | Startup Mechanism | Legacy SysV |
   | Native Splunk systemd Unit | Absent |
   | Filesystem Ownership Exceptions | 6,473 |
   | Running Process Account | root |

   I also observed that `PYTHONHTTPSVERIFY` was configured as `0`. I documented this as a separate certificate verification setting requiring further security review.

   ![Splunk service account inspection, legacy startup configuration and filesystem ownership audit](Step-20/03-service-configuration-audit.png)

4. **Backed up the existing startup configuration and stopped Splunk**

   Before modifying the service configuration, I created a dedicated backup directory within the root user's home directory.

   ```bash
   sudo mkdir -p /root/splunk-pre-upgrade
   ```

   I preserved the existing SysV initialization script.

   ```bash
   sudo cp -a /etc/init.d/splunk \
   /root/splunk-pre-upgrade/
   ```

   I also preserved the existing Splunk launch configuration.

   ```bash
   sudo cp -a /opt/splunk/etc/splunk-launch.conf \
   /root/splunk-pre-upgrade/
   ```

   The `-a` option preserved the original file attributes during the backup operation.

   I then stopped the existing Splunk service.

   ```bash
   sudo systemctl stop splunk
   ```

   I verified the service status, checked for remaining Splunk daemon processes and inspected the backup directory.

   ```bash
   systemctl is-active splunk

   ps -C splunkd -o user,group,pid,comm

   sudo ls -lh /root/splunk-pre-upgrade/
   ```

   The service returned the following status.

   ```text
   inactive
   ```

   No remaining `splunkd` processes appeared in the process inspection.

   I also confirmed that both configuration backups were present.

   | Backup File | Purpose |
   | --- | --- |
   | `splunk` | Original SysV initialization script |
   | `splunk-launch.conf` | Original Splunk launch configuration |

   With the application stopped and the original configuration preserved, I proceeded with the service migration.

   ![Original startup configuration backups and successful Splunk service shutdown](Step-20/04-configuration-backup-shutdown.png)

5. **Corrected filesystem ownership and implemented native systemd management**

   I disabled the existing Splunk automatic startup configuration.

   ```bash
   sudo /opt/splunk/bin/splunk disable boot-start
   ```

   Splunk returned the following confirmation.

   ```text
   Disabled.
   ```

   With the service stopped, I recursively assigned ownership of the Splunk installation directory to the dedicated service account and group.

   ```bash
   sudo chown -R splunk:splunk /opt/splunk
   ```

   I then used the Splunk boot-start utility to generate a native systemd service configured to execute under the dedicated `splunk` account.

   ```bash
   sudo /opt/splunk/bin/splunk enable boot-start \
   -systemd-managed 1 \
   -user splunk \
   -group splunk
   ```

   The command returned the following confirmation.

   ```text
   Systemd unit file installed at /etc/systemd/system/Splunkd.service.
   Configured as systemd managed service.
   ```

   I reloaded the systemd configuration and inspected the newly generated service unit.

   ```bash
   sudo systemctl daemon-reload

   sudo systemctl cat Splunkd.service
   ```

   The new service definition contained the following relevant configuration directives.

   ```ini
   [Unit]
   After=network-online.target
   Wants=network-online.target

   [Service]
   Type=simple
   Restart=always
   ExecStart=/opt/splunk/bin/splunk _internal_launch_under_systemd
   KillMode=mixed
   KillSignal=SIGINT
   TimeoutStopSec=360
   LimitNOFILE=65536
   User=splunk
   Group=splunk
   Delegate=true

   [Install]
   WantedBy=multi-user.target
   ```

   I reviewed the relevant service parameters.

   | Configuration | Purpose |
   | --- | --- |
   | `User=splunk` | Execute the main service under the dedicated account |
   | `Group=splunk` | Assign the dedicated service group |
   | `Type=simple` | Allow systemd to supervise the primary service process |
   | `Restart=always` | Configure automatic restart behavior subject to the unit's exit-status rules |
   | `LimitNOFILE=65536` | Configure the open file descriptor limit |
   | `TimeoutStopSec=360` | Configure the service shutdown timeout |
   | `After=network-online.target` | Establish startup ordering |
   | `WantedBy=multi-user.target` | Support automatic startup during normal system initialization |

   I verified that the new systemd service was enabled.

   ```bash
   systemctl is-enabled Splunkd.service
   ```

   ```text
   enabled
   ```

   I repeated the filesystem ownership assessment.

   ```bash
   sudo find /opt/splunk -xdev ! -user splunk | wc -l
   ```

   The command returned the following result.

   ```text
   0
   ```

   I then confirmed that the Splunk launch configuration contained the dedicated operating system account assignment.

   ```bash
   sudo grep SPLUNK_OS_USER /opt/splunk/etc/splunk-launch.conf
   ```

   ```ini
   SPLUNK_OS_USER=splunk
   ```

   The ownership remediation reduced the number of identified user ownership exceptions from 6,473 to zero.

   ![Native systemd service generation, dedicated service account assignment and corrected filesystem ownership](Step-20/05-systemd-least-privilege-configuration.png)

6. **Started and validated the new systemd service**

   I started Splunk using the newly generated native systemd service.

   ```bash
   sudo systemctl start Splunkd.service
   ```

   I then inspected the service status.

   ```bash
   systemctl status Splunkd.service --no-pager
   ```

   The service returned the following operational information.

   | Service Attribute | Result |
   | --- | --- |
   | Service Name | Splunkd.service |
   | Unit File | /etc/systemd/system/Splunkd.service |
   | Startup Configuration | Enabled |
   | Operational Status | Active (running) |
   | Main Process ID | 2943 |
   | Main Process | splunkd |
   | Control Group | /system.slice/Splunkd.service |
   | Post-Start Command | Successful |

   The process information also confirmed that Splunk had started under systemd management.

   ```text
   splunkd --under-systemd --systemd-delegate=yes
   ```

   During startup, I identified an additional configuration warning.

   ```text
   Invalid key in stanza [settings]
   ```

   The warning did not prevent Splunk from starting successfully.

   I documented the issue for further investigation using the systemd journal and Splunk configuration validation utilities.

   The investigation and remediation are documented in [Error 08 – Invalid Splunk Web Configuration Directive](error-08-invalid-splunk-web-configuration.md).

   ![Successful native systemd service startup and discovery of an invalid Splunk configuration directive](Step-20/06-systemd-service-validation.png)

7. **Verified non-root execution and continued SIEM functionality**

   After the service started successfully, I repeated the process ownership inspection.

   ```bash
   ps -C splunkd -o user,group,pid,comm
   ```

   The command returned the following results.

   ```text
   USER      GROUP     PID    COMMAND
   splunk    splunk    2943   splunkd
   splunk    splunk    3017   splunkd
   splunk    splunk    3189   splunkd
   splunk    splunk    3585   splunkd
   splunk    splunk    3586   splunkd
   ```

   All five observed Splunk daemon processes were now executing under the dedicated `splunk` account and group.

   I also verified that the Splunk command-line interface could be executed using the dedicated service account.

   ```bash
   sudo -u splunk /opt/splunk/bin/splunk status
   ```

   The application reported that the primary daemon and supporting processes were running.

   I then verified that the expected network services remained available.

   ```bash
   sudo ss -lntp | grep -E ':(8000|8089|9997)\b'
   ```

   | Port | Service | Status |
   | --- | --- | --- |
   | TCP 8000 | Splunk Web | Listening |
   | TCP 8089 | Splunk Management API | Listening |
   | TCP 9997 | Splunk Forwarder Receiver | Listening |

   I confirmed that both Windows forwarders had reestablished connections to the Splunk receiver.

   ```bash
   sudo ss -tnp | grep ':9997'
   ```

   | Source System | Source Address | Destination Port | Status |
   | --- | --- | --- | --- |
   | Windows Server | 192.168.100.10 | 9997 | Established |
   | Windows Client | 192.168.100.11 | 9997 | Established |

   Finally, I inspected the operational status of the Splunk KV Store.

   ```bash
   sudo -u splunk /opt/splunk/bin/splunk show kvstore-status --verbose |
   grep -Ei 'status|serverVersion'
   ```

   | KV Store Attribute | Result |
   | --- | --- |
   | Server Version | 7.0.18 |
   | Operational Status | Ready |
   | Backup and Restore Status | Ready |
   | Replication Status | KV Store Captain |

   The KV Store continued to report a healthy operational status following the service account migration.

   The previously identified CLI certificate hostname validation warning remained present.

   These checks confirmed that the primary Splunk services, receiving ports, forwarder connections and KV Store remained operational after removing root privileges from the Splunk daemon.

   ![Non-root Splunk process ownership, active network listeners, Windows forwarder reconnection and KV Store health](Step-20/07-non-root-operational-verification.png)

## Result

I successfully migrated Splunk Enterprise from legacy SysV service management to native systemd management and configured the Splunk daemon to execute under a dedicated non-root service account.

The following table summarizes the configuration changes.

| Security Attribute | Before Remediation | After Remediation |
| --- | --- | --- |
| Service Management | Legacy SysV | Native systemd |
| Service Name | splunk.service | Splunkd.service |
| Startup Configuration | `/etc/init.d/splunk` | `/etc/systemd/system/Splunkd.service` |
| Process User | root | splunk |
| Process Group | root | splunk |
| Root-Owned Splunk Daemons Observed | 5 | 0 |
| Filesystem User Ownership Exceptions | 6,473 | 0 |
| SPLUNK_OS_USER | Unconfigured | splunk |
| Service Restart Policy | No | Always, with exit-status exceptions |
| Automatic Startup | Legacy Configuration | Enabled |

I also completed the following operational validation checks.

| Validation | Result |
| --- | --- |
| Original Configuration Backup | Completed |
| Legacy Boot Configuration Disabled | Passed |
| Filesystem Ownership Correction | Passed |
| Native systemd Unit Creation | Passed |
| Dedicated Service Account Assignment | Passed |
| Automatic Startup Configuration | Enabled |
| Non-Root Daemon Execution | Verified |
| Splunk Web Listener | Operational |
| Management API Listener | Operational |
| Forwarder Receiver Listener | Operational |
| Windows Forwarder Connections | 2 Established |
| KV Store Health | Ready |
| Invalid Web Configuration Directive | Identified |
| CLI Certificate Hostname Validation | Further Review Required |

The service migration reduced the operating system privileges assigned to the Splunk daemon while preserving the observed application functionality.

The generated systemd unit retained a privileged post-start operation for control group ownership management. My non-root execution verification specifically covered the running `splunkd` processes.

Automatic startup following a complete virtual machine reboot and end-to-end event ingestion would be validated during the post-upgrade operational assessment.

## Lesson Learned

I learned that filesystem ownership and application execution privileges must be verified independently.

Although the Splunk installation directory belonged to the dedicated service account, the running daemon processes were executing with root privileges.

Inspecting the process table, startup configuration and effective service definition allowed me to identify the discrepancy and implement a more restrictive execution model.

I also gained practical experience with Linux service management, including legacy SysV initialization scripts, native systemd service units, service account configuration and filesystem ownership remediation.

The migration demonstrated how the principle of least privilege can be applied to security infrastructure. A SIEM platform requires access to its application files, indexed data and configured network services, but its primary daemon did not require continuous root execution in my lab environment.

Another important lesson involved validating application functionality following a security configuration change.

Successfully starting a service was only one part of the verification process. I also needed to confirm process ownership, network listener availability, forwarder connectivity and database health.

This experience reinforced the importance of implementing security controls alongside operational validation to reduce unnecessary privileges while maintaining the availability of critical monitoring infrastructure.

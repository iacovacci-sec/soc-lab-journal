# Step 27 – Post-Upgrade SIEM Validation

## Context (what I was doing)

Following the Splunk Enterprise upgrade, least-privilege implementation, hybrid post-quantum TLS configuration, private PKI deployment, and browser-based cryptographic validation, I performed a final operational assessment of the SIEM environment.

My objective was to verify that the infrastructure and security changes had preserved Windows event collection, indexing, search functionality, service availability, and configuration persistence.

I also established a new Proxmox recovery snapshot to preserve the validated post-upgrade environment.

### Environment

| Component | Configuration |
|---|---|
| Hypervisor | Proxmox VE |
| SIEM Virtual Machine | 104 – Splunk-Server |
| Operating System | Ubuntu Server 22.04.5 LTS |
| Splunk Enterprise | 10.4.7 |
| Bundled OpenSSL | 3.5.9 |
| KV Store | 8.0.37 |
| Service Account | splunk |
| Service Manager | systemd |
| Windows Index | windows |
| Domain Controller | DC1 |
| Windows Client | Windows 10 |
| Domain | soclabs.local |
| Splunk Server | 192.168.100.12 |
| Forwarder Receiving Port | TCP 9997 |
| Hybrid TLS Group | X25519MLKEM768 |

### Related Documentation

- [Step 18 – Pre-Upgrade Disaster Recovery](step-18-pre-upgrade-disaster-recovery.md)
- [Step 19 – Software Integrity Verification](step-19-software-integrity-verification.md)
- [Step 20 – Splunk Least Privilege and systemd](step-20-splunk-least-privilege-systemd.md)
- [Step 21 – Splunk Enterprise Upgrade](step-21-splunk-enterprise-upgrade.md)
- [Step 22 – Post-Quantum Compatibility Assessment](step-22-post-quantum-compatibility-assessment.md)
- [Step 23 – Implementing Hybrid Post-Quantum TLS](step-23-hybrid-post-quantum-tls.md)
- [Step 24 – Private PKI Deployment](step-24-private-pki-deployment.md)
- [Step 25 – Deploying Custom TLS Certificates](step-25-splunk-custom-tls-certificates.md)
- [Step 26 – Post-Quantum Browser Validation](step-26-post-quantum-browser-validation.md)

## Actions Taken

1. **Reviewed the pre-upgrade event ingestion baseline.**

   Before performing the upgrade, I established an event ingestion baseline using Splunk Search Processing Language (SPL).

   I searched across accessible indexes and grouped events by hostname and source type.

   ```spl
   index=*
   | stats count latest(_time) AS last_event BY host sourcetype
   | convert ctime(last_event)
   | sort - count
   ```

   Time range: Last 15 minutes

   The search returned 466 events across five active host and source-type combinations.

   | Host | Source Type | Events |
   |---|---|---:|
   | DC1 | WinEventLog:Security | 192 |
   | Windows 10 Client | WinEventLog:Security | 135 |
   | Windows 10 Client | WinEventLog:Application | 90 |
   | DC1 | WinEventLog:System | 48 |
   | Windows 10 Client | WinEventLog:System | 1 |
   | **Total** | | **466** |

   This established a reference point for comparing Windows event collection following the infrastructure changes.

   The DC1 Application log contained no matching events during this particular search window.

   ![Pre-upgrade Windows event ingestion baseline](Step-27/01-pre-upgrade-ingestion-baseline.png)

2. **Verified Windows forwarder connectivity.**

   Following the upgrade and certificate deployment, I inspected established TCP connections on the Splunk receiving port.

   ```bash
   sudo ss -tnp | grep ':9997'
   ```

   Both Windows systems maintained established connections to the Splunk server.

   | Source | Source IP | Destination | Status |
   |---|---|---|---|
   | Windows Server – DC1 | 192.168.100.10 | 192.168.100.12:9997 | Established |
   | Windows 10 Client | 192.168.100.11 | 192.168.100.12:9997 | Established |

   These results confirmed network connectivity between both forwarders and the Splunk receiver.

   I proceeded with application-level validation to determine whether the received events were being indexed and made searchable.

   ![Established Windows forwarder connections](Step-27/02-windows-forwarder-connectivity.png)

3. **Validated recent event ingestion using index timestamps.**

   I executed an SPL search against the dedicated Windows index to identify recently indexed events and determine the number of active sources associated with each host.

   ```spl
   index=windows _index_earliest=-10m
   | stats count AS Events
       dc(source) AS Sources
       max(_indextime) AS Last_Indexed
       by host
   | convert ctime(Last_Indexed)
   ```

   I used `_index_earliest` to restrict results according to when Splunk indexed the events, alongside the selected event-time range.

   This allowed me to distinguish recent indexing activity from the original Windows event timestamps.

   The search returned 237 events.

   | Host | Events | Active Sources | Last Indexed |
   |---|---:|---:|---|
   | DC1 | 166 | 2 | 12:35:29 |
   | Windows 10 Client | 71 | 3 | 12:34:34 |
   | **Total** | **237** | **5** | |

   Both Windows hosts were actively contributing searchable events following the upgrade.

   ![Post-upgrade Windows event ingestion statistics](Step-27/03-post-upgrade-event-ingestion.png)

4. **Investigated individual Windows event sources.**

   I performed a more granular search to identify the specific Windows Event Log channels contributing to the Windows index.

   ```spl
   index=windows _index_earliest=-10m
   | stats count AS Events
       max(_indextime) AS Last_Indexed
       by host source
   | convert ctime(Last_Indexed)
   | sort host source
   ```

   I selected the All time search range while retaining the index-time restriction.

   The following results were returned.

   | Host | Event Source | Events | Last Indexed |
   |---|---|---:|---|
   | DC1 | WinEventLog:Security | 139 | 12:36:00 |
   | DC1 | WinEventLog:System | 27 | 12:35:59 |
   | Windows 10 Client | WinEventLog:Application | 2 | 12:32:43 |
   | Windows 10 Client | WinEventLog:Security | 67 | 12:34:34 |
   | Windows 10 Client | WinEventLog:System | 2 | 12:29:41 |
   | **Total** | | **237** | |

   Five of the six expected host and event-source combinations appeared during the search window.

   The missing combination was:

   ```text
   Host: DC1
   Source: WinEventLog:Application
   ```

   The same source had also been absent from the pre-upgrade search window.

   I needed to determine whether the domain controller's Application log was experiencing a collection failure or simply had no recent events.

   ![Individual Windows event source validation](Step-27/04-windows-log-source-validation.png)

5. **Performed controlled Windows Application event validation.**

   To investigate the missing event source, I generated a controlled Application log event on the Windows domain controller containing a unique validation message.

   ```text
   Post-PQC upgrade Splunk ingestion validation 2027-01-01
   ```

   I searched for the event using its hostname, source, and message.

   ```spl
   index=windows host=DC1 source="WinEventLog:Application"
   "Post-PQC upgrade Splunk ingestion validation"
   | table _time host source EventCode Message
   ```

   The search returned one matching event.

   | Field | Value |
   |---|---|
   | Date | January 1, 2027 |
   | Event Time | 12:39:09.177 |
   | Host | DC1 |
   | Source | WinEventLog:Application |
   | Event Code | 100 |
   | Message | Post-PQC upgrade Splunk ingestion validation 2027-01-01 |

   The controlled event confirmed that the domain controller's Application log was being collected, forwarded, indexed, and made searchable.

   This completed validation of all six expected Windows host and event-source combinations across the searches.

   ![Controlled Windows Application event successfully indexed by Splunk](Step-27/05-controlled-event-validation.png)

## Windows Event Collection Results

The combined search results established the following collection status.

| Windows Event Channel | Domain Controller | Windows 10 Client |
|---|---|---|
| Security | Verified | Verified |
| System | Verified | Verified |
| Application | Verified through controlled event | Verified |

| Collection Metric | Result |
|---|---|
| Expected Windows hosts | 2 |
| Verified Windows hosts | 2 |
| Expected host and event-source combinations | 6 |
| Initially observed combinations | 5 |
| Additional controlled validation | 1 |
| Total verified combinations | 6 |
| Collection coverage | 100% of expected combinations |

The controlled event demonstrated the importance of testing inactive log sources before diagnosing a collection failure.

The pre-upgrade and post-upgrade event totals were collected during different search windows and under different search conditions. I used these results to verify collection functionality without treating the event counts as a direct performance comparison.

## Recovery Baseline

6. **Created a post-upgrade Proxmox recovery snapshot.**

   After validating Windows event ingestion and the upgraded security configuration, I created a new snapshot of the Splunk virtual machine.

   ```text
   VM ID: 104
   Snapshot Name: post_pqc_upgrade
   Date: January 1, 2027
   Time: 12:42:59
   ```

   Snapshot description:

   ```text
   January 1 2027 – Splunk 10.4.7, OpenSSL 3.5.9,
   TLS 1.3 hybrid X25519MLKEM768 verified in Brave,
   private SOC Lab CA, custom HTTPS certificate,
   non-root systemd service, KV Store 8.0.37,
   all six Windows log sources verified.
   ```

   The new snapshot preserved the upgraded environment alongside the existing recovery points.

   | Snapshot | Date | Purpose |
   |---|---|---|
   | baseline_pre_log_ingestion | December 29, 2026 | Initial Splunk infrastructure |
   | baseline_post_log_ingestion | December 29, 2026 | Windows event collection baseline |
   | pre_pqc_upgrade | January 1, 2027 | Pre-upgrade rollback point |
   | post_pqc_upgrade | January 1, 2027 | Validated post-upgrade environment |

   I reviewed the available Proxmox storage following snapshot creation.

   | Storage | Type | Utilization | Status |
   |---|---|---:|---|
   | local | Directory | 45.64% | Active |
   | local-lvm | LVM-Thin | 8.91% | Active |

   Proxmox reported warnings concerning thin-provisioned storage and disabled automatic thin-pool expansion.

   The snapshot was successfully created. I documented the warnings as outstanding storage management considerations.

   The snapshot provided a local rollback point. The independently verified pre-upgrade VM backup remained a separate disaster recovery artifact.

   ![Post-upgrade Proxmox recovery snapshot and storage validation](Step-27/06-post-upgrade-recovery-snapshot.png)

7. **Started the Splunk virtual machine.**

   I started the Splunk virtual machine from the Proxmox host to validate service and configuration persistence following a fresh boot.

   ```bash
   qm start 104
   qm status 104
   ```

   ```text
   status: running
   ```

   I then reconnected to the Ubuntu server to perform post-boot validation.

   ![Splunk virtual machine startup confirmation](Step-27/07-virtual-machine-startup.png)

## Post-Reboot Validation

8. **Verified automatic service startup.**

   I confirmed that the upgraded Splunk service was enabled and active following the virtual machine startup.

   ```bash
   systemctl is-enabled Splunkd.service
   systemctl is-active Splunkd.service
   ```

   ```text
   enabled
   active
   ```

   This confirmed that the native systemd service configuration persisted across the boot cycle.

9. **Verified least-privilege process ownership.**

   I inspected the running Splunk daemon processes.

   ```bash
   ps -C splunkd -o user,group,pid,comm
   ```

   ```text
   USER     GROUP     PID COMMAND
   splunk   splunk    732 splunkd
   splunk   splunk    999 splunkd
   splunk   splunk   1239 splunkd
   splunk   splunk   1636 splunkd
   splunk   splunk   1637 splunkd
   ```

   All observed Splunk daemon processes were running under the dedicated non-root service account.

   This confirmed that the least-privilege configuration survived both the software upgrade and the virtual machine restart.

10. **Verified the installed Splunk version and KV Store health.**

    I checked the installed Splunk version.

    ```bash
    sudo -u splunk /opt/splunk/bin/splunk version
    ```

    ```text
    Splunk 10.4.7 (build 9ef1278f727f)
    ```

    I then inspected the KV Store.

    ```bash
    sudo -u splunk /opt/splunk/bin/splunk \
    show kvstore-status --verbose |
    grep -Ei 'status|serverVersion|versionUpgradeInProgress'
    ```

    | Parameter | Value |
    |---|---|
    | backupRestoreStatus | Ready |
    | migrationStatus | NotStarted |
    | replicationStatus | KV store captain |
    | status | ready |
    | versionUpgradeInProgress | 0 |
    | serverVersion | 8.0.37 |

    The KV Store reported a ready state with no version upgrade in progress.

11. **Verified listening ports and forwarder reconnection.**

    I inspected the listening network services.

    ```bash
    sudo ss -lntp | grep -E ':(8000|8089|9997)\b'
    ```

    | Port | Service | Status |
    |---|---|---|
    | TCP 8000 | Splunk Web | Listening |
    | TCP 8089 | Splunk Management | Listening |
    | TCP 9997 | Splunk Forwarder Receiver | Listening |

    I then checked established Windows forwarder connections.

    ```bash
    sudo ss -tnp | grep ':9997'
    ```

    | Source IP | Destination | Status |
    |---|---|---|
    | 192.168.100.10 | 192.168.100.12:9997 | Established |
    | 192.168.100.11 | 192.168.100.12:9997 | Established |

    Both Windows forwarders successfully reconnected following the virtual machine startup.

12. **Validated Splunk configuration integrity.**

    I performed a final configuration validation using Splunk's `btool` utility.

    ```bash
    sudo -u splunk /opt/splunk/bin/splunk btool check
    ```

    The command returned no configuration errors.

13. **Verified authenticated hybrid post-quantum TLS persistence.**

    I repeated the authenticated TLS handshake test following the virtual machine restart.

    ```bash
    sudo -u splunk /opt/splunk/bin/splunk cmd openssl s_client \
    -connect 127.0.0.1:8000 \
    -servername splunk-server \
    -CAfile /opt/splunk/etc/auth/soc-lab/soc-lab-ca.crt \
    -verify_return_error \
    -verify_ip 127.0.0.1 \
    -tls1_3 \
    -groups X25519MLKEM768 \
    -brief </dev/null
    ```

    The connection completed successfully.

    ```text
    CONNECTION ESTABLISHED
    Protocol version: TLSv1.3
    Ciphersuite: TLS_AES_256_GCM_SHA384
    Peer certificate: O=Iacovacci SOC Lab, CN=splunk-server
    Hash used: SHA256
    Signature type: rsa_pss_rsae_sha256
    Verification: OK
    Negotiated TLS1.3 group: X25519MLKEM768
    DONE
    ```

    This confirmed that the custom TLS certificate, private CA validation, and hybrid post-quantum key exchange configuration persisted across the boot cycle.

    ![Post-reboot service, least-privilege, KV Store, forwarder and hybrid TLS validation](Step-27/08-post-reboot-security-validation.png)

## Final Infrastructure Comparison

| Component | Original Environment | Upgraded Environment |
|---|---|---|
| Splunk Enterprise | 10.0.0 | 10.4.7 |
| KV Store | 7.0.18 | 8.0.37 |
| Python Runtime | 3.9 | 3.13 |
| Service Management | Legacy SysV init | Native systemd |
| Service Execution | root | splunk |
| Negotiated TLS Version | TLS 1.2 | TLS 1.3 |
| Key Exchange | Classical ECDHE | X25519MLKEM768 |
| Post-Quantum Key Encapsulation | None | ML-KEM-768 |
| Certificate Authority | SplunkCommonCA | Iacovacci SOC Lab Root CA |
| Certificate Management | Vendor-provided | Private PKI |
| Browser Hybrid TLS Validation | Unconfirmed | Verified |
| Windows Forwarders | 2 | 2 |
| Expected Windows Event Sources | 6 | 6 |
| Recovery Snapshot | pre_pqc_upgrade | post_pqc_upgrade |

## Final Validation Checklist

### SIEM Functionality

- [x] Both Windows forwarders connected.
- [x] Windows events successfully indexed.
- [x] SPL searches returned expected results.
- [x] Domain controller Security logs verified.
- [x] Domain controller System logs verified.
- [x] Domain controller Application logs verified.
- [x] Windows client Security logs verified.
- [x] Windows client System logs verified.
- [x] Windows client Application logs verified.
- [x] Controlled event successfully retrieved.

### System Hardening

- [x] Native systemd service enabled.
- [x] Automatic service startup verified.
- [x] Splunk daemon running under a non-root account.
- [x] Splunk configuration validation completed without errors.
- [x] KV Store operational.
- [x] Required network services listening.

### Cryptographic Security

- [x] Custom TLS server certificate deployed.
- [x] Private Root CA established.
- [x] Certificate chain validation successful using the private CA.
- [x] Loopback IP identity validation successful.
- [x] TLS 1.3 negotiation verified.
- [x] X25519MLKEM768 negotiation verified.
- [x] Browser-level hybrid key exchange verified.
- [x] Authenticated hybrid TLS persisted following reboot.

### Disaster Recovery

- [x] Pre-upgrade KV Store backup created.
- [x] Pre-upgrade VM backup integrity verified.
- [x] Pre-upgrade recovery snapshot retained.
- [x] Post-upgrade recovery snapshot created.
- [x] Post-upgrade virtual machine startup verified.
- [x] Post-reboot forwarder connectivity verified.

## Outstanding Findings and Validation Limitations

### Certificate Hostname Validation

The Splunk CLI continued to display the following warning during KV Store status checks.

```text
WARNING: Server Certificate Hostname Validation is disabled.
Please see server.conf/[sslConfig]/cliVerifyServerName for details.
```

The custom Splunk Web certificate successfully passed explicit TLS certificate verification.

Splunk CLI hostname validation remained a separate configuration issue requiring further investigation.

### Thin-Provisioned Storage

Proxmox reported that the combined logical allocation of thin-provisioned volumes exceeded the physical storage capacity of the underlying pool.

Actual local-lvm utilization remained at 8.91% following snapshot creation.

I documented the need to monitor physical storage consumption and review thin-pool expansion protection.

### Recovery Testing

The post-upgrade snapshot established a new recovery point.

A complete restoration exercise and independent post-upgrade VM backup remained outside the scope of this validation.

### Post-Reboot Event Ingestion

All six Windows host and event-source combinations were verified before creating the recovery snapshot.

Following the virtual machine restart, both Windows forwarders reconnected successfully. A separate post-reboot SPL ingestion test was not recorded.

### Post-Quantum Migration Scope

Hybrid post-quantum key exchange was validated for the Splunk Web HTTPS interface.

The following components remained outside the verified post-quantum deployment scope.

- Splunk forwarder transport encryption.
- Splunk management interface encryption.
- SSH and Tailscale cryptographic negotiation.
- Post-quantum digital signatures.
- Post-quantum certificate authority algorithms.

## Result

Successfully completed the post-upgrade operational validation of the Splunk SIEM environment.

The upgraded deployment preserved Windows event collection, search functionality, least-privilege execution, KV Store availability, and hybrid post-quantum TLS functionality.

| Final Validation Metric | Result |
|---|---|
| Windows Hosts Verified | 2/2 |
| Windows Event Source Combinations Verified | 6/6 |
| Controlled Event Validation | Passed |
| Splunk Enterprise Upgrade | Passed |
| Automatic Service Startup | Passed |
| Non-Root Process Execution | Passed |
| KV Store Health | Passed |
| Configuration Validation | Passed |
| Forwarder Reconnection | Passed |
| Private CA Certificate Verification | Passed |
| Hybrid Post-Quantum TLS | Passed |
| Post-Reboot Cryptographic Validation | Passed |
| Post-Upgrade Recovery Snapshot | Created |

The `post_pqc_upgrade` snapshot established a new operational baseline for future SOC engineering, detection development, and incident response exercises.

## Lesson Learned

Completing a security infrastructure upgrade requires validating the operational functions that the infrastructure exists to support.

I learned to approach SIEM validation through multiple independent checks, including network connectivity, indexing timestamps, individual event sources, controlled event generation, process ownership, configuration integrity, and cryptographic negotiation.

Investigating the missing domain controller Application log was particularly valuable. The absence of recent events initially created uncertainty about collection functionality. Generating and retrieving a controlled event allowed me to verify the complete ingestion path.

I also learned the importance of distinguishing event creation time from indexing time when investigating telemetry availability.

Finally, validating the environment following a virtual machine restart demonstrated that the implemented security configurations persisted beyond the original administrative session.

This project combined defensive security engineering, Linux administration, SIEM operations, public key infrastructure, cryptographic modernization, and disaster recovery within a single controlled SOC lab environment.

# Step 18 – Implementing a Pre-Upgrade Disaster Recovery Strategy

## Context (what I was doing)

Following my Splunk Enterprise upgrade compatibility assessment, I began preparing a disaster recovery strategy before upgrading Splunk Enterprise from version 10.0.0 to 10.4.7.

Splunk serves as the central Security Information and Event Management (SIEM) platform within my SOC lab. An unsuccessful upgrade could potentially interrupt security monitoring, damage existing configurations, affect database functionality or result in the loss of indexed security events.

I wanted to establish multiple recovery options that would allow me to return the environment to its previous operational state if the upgrade introduced unexpected problems.

My recovery strategy focused on three components.

| Recovery Method | Purpose |
| --- | --- |
| Splunk KV Store Backup | Preserve application-specific database information |
| Proxmox Virtual Machine Snapshot | Provide a rollback point before the upgrade |
| Full Virtual Machine Backup | Preserve the virtual machine in a separate backup archive |

I also wanted to verify the integrity of the resulting backup files before proceeding with any software or security configuration changes.

## Actions Taken

1. **Created a Splunk KV Store backup**

   I began by creating an application-level backup of the existing Splunk KV Store.

   The KV Store was running version 7.0.18 and had previously reported a healthy operational status during Step 17.

   I created a dedicated backup archive using the Splunk command-line interface.

   ```bash
   sudo /opt/splunk/bin/splunk backup kvstore \
   -archiveName pre_pqc_upgrade_20270101
   ```

   I then verified that the backup archive had been created.

   ```bash
   sudo ls -lh /opt/splunk/var/lib/splunk/kvstorebackup/
   ```

   The following archive was present.

   ```text
   pre_pqc_upgrade_20270101.tar.gz
   ```

   I inspected the KV Store operational status following the backup.

   ```bash
   sudo /opt/splunk/bin/splunk show kvstore-status --verbose |
   grep -Ei 'backupRestoreStatus|status'
   ```

   The backup and database status returned the following results.

   | Attribute | Result |
   | --- | --- |
   | Backup Archive | pre_pqc_upgrade_20270101.tar.gz |
   | Archive Size | 18 KiB |
   | Archive Format | TAR/GZIP |
   | Backup and Restore Status | Ready |
   | KV Store Status | Ready |
   | Replication Status | KV Store Captain |

   The archive was successfully created and the KV Store continued to report a ready status.

   The previously identified certificate hostname validation warning remained present and was documented for separate remediation.

   ![Splunk KV Store backup creation, archive verification and database health](Step-18/01-kvstore-backup.png)

2. **Verified the integrity of the KV Store backup**

   After confirming that the archive existed, I tested the integrity of its compressed data using the GZIP utility.

   ```bash
   sudo gzip -t \
   /opt/splunk/var/lib/splunk/kvstorebackup/pre_pqc_upgrade_20270101.tar.gz \
   && echo "BACKUP INTEGRITY PASSED"
   ```

   The integrity test returned the following result.

   ```text
   BACKUP INTEGRITY PASSED
   ```

   The `gzip -t` command completed successfully without reporting compression errors.

   The use of `&&` ensured that the confirmation message was displayed only after the integrity test returned a successful exit status.

   This established that the compressed archive passed its GZIP integrity check. A complete KV Store restoration test would still be required to verify application-level recovery.

   ![Successful GZIP integrity test of the Splunk KV Store backup](Step-18/02-kvstore-integrity-verification.png)

3. **Created a pre-upgrade virtual machine snapshot**

   After completing the application-level backup, I returned to the Proxmox host and initiated a shutdown of the Splunk virtual machine.

   ```bash
   qm shutdown 104 --timeout 120

   qm status 104
   ```

   Proxmox reported the following QEMU Guest Agent warning.

   ```text
   QEMU Guest Agent is not running - VM 104 qga command
   'guest-ping' failed - got timeout
   ```

   I independently verified the virtual machine status before proceeding.

   ```text
   status: stopped
   ```

   With the virtual machine stopped, I created a dedicated recovery snapshot.

   ```bash
   qm snapshot 104 pre_pqc_upgrade \
   --description "January 1 2027 - Splunk 10.0.0 before PQC upgrade. Windows log ingestion verified. KV Store 7.0.18 backed up. TLS 1.2 baseline."
   ```

   I verified the snapshot creation using the following command.

   ```bash
   qm listsnapshot 104
   ```

   The virtual machine now contained three documented recovery points.

   | Snapshot | Purpose |
   | --- | --- |
   | `baseline_pre_log_ingestion` | Recovery point before Windows log ingestion |
   | `baseline_post_log_ingestion` | Recovery point following successful Windows log ingestion |
   | `pre_pqc_upgrade` | Recovery point before the Splunk upgrade and PQC implementation |

   During snapshot creation, Proxmox also generated warnings regarding LVM thin provisioning.

   ```text
   WARNING: You have not turned on protection against
   thin pools running out of space.
   ```

   ```text
   WARNING: Sum of all thin volume sizes exceeds the
   size of thin pool pve/data and the size of whole
   volume group.
   ```

   The snapshot was successfully created despite these warnings.

   I documented the storage overprovisioning concern and proceeded to inspect actual storage utilization before creating the full virtual machine backup.

   ![Proxmox virtual machine shutdown, pre-upgrade snapshot creation and thin provisioning warnings](Step-18/03-pre-upgrade-snapshot.png)

4. **Assessed available backup storage and LVM utilization**

   Before creating a full virtual machine backup, I reviewed the available storage capacity on the Proxmox host.

   I wanted to determine whether the local backup destination had sufficient available space and investigate the thin provisioning warnings generated during snapshot creation.

   ```bash
   df -h /var/lib/vz

   pvesm status

   lvs -o lv_name,lv_size,data_percent,metadata_percent pve/data

   vgs
   ```

   I recorded the following filesystem information.

   | Local Backup Storage | Value |
   | --- | --- |
   | Filesystem | /dev/mapper/pve-root |
   | Total Capacity | 94 GiB |
   | Used Storage | 36 GiB |
   | Available Storage | 54 GiB |
   | Filesystem Utilization | 40% |

   I also inspected the LVM thin pool.

   | LVM Attribute | Value |
   | --- | --- |
   | Thin Pool | pve/data |
   | Thin Pool Capacity | Approximately 816.21 GiB |
   | Data Utilization | 7.76% |
   | Metadata Utilization | 0.55% |
   | Unallocated Volume Group Space | 16 GiB |

   Although the combined provisioned capacity of the thin volumes exceeded the physical capacity of the storage pool, actual data utilization remained at 7.76%.

   This explained why the storage warning appeared despite the low current utilization.

   I also identified an important distinction between the storage used by the virtual machine and the storage available for local backup archives.

   The virtual machine had a provisioned disk capacity of 100 GiB, while the local backup destination had approximately 54 GiB available.

   I therefore decided to measure the compressed backup size before saving an archive to disk.

   ![Proxmox filesystem capacity, storage backend utilization and LVM thin pool assessment](Step-18/04-storage-capacity-assessment.png)

5. **Estimated the compressed virtual machine backup size**

   I used the Proxmox `vzdump` utility with Zstandard compression to measure the expected backup archive size.

   Instead of writing the archive directly to the local filesystem, I streamed the compressed backup to standard output and counted the resulting bytes.

   ```bash
   (
   set -o pipefail

   vzdump 104 --mode stop --stdout --compress zstd |
   wc -c |
   numfmt --to=iec-i --suffix=B
   )
   ```

   The pipeline performed the following operations.

   | Command | Purpose |
   | --- | --- |
   | `set -o pipefail` | Report failures within the command pipeline |
   | `vzdump 104` | Process the Splunk virtual machine backup |
   | `--mode stop` | Perform a stopped-state backup |
   | `--stdout` | Stream archive data to standard output |
   | `--compress zstd` | Apply Zstandard compression |
   | `wc -c` | Count the compressed archive bytes |
   | `numfmt` | Display the resulting size in a readable format |

   The operation returned the following results.

   | Backup Measurement | Result |
   | --- | --- |
   | Provisioned Virtual Disk | 100 GiB |
   | Zero Data | 85.47 GiB |
   | Zero Data Percentage | 85% |
   | Measured Compressed Size | 6.3 GiB |
   | Job Duration | 57 seconds |
   | Job Status | Successful |

   The measured compressed archive size was significantly smaller than the provisioned virtual disk capacity.

   With approximately 54 GiB of available local storage, I determined that the backup destination had sufficient capacity for the measured archive.

   This operation measured the compressed backup stream without retaining a recoverable archive.

   ![Compressed virtual machine backup size measurement using vzdump and Zstandard compression](Step-18/05-backup-size-estimation.png)

6. **Created a full virtual machine backup**

   After verifying the expected storage requirements, I created a complete backup archive of the Splunk virtual machine using Proxmox.

   ```bash
   vzdump 104 --mode stop --compress zstd --storage local
   ```

   The backup included the virtual machine's 100 GiB VirtIO disk and was saved to the local Proxmox backup directory.

   Proxmox reported the following results.

   | Backup Attribute | Result |
   | --- | --- |
   | Virtual Machine ID | 104 |
   | Virtual Machine Name | Splunk-Server |
   | Backup Mode | Stop |
   | Virtual Disk | 100 GiB |
   | Compression Algorithm | Zstandard |
   | Archive Format | VMA.ZST |
   | Reported Archive Size | 6.21 GB |
   | Backup Duration | 59 seconds |
   | Backup Status | Successful |

   The following backup archive was created.

   ```text
   /var/lib/vz/dump/vzdump-qemu-104-2027_01_01-11_15_40.vma.zst
   ```

   I then verified that the archive existed, reviewed the remaining storage capacity and confirmed that the virtual machine remained stopped.

   ```bash
   ls -lh /var/lib/vz/dump/*104*

   df -h /var/lib/vz

   qm status 104
   ```

   | Verification | Result |
   | --- | --- |
   | Backup Archive Present | Yes |
   | Archive Size Displayed by `ls` | 6.3G |
   | Remaining Filesystem Capacity | 48 GiB |
   | Filesystem Utilization | 47% |
   | Virtual Machine Status | Stopped |

   The backup log also confirmed that existing snapshots were excluded from the backup archive.

   The resulting archive captured the current virtual machine state while the existing recovery snapshots remained on the original storage backend.

   ![Successful full Proxmox virtual machine backup with Zstandard compression and archive verification](Step-18/06-full-vm-backup.png)

7. **Verified backup integrity and generated a SHA-256 checksum**

   After creating the full virtual machine backup, I performed additional integrity checks against the resulting archive.

   I wanted to verify the compressed data, validate the underlying Proxmox Virtual Machine Archive (VMA) and generate a cryptographic checksum for future integrity comparisons.

   I used the following Bash commands.

   ```bash
   (
   set -e
   set -o pipefail

   BACKUP="/var/lib/vz/dump/vzdump-qemu-104-2027_01_01-11_15_40.vma.zst"

   echo "===== ZSTD INTEGRITY CHECK ====="

   zstd -t "$BACKUP"

   echo "===== VMA INTEGRITY CHECK ====="

   zstd -dc "$BACKUP" | vma verify -

   echo "===== SHA256 CHECKSUM ====="

   sha256sum "$BACKUP" | tee "$BACKUP.sha256"

   echo "===== ALL BACKUP CHECKS PASSED ====="
   )
   ```

   The script performed three separate operations.

   **Zstandard integrity verification**

   ```bash
   zstd -t "$BACKUP"
   ```

   I tested the compressed archive for decompression errors and data corruption detectable by Zstandard.

   **Virtual Machine Archive verification**

   ```bash
   zstd -dc "$BACKUP" | vma verify -
   ```

   I decompressed the archive into the Proxmox VMA verification utility to validate the underlying backup archive.

   This allowed me to verify the VMA data without permanently extracting the archive onto the local filesystem.

   **SHA-256 checksum generation**

   ```bash
   sha256sum "$BACKUP" | tee "$BACKUP.sha256"
   ```

   I generated a SHA-256 checksum and saved it alongside the backup archive.

   The checksum provided an integrity reference that could be used to detect subsequent changes to the backup file.

   The resulting checksum file was saved as follows.

   ```text
   vzdump-qemu-104-2027_01_01-11_15_40.vma.zst.sha256
   ```

   I incorporated `set -e` and `set -o pipefail` into the script so that a failed verification command or pipeline would prevent the final success message from being displayed.

   The script completed with the following confirmation.

   ```text
   ===== ALL BACKUP CHECKS PASSED =====
   ```

   | Integrity Assessment | Result |
   | --- | --- |
   | Zstandard Integrity Test | Passed |
   | VMA Archive Verification | Passed |
   | SHA-256 Checksum Generation | Successful |
   | Checksum File Creation | Successful |

   ![Successful Zstandard integrity testing, VMA archive verification and SHA-256 checksum generation](Step-18/07-backup-integrity-verification.png)

## Result

I established three recovery options before performing the Splunk Enterprise upgrade.

| Recovery Component | Status |
| --- | --- |
| Splunk KV Store Backup | Created |
| KV Store GZIP Integrity Test | Passed |
| Pre-Upgrade VM Snapshot | Created |
| Snapshot Verification | Passed |
| Storage Capacity Assessment | Completed |
| Compressed Backup Size Measurement | Completed |
| Full Virtual Machine Backup | Created |
| Zstandard Integrity Verification | Passed |
| VMA Archive Verification | Passed |
| SHA-256 Checksum | Generated |
| Full Restoration Test | Pending |
| Off-Host Backup | Pending |

The following recovery artifacts were available before proceeding with the upgrade.

| Artifact | Identifier |
| --- | --- |
| KV Store Backup | `pre_pqc_upgrade_20270101.tar.gz` |
| Proxmox Snapshot | `pre_pqc_upgrade` |
| Virtual Machine Backup | `vzdump-qemu-104-2027_01_01-11_15_40.vma.zst` |
| Integrity Reference | `vzdump-qemu-104-2027_01_01-11_15_40.vma.zst.sha256` |

The recovery baseline preserved the existing Splunk environment before the following planned changes.

- Splunk Enterprise software upgrade
- KV Store version upgrade
- Service account privilege remediation
- Native systemd service implementation
- TLS configuration changes
- Hybrid post-quantum cryptographic implementation
- Custom certificate deployment

The completed integrity checks provided evidence that the backup archives were readable and passed the available verification utilities.

However, the backup archive remained on the same physical Proxmox host as the original virtual machine. A physical storage failure could affect both the production lab environment and its local recovery artifacts.

An independent off-host backup and a controlled restoration exercise remained outstanding.

## Lesson Learned

I learned that disaster recovery planning should be incorporated into infrastructure changes before software upgrades or security modifications are performed.

Creating multiple recovery options allowed me to prepare for different failure scenarios, including application database problems, unsuccessful software upgrades and virtual machine configuration issues.

I also learned the importance of understanding the difference between provisioned storage capacity, actual storage utilization and compressed backup size.

Although the Splunk virtual machine had a provisioned disk capacity of 100 GiB, the resulting compressed backup required approximately 6.3 GiB of storage.

The LVM thin provisioning warnings also demonstrated why storage monitoring must account for both current utilization and potential future allocation.

Another important lesson involved the distinction between backup integrity and recoverability.

A successful backup operation, compression integrity test and archive verification provide evidence that the backup file is structurally intact. A controlled restoration exercise is still necessary to demonstrate that the operating system, Splunk services, indexed data and application databases can be successfully recovered.

Finally, I identified the limitations of storing recovery artifacts on the same physical infrastructure as the original system.

Future improvements to my disaster recovery strategy would include independent off-host storage, protected checksum records, scheduled backup verification and documented restoration exercises.

# Step 15 – Establishing a Post-Ingestion Lab Baseline and Recovery Snapshots

## Context (what I was doing)

After I verified Windows event collection in [Step 13](Step-13.md) and corrected the clock skew in [Step 14](Step-14.md), I wanted a way to return to that working configuration before starting detection exercises. My existing snapshots predated log ingestion. I kept those snapshots, created a second set for the three VMs involved in logging, and saved the Proxmox settings those VMs depended on.

## Actions Taken

1. **Saved the Proxmox host configuration and checked storage**
    - I created `/root/soclab-baseline/` on Proxmox and copied the Chrony configuration, network interfaces file, host and cluster firewall rules, and both nftables files into it.
    - I saved the output of `systemctl cat lab-firewall.service` as `lab-firewall.service.txt` and used `ls -lah` to verify the directory contents.
    - I ran `pvesm status` and `lvs` to check storage and identify the existing `baseline_pre_log_ingestion` snapshots. Before I created the new snapshots, the `pve/data` thin pool showed 7.29% data usage and 0.49% metadata usage.\
      ![Proxmox configuration copies, existing snapshots, and initial storage usage](Step-15/01-proxmox-configuration-backup.png)

2. **Confirmed that all five VMs were stopped**
    - I ran `qm list` and checked the status of each VM. All five showed `stopped`. I selected DC1, the Windows 10 client, and the Splunk server for the new baseline because those three machines made up the logging environment I had just verified.\
      ![Proxmox listing all five virtual machines as stopped](Step-15/02-virtual-machine-shutdown-verification.png)

3. **Created and verified the post-ingestion snapshots**
    - I ran `qm snapshot` for VMs 101, 102, and 104 using the same name, `baseline_post_log_ingestion`. I added a description to each snapshot so I could tell which services and settings I had verified on that machine.
    - During the Splunk snapshot, LVM warned that the combined virtual volume sizes exceeded the thin pool capacity plus the remaining free space in the volume group. It also warned that automatic extension was not enabled.
    - I ran `qm listsnapshot` for each VM. All three listings showed the original pre-ingestion snapshot, the new post-ingestion snapshot, and the current state.\
      ![Snapshot creation commands, LVM warnings, and both baseline snapshots for each VM](Step-15/03-post-ingestion-snapshots.png)

4. **Checked actual thin pool usage after the warning**
    - I ran `lvs -o lv_name,lv_size,data_percent,metadata_percent pve/data` to compare the pool’s current usage with my earlier reading. Data usage was still 7.29% and metadata usage was still 0.49% at the displayed precision.
    - The warning concerned how much space the virtual disks could consume as they grew. The low usage figures showed that the pool had room at the time of the check. The risk of running out of space remained.\
      ![Post-snapshot LVM report showing 7.29 percent data usage and 0.49 percent metadata usage](Step-15/04-storage-utilization-verification.png)

## Result

I verified that each of the three VMs had two snapshot points. The earlier baseline preserved the state before log ingestion. The new baseline captured the following configuration.

| VM ID | Machine | Configuration recorded in the new snapshot description |
| --- | --- | --- |
| 101 | Win-Server-AD (DC1) | Active Directory, DNS, Splunk Universal Forwarder, centralized logging, and time synchronization |
| 102 | Win10-Client | Domain membership, Splunk Universal Forwarder, Security, System, and Application log collection, and time synchronization |
| 104 | Splunk-Server | Splunk Free, the `windows` index, six host and log channel combinations, restricted UFW rules, and synchronized time with JST display |

I verified the snapshot listings and the local configuration copies. I did not test a restore or create an independent off-host backup in this step.

## Lesson Learned

A VM snapshot only covered part of the environment I wanted to recover. DC1 and Splunk relied on Chrony and firewall rules on the Proxmox host. Saving those settings separately gave me a reference for rebuilding the host side of the lab if the rules or time service changed.

The LVM warning also showed me why I needed to check both provisioned capacity and actual usage. As the VMs write new data and the snapshots retain older blocks, the thin pool can fill up. I need to monitor both data and metadata usage while I keep these recovery points.

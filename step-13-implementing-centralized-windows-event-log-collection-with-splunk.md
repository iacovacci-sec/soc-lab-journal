# Step 13 – Implementing Centralized Windows Event Log Collection with Splunk

## Context (what I was doing)

In Step 12, I moved Splunk onto the isolated lab network at `192.168.100.12`. I wanted to search the Security, System, and Application logs from both DC1 and the Windows 10 client in one place. The Windows VMs needed to send events to Splunk without direct internet access or access to Splunk's web and management ports.

## Actions Taken

1. **Enabled the Splunk Receiving Port**
   - In Splunk Web, I opened **Settings → Forwarding and receiving → Receive data** and enabled TCP port `9997` for incoming forwarder connections.\
     ![Splunk receiving port 9997 enabled](Step-13/01-splunk-receiving-port.png)
2. **Tested Connectivity from DC1**
   - On DC1 (`192.168.100.10`), I ran `Test-NetConnection 192.168.100.12 -Port 9997`. PowerShell returned `TcpTestSucceeded : True`.\
     ![DC1 successfully connects to the Splunk receiver](Step-13/02-dc1-receiver-connectivity.png)
3. **Tested Connectivity from Windows 10**
   - I repeated the test on the Windows 10 client. The source address was `192.168.100.11`, and the TCP connection succeeded. Both Windows machines could reach the receiver before I installed the forwarders.\
     ![Windows 10 successfully connects to the Splunk receiver](Step-13/03-client-receiver-connectivity.png)
4. **Created a Dedicated Windows Index**
   - I created an event index named `windows` in Search & Reporting. I set the maximum target size to 10 GB and left the storage paths at their defaults.\
     ![Windows event index configured with a 10 GB target size](Step-13/04-windows-index-configuration.png)
5. **Verified the Universal Forwarder Installer**
   - I downloaded the Windows x64 MSI for Splunk Universal Forwarder 10.0.14 and its SHA-512 checksum file from Splunk on my MacBook. I ran `shasum -a 512 *.msi` and compared the output with `cat *.sha512`. The hashes matched.\
     ![Calculated SHA-512 hash matches the checksum published by Splunk](Step-13/05-forwarder-integrity-verification.png)
6. **Created Offline Installation Media**
   - I used `hdiutil makehybrid -iso -joliet` to package the installer and checksum file into `Splunk-Forwarder.iso`. This let me transfer the installer without changing either Windows VM's network configuration.\
     ![Creating the Splunk Forwarder ISO on macOS](Step-13/06-forwarder-iso-creation.png)
7. **Uploaded the ISO to Proxmox**
   - I uploaded the ISO to local storage on `pve`. The task log confirmed that Proxmox imported the file into `/var/lib/vz/template/iso/` and returned `TASK OK`.\
     ![Proxmox successfully imports the forwarder ISO](Step-13/07-proxmox-iso-upload.png)
8. **Mounted the ISO on Both Windows VMs**
   - I attached the ISO to DC1 (VM 101) and the Windows 10 client (VM 102). I confirmed that both machines recognized the installation media as drive `E:`.\
     ![Splunk Forwarder ISO attached to the virtual CD drive on VM 101](Step-13/08-forwarder-iso-mounted.png)
9. **Configured the Receiving Indexer**
   - I installed the Universal Forwarder on both Windows machines. I left the optional deployment server field blank and entered `192.168.100.12` and port `9997` as the receiving indexer. I configured the event channels separately in `inputs.conf`.\
     ![Universal Forwarder receiving indexer set to 192.168.100.12 on port 9997](Step-13/09-forwarder-receiving-indexer.png)
10. **Verified the Forwarder Connection on DC1**
    - I ran `Get-Service SplunkForwarder` and confirmed the service was running. I then ran `splunk.exe list forward-server` from the forwarder's `bin` directory. It listed `192.168.100.12:9997` under active forwards and reported no inactive forwards.\
      ![Running forwarder service and active connection to Splunk](Step-13/10-forwarder-connection-verified.png)
11. **Configured Windows Event Log Collection**
    - I edited `C:\Program Files\SplunkUniversalForwarder\etc\system\local\inputs.conf` to collect the Security, System, and Application channels. For each channel, I set `disabled = 0`, `index = windows`, and `current_only = 1` to collect new events without importing the existing backlog.
    - I used `Get-Content .\inputs.conf` to verify the saved configuration.\
      ![PowerShell displays the three enabled Windows event log inputs](Step-13/11-windows-event-log-inputs.png)
12. **Investigated an Expired Splunk Trial**
    - I opened **Settings → Licensing** after Splunk reported a quota warning. The Enterprise trial had expired on October 24, 2025, and the licensing page showed a daily allowance of 0 MB.
    - I reviewed the Free license option. Because it removes Splunk Web authentication, I restricted access to the server before switching license groups.\
      ![Expired Splunk trial showing a daily allowance of 0 MB](Step-13/12-splunk-trial-expiration.png)
13. **Restricted Access to the Splunk Server with UFW**
    - I found that UFW was inactive and `splunkd` was listening on TCP ports `8000`, `8089`, and `9997`. I checked the established connections to port `8000` and confirmed that my SSH tunnel reached Splunk from the Proxmox bridge address, `192.168.100.1`.
    - I set UFW to deny incoming traffic and allow outgoing traffic by default. I allowed SSH (`22`) and Splunk Web (`8000`) only from `192.168.100.1`. I allowed forwarding traffic (`9997`) only from `192.168.100.10` and `192.168.100.11`. I left the management port (`8089`) closed to remote connections.
    - I enabled UFW and checked the active rules with `sudo ufw status verbose`.\
      ![Active UFW policy with four source-specific allow rules](Step-13/13-ufw-firewall-configuration.png)
14. **Validated the Firewall Rules from DC1**
    - I confirmed that DNS, Active Directory Domain Services, and the Splunk Forwarder were running. I then used `Test-NetConnection` to check all three Splunk ports. DC1 reached port `9997`, while connections to ports `8000` and `8089` failed.\
      ![DC1 reaches the receiver while web and management connections fail](Step-13/14-dc1-firewall-validation.png)
15. **Repeated the Firewall Tests from Windows 10**
    - The client also reached port `9997` and failed to connect to ports `8000` and `8089`. Both machines could still ping the server during the failed TCP tests.\
      ![Windows 10 reaches only the receiving port among the three ports tested](Step-13/15-client-firewall-validation.png)
16. **Verified Initial Log Ingestion from DC1**
    - In Search & Reporting, I ran `index=windows | stats count by host source` over the last 24 hours. The search returned 276 events from DC1, including 236 Security, 27 System, and 13 Application events. The Windows 10 client had no rows in this result.\
      ![Initial Splunk search showing 276 events across three DC1 channels](Step-13/16-dc1-log-ingestion-verified.png)
17. **Confirmed the Splunk Free License**
    - After switching to the Free license group and restarting Splunk, I checked the licensing page. It showed a daily indexing allowance of 500 MB, zero warnings, and no licensing violations.\
      ![Splunk Free license group with a 500 MB daily indexing allowance](Step-13/17-splunk-free-license-verified.png)
18. **Verified Centralized Log Collection from Both Hosts**
    - I repeated the search with the time range set to **All time**. Splunk returned six rows, one for each event channel on each host. I checked the host and source columns to confirm that both machines contributed Security, System, and Application events.\
      ![Splunk search showing 2,329 events across six host and source combinations](Step-13/18-centralized-log-ingestion-verified.png)
19. **Checked Time Synchronization on the Splunk Server**
    - I ran `timedatectl` and `timedatectl timesync-status`. The server reported an active NTP service, a synchronized system clock, and the `Asia/Tokyo` time zone. Its time source was `192.168.100.1` on `pve`, with a measured offset of +668 microseconds.\
      ![Splunk server synchronized to the Proxmox host over NTP](Step-13/19-lab-time-synchronization.png)
20. **Created Post-Ingestion Baseline Snapshots**
    - With the VMs stopped, I created a `baseline_post_log_ingestion` snapshot for DC1, Windows 10, and Splunk. I ran `qm listsnapshot` for VMs 101, 102, and 104 to confirm that each retained both the pre-ingestion and post-ingestion baselines.\
      ![Proxmox snapshot history for the three lab VMs](Step-13/20-post-ingestion-snapshots.png)

## Result

The final all-time search returned **2,329 events** in the `windows` index. DC1 contributed 2,244 events and the Windows 10 client contributed 85.

| Windows event channel | DC1 | Windows 10 client | Total |
|---|---:|---:|---:|
| Application | 176 | 1 | 177 |
| Security | 1,731 | 83 | 1,814 |
| System | 337 | 1 | 338 |
| **Total** | **2,244** | **85** | **2,329** |

Both Windows machines could send logs to TCP port `9997`. Neither could connect directly to Splunk Web or the management port. I retained access to Splunk Web through the SSH tunnel I configured in Step 12.

## Lesson Learned

My first search showed why a successful port test alone was insufficient. Both Windows machines could reach the receiver, but only DC1 appeared in the initial results. Grouping events by host and source let me check each channel individually. A total count alone would have made it easy to miss the client's single Application event and single System event.

The license change also made the firewall tests important. With Splunk Free running without a web login, I needed to verify that I could still administer Splunk through Proxmox while both Windows machines could reach only the service they needed.

# Step 19 – Secure Software Acquisition and Integrity Verification

## Context (what I was doing)

After establishing a pre-upgrade disaster recovery strategy, I began preparing the Splunk Enterprise 10.4.7 installation package for deployment within my SOC lab.

My Splunk server operates within an isolated virtual network with restricted external connectivity. This required me to acquire the installation package through my Proxmox host and transfer it into the isolated environment.

Before modifying the existing SIEM installation, I wanted to verify the integrity of the downloaded software, confirm that the package matched the expected system architecture and identify any potential installation conflicts.

This step focused on the following objectives.

- Acquiring the Splunk Enterprise installation package
- Inspecting Debian package metadata
- Performing SHA-512 cryptographic checksum verification
- Automating integrity verification using Bash
- Transferring software into the isolated network
- Verifying file integrity following transfer
- Simulating the upgrade before installation

## Actions Taken

1. **Acquired the Splunk Enterprise installation package**

   I downloaded the Splunk Enterprise 10.4.7 Debian installation package and its accompanying SHA-512 checksum file using the Proxmox host.

   I maintained a dedicated working directory for the upgrade files.

   ```text
   /root/splunk-upgrade/
   ```

   The following files were prepared for verification.

   ```text
   splunk-10.4.7-9ef1278f727f-linux-amd64.deb
   splunk-10.4.7-9ef1278f727f-linux-amd64.deb.sha512
   ```

   I inspected the package metadata to confirm the software version and architecture.

   ```bash
   dpkg-deb -f \
   splunk-10.4.7-9ef1278f727f-linux-amd64.deb \
   Package Version Architecture Depends
   ```

   The package returned the following information.

   | Package Attribute | Value |
   | --- | --- |
   | Package Name | splunk |
   | Software | Splunk Enterprise |
   | Version | 10.4.7 |
   | Build | 9ef1278f727f |
   | Architecture | amd64 |
   | Package Format | Debian (.deb) |
   | Checksum Algorithm | SHA-512 |
   | Checksum File Size | 180 bytes |

   The package architecture matched the existing Ubuntu x86_64 environment identified during Step 17.

   I then reviewed the downloaded reference checksum alongside the locally calculated SHA-512 checksum.

   ```bash
   cat splunk-10.4.7-9ef1278f727f-linux-amd64.deb.sha512

   sha512sum splunk-10.4.7-9ef1278f727f-linux-amd64.deb
   ```

   Both values appeared identical during the initial visual inspection.

   I proceeded with an automated comparison to eliminate potential human error when comparing the 128-character hexadecimal values.

   ![Splunk Enterprise installation package metadata and SHA-512 checksum comparison](Step-19/01-splunk-package-download.png)

2. **Automated SHA-512 integrity verification**

   I created a Bash verification script to compare the downloaded reference checksum against the locally calculated SHA-512 hash.

   The script was designed to prevent the next stage of the deployment workflow from proceeding if the checksums did not match.

   ```bash
   (
   set -e

   cd /root/splunk-upgrade

   FILE="splunk-10.4.7-9ef1278f727f-linux-amd64.deb"

   EXPECTED=$(grep -oE '[a-fA-F0-9]{128}' "$FILE.sha512")

   ACTUAL=$(sha512sum "$FILE" | awk '{print $1}')

   if [ "$EXPECTED" = "$ACTUAL" ]; then
       echo "SHA512 VERIFIED SUCCESSFULLY"
       qm start 104
       qm status 104
   else
       echo "CHECKSUM MISMATCH - ABORTING"
       exit 1
   fi
   )
   ```

   The script performed the following operations.

   | Command | Purpose |
   | --- | --- |
   | `set -e` | Stop execution when an unhandled command fails |
   | `cd` | Navigate to the upgrade working directory |
   | `grep -oE` | Extract the expected 128-character SHA-512 checksum |
   | `sha512sum` | Calculate the installation package checksum |
   | `awk` | Extract the calculated hash from the command output |
   | `if` | Compare the expected and calculated values |
   | `exit 1` | Terminate execution following a checksum mismatch |
   | `qm start 104` | Start the Splunk VM following successful verification |

   The script returned the following confirmation.

   ```text
   SHA512 VERIFIED SUCCESSFULLY
   status: running
   ```

   The calculated checksum matched the downloaded reference checksum, and the Splunk virtual machine was started successfully.

   I then checked the availability of the QEMU Guest Agent and independently tested network connectivity.

   ```bash
   qm agent 104 ping

   ping -c 4 192.168.100.12
   ```

   The QEMU Guest Agent remained unavailable.

   ```text
   QEMU guest agent is not running
   ```

   However, the network connectivity test returned the following results.

   | Connectivity Test | Result |
   | --- | --- |
   | Destination | 192.168.100.12 |
   | Packets Transmitted | 4 |
   | Packets Received | 4 |
   | Packet Loss | 0% |
   | Average Round-Trip Time | 0.273 ms |

   This confirmed that the virtual machine was running and reachable over the internal lab network.

   ![Automated SHA-512 checksum verification, conditional VM startup and network connectivity testing](Step-19/02-sha512-integrity-verification.png)

3. **Transferred the installation package into the isolated environment**

   After verifying the installation package on the Proxmox host, I transferred the Debian package and accompanying SHA-512 checksum file to the Splunk server.

   I used Secure Copy Protocol (SCP) to transfer the files through the internal lab network.

   | Transfer Attribute | Configuration |
   | --- | --- |
   | Source System | Proxmox VE |
   | Destination System | Splunk-Server |
   | Destination Address | 192.168.100.12 |
   | Destination VM | 104 |
   | Transfer Method | SCP over SSH |
   | Installation Package | Splunk Enterprise 10.4.7 |
   | Integrity Reference | SHA-512 checksum file |

   This workflow allowed me to introduce the upgrade package into the isolated environment without enabling direct Internet access on the Splunk virtual machine.

   After completing the transfer, I established an SSH connection to the Splunk server.

   ```bash
   ssh splunkadmin@192.168.100.12
   ```

   I then performed a second integrity verification directly on the destination system.

   ```bash
   (
   set -e

   cd ~

   FILE="splunk-10.4.7-9ef1278f727f-linux-amd64.deb"

   EXPECTED=$(grep -oE '[a-fA-F0-9]{128}' "$FILE.sha512")

   ACTUAL=$(sha512sum "$FILE" | awk '{print $1}')

   if [ "$EXPECTED" = "$ACTUAL" ]; then
       echo "TRANSFER INTEGRITY VERIFIED"
       dpkg-deb -f "$FILE" Package Version Architecture Depends
   else
       echo "CHECKSUM MISMATCH"
       exit 1
   fi
   )
   ```

   The destination system returned the following results.

   ```text
   TRANSFER INTEGRITY VERIFIED
   Package: splunk
   Version: 10.4.7
   Architecture: amd64
   ```

   The installation package matched the accompanying reference checksum on both systems.

   | Verification Location | SHA-512 Result |
   | --- | --- |
   | Proxmox Host | Passed |
   | Splunk Server | Passed |

   The second verification provided evidence that the transferred package remained consistent with the supplied checksum.

   ![Successful destination SHA-512 verification and Splunk package metadata inspection](Step-19/03-transfer-integrity-verification.png)

4. **Simulated the software installation**

   After completing the integrity verification, I performed a simulated installation using the Advanced Package Tool (APT).

   This allowed me to inspect the proposed package changes before modifying the existing Splunk installation.

   ```bash
   sudo apt-get --simulate --no-download install \
   ./splunk-10.4.7-9ef1278f727f-linux-amd64.deb
   ```

   The command included two important options.

   | Option | Purpose |
   | --- | --- |
   | `--simulate` | Preview the proposed installation without applying package changes |
   | `--no-download` | Prevent APT from downloading additional packages |

   The simulation returned the following output.

   ```text
   The following packages will be upgraded:
     splunk

   1 upgraded, 0 newly installed, 0 to remove and 0 not upgraded.

   Inst splunk [10.0.0] (10.4.7 local-deb [amd64])
   Conf splunk (10.4.7 local-deb [amd64])
   ```

   I reviewed the proposed installation changes.

   | Installation Assessment | Result |
   | --- | --- |
   | Existing Version | 10.0.0 |
   | Target Version | 10.4.7 |
   | Installation Architecture | amd64 |
   | Packages to Upgrade | 1 |
   | Additional Packages | 0 |
   | Packages to Remove | 0 |
   | Dependency Errors Reported | None |
   | Installation Performed | No |

   APT recognized the downloaded Debian package as an in-place upgrade to the existing Splunk Enterprise installation.

   The simulation completed without reporting dependency conflicts or proposing the removal of existing packages.

   The installation remained pending while I prepared to address the excessive service privileges identified during Step 17.

   ![Successful offline Splunk Enterprise upgrade simulation using APT](Step-19/04-package-installation-simulation.png)

## Result

I completed the software acquisition, cryptographic integrity verification and installation simulation process before upgrading Splunk Enterprise.

The following validation checks were completed.

| Security and Deployment Check | Result |
| --- | --- |
| Installation Package Acquired | Completed |
| Reference Checksum Acquired | Completed |
| Package Metadata Inspection | Passed |
| Architecture Verification | Passed |
| Source SHA-512 Verification | Passed |
| Automated Checksum Comparison | Passed |
| Virtual Machine Startup | Successful |
| Internal Network Connectivity | Verified |
| Package Transfer | Completed |
| Destination SHA-512 Verification | Passed |
| Offline Installation Simulation | Passed |
| Dependency Conflicts | None Reported |
| Actual Software Upgrade | Pending |

The installation package was prepared for deployment inside the isolated SOC lab environment.

The SHA-512 verification process established that the installation package matched the supplied reference checksum before and after transfer.

However, checksum verification alone does not independently establish publisher authenticity. The trustworthiness of the reference checksum and its acquisition channel remains an important consideration.

Independent digital signature verification was not documented during this stage.

The existing Splunk Enterprise 10.0.0 installation remained unchanged by the simulated installation.

## Lesson Learned

I learned that software acquisition is an important part of maintaining the security and integrity of a computing environment.

Installing software without verifying its integrity can introduce unnecessary risks, particularly when the application is responsible for collecting and analyzing security events.

Using SHA-512 allowed me to compare the downloaded installation package against a reference value and repeat the verification after transferring the package into the isolated network.

I also gained practical experience using Bash scripting to automate security checks and conditionally control the deployment workflow.

Automating the checksum comparison reduced the likelihood of human error and established a repeatable process that could be applied to future software deployments.

Another important lesson involved the distinction between software integrity and software authenticity.

A matching checksum establishes consistency with a reference value. Establishing publisher authenticity requires confidence in the origin of that reference or an independently trusted digital signature.

Finally, the installation simulation demonstrated how software deployment changes can be evaluated before modifying an operational system.

This process reinforced the importance of software supply chain security, network isolation, cryptographic integrity verification and controlled change management within a cybersecurity environment.

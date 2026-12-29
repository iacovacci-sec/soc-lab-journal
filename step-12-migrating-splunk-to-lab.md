# Step 12 – Migrating Splunk to the Isolated SOC Lab Network

## Context (what I was doing)

With persistent network isolation configured in Step 11, I needed to move my existing Splunk server into the isolated SOC lab. Splunk was running on an Ubuntu Server VM connected to `vmbr0`, while my Windows domain controller and client were on `vmbr1`. I wanted Splunk to communicate with both Windows machines, use DC1 for DNS resolution, and remain accessible from my MacBook without giving the server direct internet access.

## Actions Taken

1. **Inspected the Existing Splunk Server**
   - I ran `ip -br addr`, `ip route`, and `sudo /opt/splunk/bin/splunk status`. The network interface `enp6s18` had two IPv4 addresses, `192.168.0.61` and `192.168.0.60`, and two default routes through `192.168.0.1`. I confirmed that Splunk and its helper processes were running.\
     [Initial Splunk Network Configuration](https://github.com/iacovacci-sec/soc-lab-journal/blob/main/Step-12/01-splunk-initial-network.webp) ([image](https://github.com/iacovacci-sec/soc-lab-journal/raw/main/Step-12/01-splunk-initial-network.webp))
2. **Identified Conflicting Netplan Configurations**
   - I inspected `/etc/netplan/` and found two configuration files managing the same interface. `00-installer-config.yaml` assigned `192.168.0.61`, while `50-cloud-init.yaml` assigned `192.168.0.60`. Both files defined a default route and external DNS servers, which explained the duplicate addresses and routes.\
     [Conflicting Netplan Configurations](https://github.com/iacovacci-sec/soc-lab-journal/blob/main/Step-12/02-netplan-conflicting-configs.webp) ([image](https://github.com/iacovacci-sec/soc-lab-journal/raw/main/Step-12/02-netplan-conflicting-configs.webp))
3. **Disabled Cloud-Init Network Management**
   - I backed up both Netplan files to `/root/netplan-backup/` before making changes.
   - I created `/etc/cloud/cloud.cfg.d/99-disable-network-config.cfg` with `network: {config: disabled}` to prevent cloud-init from regenerating its network configuration during startup.
   - I moved `50-cloud-init.yaml` into the backup directory and confirmed that `00-installer-config.yaml` was the only remaining Netplan configuration file.\
     [Cloud-Init Network Management Disabled](https://github.com/iacovacci-sec/soc-lab-journal/blob/main/Step-12/03-cloud-init-network-disabled.webp) ([image](https://github.com/iacovacci-sec/soc-lab-journal/raw/main/Step-12/03-cloud-init-network-disabled.webp))
4. **Investigated an SSH Connectivity Failure**
   - I attempted to connect to the Splunk server from `pve` using SSH. The connection timed out, and a ping test returned 100% packet loss.
   - I checked the neighbor table and found that `192.168.0.61` was marked `REACHABLE` on `vmbr0`. I also confirmed through the VM console that OpenSSH was running and listening on TCP port 22.
   - I reviewed the `inet lab_isolation` table and noticed that the firewall contained exceptions for the Windows VMs but none for the Splunk VM.\
     [SSH Connectivity Failure](https://github.com/iacovacci-sec/soc-lab-journal/blob/main/Step-12/04-ssh-connectivity-failure.webp) ([image](https://github.com/iacovacci-sec/soc-lab-journal/raw/main/Step-12/04-ssh-connectivity-failure.webp))
5. **Captured SSH Traffic with tcpdump**
   - I ran `tcpdump -ni any 'host 192.168.0.61 and tcp port 22'` on `pve` while attempting another connection.
   - The capture showed repeated TCP SYN packets passing through `vmbr0`, `fwpr104p0`, and `fwln104i0`. I found no returning SYN-ACK packets in the capture. I needed to determine where the connection was being interrupted.\
     [SSH Packet Capture](https://github.com/iacovacci-sec/soc-lab-journal/blob/main/Step-12/05-tcpdump-ssh-investigation.webp) ([image](https://github.com/iacovacci-sec/soc-lab-journal/raw/main/Step-12/05-tcpdump-ssh-investigation.webp))
6. **Traced the Dropped Packets with nftables**
   - I created a temporary `inet ssh_trace` table with a forward chain at priority `-11`, allowing me to trace the SSH packets before they reached the lab isolation rules at priority `-10`.
   - I enabled packet tracing for SSH traffic between `pve` and the Splunk server and ran `nft monitor trace`.
   - The trace showed that the packets entered and left `fwbr104i0` before reaching the final drop rule in `lab_isolation`. This matched the behavior I encountered during Error 07 in Step 11.
   - I removed the temporary tracing table after confirming the cause.\
     [nftables Packet Drop Trace](https://github.com/iacovacci-sec/soc-lab-journal/blob/main/Step-12/06-nftables-packet-drop-trace.webp) ([image](https://github.com/iacovacci-sec/soc-lab-journal/raw/main/Step-12/06-nftables-packet-drop-trace.webp))
7. **Restored Temporary SSH Access**
   - I inserted two temporary firewall rules allowing SSH from `pve` to the Splunk server through `fwbr104i0` and established SSH traffic in the reverse direction.
   - I ran `nc -nvz -w 3 192.168.0.61 22` and confirmed that TCP port 22 was open. I verified the server's SSH host key fingerprint against the VM console before connecting.\
     [Temporary SSH Access Restored](https://github.com/iacovacci-sec/soc-lab-journal/blob/main/Step-12/07-temporary-ssh-access-restored.webp) ([image](https://github.com/iacovacci-sec/soc-lab-journal/raw/main/Step-12/07-temporary-ssh-access-restored.webp))
8. **Configured a Static IP Address and Internal DNS**
   - I updated `/etc/netplan/00-installer-config.yaml` to assign `192.168.100.12/24` to `enp6s18`. I configured DC1 (`192.168.100.10`) as the DNS server and `soclab.local` as the search domain.
   - I disabled DHCPv4, DHCPv6, and IPv6 router advertisements. I left out the default gateway so the server would have a route to the local lab subnet without a default route to external networks.
   - I restricted the configuration file permissions to `600` and ran `sudo netplan generate` to check the configuration before moving the VM.\
     [Static Network Configuration](https://github.com/iacovacci-sec/soc-lab-journal/blob/main/Step-12/08-splunk-static-network-config.webp) ([image](https://github.com/iacovacci-sec/soc-lab-journal/raw/main/Step-12/08-splunk-static-network-config.webp))
9. **Migrated the Splunk VM to vmbr1**
   - I shut down VM 104 and confirmed that its status was `stopped` before changing the network adapter.
   - I used `qm set` to move the existing VirtIO network adapter from `vmbr0` to `vmbr1`, preserving its MAC address and keeping the Proxmox firewall enabled.
   - I ran `qm config 104 | grep net0` to verify the bridge assignment.\
     [Splunk Bridge Migration](https://github.com/iacovacci-sec/soc-lab-journal/blob/main/Step-12/09-splunk-bridge-migration.webp) ([image](https://github.com/iacovacci-sec/soc-lab-journal/raw/main/Step-12/09-splunk-bridge-migration.webp))
10. **Updated the Persistent Firewall Configuration**
    - I backed up `/etc/lab-isolation.nft` and added a same-bridge exception for `fwbr104i0`, following the existing rules for `fwbr101i0` and `fwbr102i0`.
    - I checked the configuration with `nft -c -f /etc/lab-firewall-loader.nft` and reloaded it with `nft -f /etc/lab-firewall-loader.nft`.
    - I reviewed the active rules and confirmed that the new exception was present, the default-drop policy remained in place, and the temporary SSH exceptions were gone. I also confirmed that `lab-firewall.service` was active.\
      [Updated nftables Configuration](https://github.com/iacovacci-sec/soc-lab-journal/blob/main/Step-12/10-nftables-firewall-update.webp) ([image](https://github.com/iacovacci-sec/soc-lab-journal/raw/main/Step-12/10-nftables-firewall-update.webp))
11. **Verified Connectivity After Migration**
    - I started VM 104 and tested its new address from `pve`. All four ICMP requests returned successfully with 0% packet loss.
    - I confirmed that TCP port 22 was open and that the neighbor table listed `192.168.100.12` as `REACHABLE` through `vmbr1`.\
      [Splunk Connectivity Verification](https://github.com/iacovacci-sec/soc-lab-journal/blob/main/Step-12/11-splunk-connectivity-verified.webp) ([image](https://github.com/iacovacci-sec/soc-lab-journal/raw/main/Step-12/11-splunk-connectivity-verified.webp))
12. **Tested Internal DNS and Network Isolation**
    - From the Splunk server, I checked the IPv4 and IPv6 routing tables. The server had its new static address and no default route for either protocol.
    - I successfully pinged DC1 and used `resolvectl query DC1.soclab.local` to resolve its hostname to `192.168.100.10`.
    - I attempted to ping `1.1.1.1` and connect to it on TCP port 443. Both tests returned `Network is unreachable`, which was consistent with the absence of a default route.
    - I checked the Splunk service again and confirmed that it was running after the migration.\
      [Network Isolation Verification](https://github.com/iacovacci-sec/soc-lab-journal/blob/main/Step-12/12-network-isolation-verified.webp) ([image](https://github.com/iacovacci-sec/soc-lab-journal/raw/main/Step-12/12-network-isolation-verified.webp))
13. **Verified Splunk Services and HTTPS Configuration**
    - I ran `sudo ss -lntp | grep splunk` and confirmed that Splunk was listening on TCP ports 8000 and 8089.
    - I used Splunk's `btool` utility to inspect the effective web configuration. The output confirmed that `enableSplunkWebSSL` was set to `true` and that Splunk Web was configured to use port 8000.\
      [Splunk Service Verification](https://github.com/iacovacci-sec/soc-lab-journal/blob/main/Step-12/13-splunk-services-verified.webp) ([image](https://github.com/iacovacci-sec/soc-lab-journal/raw/main/Step-12/13-splunk-services-verified.webp))
14. **Accessed Splunk Web Through an SSH Tunnel**
    - From my MacBook, I established an SSH tunnel through the Proxmox host using its Tailscale address. My first attempt failed because local port 8000 was already in use.
    - I changed the local port to 8443 and forwarded it to `192.168.100.12:8000`. I bound the local listener to `127.0.0.1` and enabled `ExitOnForwardFailure` so SSH would exit if it could not establish the forwarding listener.
    - I accessed `https://127.0.0.1:8443` from my browser and signed in to Splunk Web.\
      [Splunk Web Interface](https://github.com/iacovacci-sec/soc-lab-journal/blob/main/Step-12/14-splunk-web-interface.webp) ([image](https://github.com/iacovacci-sec/soc-lab-journal/raw/main/Step-12/14-splunk-web-interface.webp))

## Result

The Splunk server was successfully migrated from `vmbr0` to `vmbr1` with a static IP address of `192.168.100.12`. It could communicate with DC1, resolve internal DNS records, and run Splunk services without a default route to the internet.

The updated firewall configuration included all three lab VMs while retaining the default-drop forwarding policy. I could administer Splunk from my MacBook through an SSH tunnel without adding a second network adapter to the VM or exposing Splunk Web directly to my external network.

The SSH connectivity failure also confirmed that the issue I encountered during Error 07 applied to newly added VMs with Proxmox Firewall enabled. Using `tcpdump` and `nft monitor trace` together allowed me to follow the connection attempt and identify the exact rule dropping the packets.

With Splunk operating inside the isolated network, the lab was ready for centralized Windows event log collection.

## Lesson Learned

A reachable neighbor entry and a running SSH service do not guarantee that a TCP connection will succeed. In this case, the server was responding to address resolution, but the firewall was dropping the connection before it reached the guest.

I also learned to check every source of network configuration before assigning a static IP address. Both Netplan files were individually valid, but their combined configuration produced duplicate addresses and default routes.

When I add another VM to the lab, I will check its Proxmox firewall bridge, review its routing table, and test internal and external connectivity separately. I will also use packet tracing when I need to distinguish a firewall decision from a routing failure.

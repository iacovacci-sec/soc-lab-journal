# Step 11 – Implementing Persistent Network Isolation with nftables

## Context (what I was doing)

I wanted to use my Intel NUC as a Tailscale exit node while keeping my SOC lab on its own network. My MacBook needed to reach the internet through the NUC’s USB-tethered mobile connection. The Windows domain controller and client on `vmbr1` needed to communicate with each other without gaining the same route to the internet.

## Actions Taken

1. **Checked the Initial Forwarding Policy**
   - Both IPv4 and IPv6 forwarding were disabled on `pve`. The IPv4 `FORWARD` chain defaulted to `ACCEPT` and checked `ts-forward` before `PVEFW-FORWARD`.\
     ![Initial Forwarding Policy](Step-11/01-initial-forwarding-policy.png)
2. **Reviewed Proxmox and Tailscale Firewall Rules**
   - I confirmed that Proxmox Firewall was running and bridge filtering was enabled for IPv4 and IPv6. Tailscale already had a masquerade rule for marked traffic. I needed to restrict which interfaces could forward traffic once I enabled routing.\
     ![Firewall Inspection](Step-11/02-firewall-inspection.png)
3. **Created the Lab Isolation Rules**
   - I created `/etc/lab-isolation.nft` with a default-drop policy at priority `-10`. I allowed traffic within each bridge (`vmbr0` and `vmbr1`), forwarding from `tailscale0` to `enxe6330d1b8400`, and established or related traffic in the reverse direction.
   - I created `/etc/lab-firewall-loader.nft` to replace only the `inet lab_isolation` table on reload.\
     ![Initial nftables Configuration](Step-11/03-default-deny-configuration.png)
4. **Enabled the Firewall at Startup**
   - I configured `lab-firewall.service` to load the rules before enabling IPv4 and IPv6 forwarding. I ordered the service before `tailscaled.service` and configured it to disable forwarding on stop.
   - I ran `systemctl daemon-reload` and `systemctl enable --now lab-firewall.service`. All three startup commands succeeded, and the service reported `active (exited)`.\
     ![Firewall Service Status](Step-11/04-systemd-firewall-service.png)
5. **Verified the Rules After Reboot**
   - I checked `systemctl is-active lab-firewall.service` and `nft list table inet lab_isolation`. The service was active. The counters showed 667 packets forwarded from Tailscale to the USB interface and 601 returning.\
     ![Reboot Verification](Step-11/05-reboot-verification.png)
6. **Tested Outbound Access from DC1**
   - On DC1 (`192.168.100.10`), I ran `Test-NetConnection 1.1.1.1 -Port 443`. The connection failed as intended. The failed ping to `192.168.100.11` at the top of the screenshot was a separate test of internal connectivity.\
     ![DC1 Outbound Connectivity Test](Step-11/06-outbound-connectivity-test.png)

## Result

The firewall loaded after reboot, and the counters confirmed traffic in both directions between Tailscale and the USB interface. Neither Windows VM reached `1.1.1.1` on TCP port 443. DC1 provided the clearer test because the client used DC1 as its gateway and DC1 had IP routing disabled.

During **Error 07**, I traced the failed internal ping to the final drop rule. The packet entered and left `fwbr101i0`, so the original `vmbr1` rule missed it. I added same-bridge exceptions for `fwbr101i0` and `fwbr102i0`, checked the configuration with `nft -c -f /etc/lab-firewall-loader.nft`, and reloaded it with `nft -f /etc/lab-firewall-loader.nft`.

After the correction, I signed in to Windows 10 as `SOCLAB\moevacci`, confirmed `DC1` as the logon server, resolved `DC1.soclab.local`, and reached DC1 on TCP port 88.

## Lesson Learned

A firewall can load successfully and still block traffic the lab needs. I now pair the outbound test from DC1 with a domain login from Windows 10. If internal traffic fails, I trace the packet to see which Proxmox bridge the firewall actually sees.

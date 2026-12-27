# Error #07 – Windows 10 Domain Login Failure After Applying nftables Rules

## Context (What I Was Doing)

After configuring persistent network isolation in Step 11, I tried to sign in to the Windows 10 client (`192.168.100.11`) as `SOCLAB\moevacci`. The client and the Windows Server 2019 domain controller, DC1 (`192.168.100.10`), shared the isolated Proxmox bridge `vmbr1`. I needed to restore domain access without giving the lab VMs an outbound route through the Tailscale exit node.

## Error Message

### Windows 10 Client – Domain Login Failed

> The user name or password is incorrect. Try again.

![Windows 10 rejects the domain login](Error-07/01-domain-login-failure.png)

### Domain Controller – DNS Resolved the Client, but Connections Failed

On DC1, `nslookup` returned `192.168.100.11` for the client, and `arp -a` showed its MAC address. All four ping requests timed out, and the TCP connection to port 445 failed.

![DC1 resolves the client address but ping and TCP port 445 fail](Error-07/02-network-diagnostics.png)

### Domain Controller – No Matching Security Events

The account was enabled and unlocked. I searched DC1’s Security log for event IDs `4771` and `4776` over the previous 30 minutes. The query returned no matching events, so I checked where traffic between the VMs was stopping.

![Get-WinEvent returns no matching events for the selected time window](Error-07/03-security-event-investigation.png)

## Root Cause

The original `lab_isolation` rules allowed traffic within `vmbr1` but missed the individual firewall bridges Proxmox used for VMs 101 and 102.

I traced an ICMP echo request from DC1 to the client. The trace showed `fwbr101i0` as both the incoming and outgoing interface. The packet missed the `vmbr1` rule and reached the final `counter drop` rule in the `forward` chain. That explained why traffic between two VMs on the same subnet could fail.

![nftables trace shows the DC1 echo request hitting the drop rule on fwbr101i0](Error-07/04-nftables-packet-trace.png)

## Fix Applied

### Step 1 – Allow Traffic Within Each VM Firewall Bridge

I backed up `/etc/lab-isolation.nft` to `/etc/lab-isolation.nft.bak` and added two rules before the final drop. Each rule requires the incoming and outgoing interfaces to be the same bridge.

```nft
iifname "fwbr101i0" oifname "fwbr101i0" counter accept
iifname "fwbr102i0" oifname "fwbr102i0" counter accept
```

I checked the configuration, reloaded it, and inspected the active table.

```bash
nft -c -f /etc/lab-firewall-loader.nft && nft -f /etc/lab-firewall-loader.nft
nft list table inet lab_isolation
```

The new rules counted 1,192 packets on `fwbr101i0` and 1,037 on `fwbr102i0`. The default policy remained `drop`.

![Active lab isolation table shows both bridge rules and their packet counters](Error-07/05-corrected-firewall-rules.png)

### Step 2 – Verify Domain Login and Kerberos Connectivity

I signed in on Windows 10. `whoami` returned `soclab\moevacci`, and `$env:LOGONSERVER` returned `\\DC1`. The client also reached DC1 on TCP port 88, the Kerberos port.

![Domain user, DC1 logon server and successful TCP port 88 test](Error-07/06-authentication-restored.png)

### Step 3 – Retest Internal and Outbound Connectivity

From Windows 10, all four pings to DC1 succeeded. `nslookup DC1.soclab.local` returned `192.168.100.10`. Both attempts to connect to `1.1.1.1` on TCP port 443 still failed as intended.

![Windows 10 reaches DC1 and resolves its name while the external TCP test fails](Error-07/07-connectivity-validation.png)

## Lesson Learned

- **Check the network path when a login fails.** The Windows message pointed to credentials. The packet trace showed exactly where the firewall dropped internal traffic.
- **Match rules to the interfaces in the trace.** Checking only `vmbr1` missed the per-VM firewall bridges.
- **Test both sides of the policy.** I verified a working domain login and a failed outbound connection. The client used DC1 as its gateway, so the failed outbound test alone could not identify which device blocked it.

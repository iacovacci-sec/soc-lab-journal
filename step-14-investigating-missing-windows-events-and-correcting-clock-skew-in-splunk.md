# Step 14 – Investigating Missing Windows Events and Correcting Clock Skew in Splunk

## Context (what I was doing)

While I was setting up centralized logging in [Step 13](Step-13.md), the Windows 10 forwarder showed an active connection to Splunk, but my first search only showed DC1. I wanted to follow one event from the client into Splunk and find out why it was missing from the results.

## Actions Taken

1. **Verified the Windows 10 forwarder configuration**
    - I checked the active forwarding destination and read `inputs.conf`. The forwarder was connected to `192.168.100.12:9997`. Security, System, and Application were enabled for the `windows` index with `current_only = 1`.\
      ![Active Splunk receiver and three enabled Windows event log inputs](Step-14/01-forwarder-configuration-verification.png)

2. **Checked which hosts appeared in the last 24 hours**
    - I ran `index=windows | stats count by host source`. All 1,060 events in that window came from DC1. The Windows 10 client had no rows.\
      ![Splunk showing only DC1 across three log channels](Step-14/02-missing-windows-client-events.png)

3. **Created a recognizable event on Windows 10**
    - I used `eventcreate` to write Application event ID `100` with the source `SOC-Lab` and the message `WIN10-SPLUNK-TEST`. Windows confirmed it had written the event locally.\
      ![PowerShell confirming creation of the client test event](Step-14/03-windows-test-event-creation.png)

4. **Searched for the test message in real time**
    - I searched for `index=* "WIN10-SPLUNK-TEST"` with **All time (real-time)** selected. The search showed no matches, so I checked whether Splunk had already indexed the event.\
      ![Real-time search with zero matches for WIN10-SPLUNK-TEST](Step-14/04-test-event-search-failure.png)

5. **Found the event in a historical search**
    - I switched to **All time** and found one matching event from Windows 10 in the `windows` index. Its timestamp was `18:51:28.107`, nearly 55 minutes ahead of the search cutoff shown as `17:56:33`. That gave me a reason to compare event time with index time.\
      ![Historical search showing a client event dated ahead of the search cutoff](Step-14/05-test-event-historical-search.png)

6. **Measured the timestamp difference on both hosts**
    - I subtracted each event’s timestamp (`_time`) from the time Splunk indexed it (`_indextime`) and calculated the median by host across 2,333 events. Both medians were close to −3,599 seconds. The negative sign meant the events appeared to have happened almost an hour after Splunk indexed them.\
      ![Median timestamp differences of −3598.933 seconds on DC1 and −3598.902 seconds on Windows 10](Step-14/06-splunk-clock-skew-identification.png)

    ```spl
    index=windows
    | eval difference_seconds=_indextime-_time
    | stats median(difference_seconds) by host
    ```

7. **Compared all four system clocks in UTC**
    - I ran `date -u` on Proxmox and Splunk and `(Get-Date).ToUniversalTime()` on both Windows VMs. Proxmox and Splunk showed about 18:09 UTC. DC1 and Windows 10 showed about 19:09 UTC on the same date. The one-hour gap was still there after I accounted for time zones.\
      ![Four consoles showing the UTC difference between Linux and Windows](Step-14/07-infrastructure-utc-comparison.png)

8. **Inspected the virtual hardware clocks**
    - I checked the QEMU startup options for VMs 101 and 102 with `qm showcmd`. Both used `base=localtime`. That told me how the virtual clocks were presented to Windows, but it did not establish what originally caused the skew.\
      ![QEMU real-time clock settings for both Windows VMs](Step-14/08-proxmox-virtual-clock-inspection.png)

9. **Checked DC1’s time source and set its time zone**
    - I found that DC1 was using `Local CMOS Clock`. I set its time zone to `Tokyo Standard Time` and verified the UTC+09:00 setting. I still needed to give DC1 a synchronized time source.\
      ![DC1 reporting Local CMOS Clock and the Tokyo time zone](Step-14/09-domain-controller-timezone.png)

10. **Traced the client’s time source back to DC1**
    - Windows 10 listed `DC1.soclab.local` as its time source. That explained why both Windows clocks agreed with each other. I set the client to Tokyo time and kept DC1 as its domain time source.\
      ![Windows 10 showing DC1 as its source and Tokyo as its time zone](Step-14/10-windows-client-timezone.png)

11. **Restricted Chrony to the lab network**
    - I bound Chrony to `192.168.100.1` and allowed DC1 (`.10`) and Splunk (`.12`). After restarting Chrony, I verified the UDP 123 listener and used `chronyc accheck` to confirm that both servers were allowed and the client (`.11`) was denied. Chrony still reported `Not synchronised`.\
      ![Chrony listener, initial synchronization status, and three access checks](Step-14/11-proxmox-chrony-configuration.png)

12. **Investigated why Chrony had no usable sources**
    - I ran `chronyc activity` and found zero sources online and eight with unknown addresses. The Debian NTP pool was configured, but `getent hosts 2.debian.pool.ntp.org` returned no addresses. I checked which resolver Proxmox was using.\
      ![Eight unresolved Chrony sources and the configured DNS resolver](Step-14/12-chrony-dns-resolution-failure.png)

13. **Tested the configured resolver directly**
    - I queried `100.100.100.100` for `2.debian.pool.ntp.org` with `dig`. The Tailscale resolver returned `SERVFAIL` with no answers.\
      ![DNS query to the Tailscale resolver returning SERVFAIL](Step-14/13-tailscale-dns-query-failure.png)

14. **Compared the same lookup through another resolver**
    - I repeated the query through `1.1.1.1` and received four IPv4 addresses. The pool name resolved through that path, so I could investigate upstream NTP connectivity separately from DNS.\
      ![Successful lookup returning four NTP pool addresses](Step-14/14-external-dns-query-verification.png)

15. **Restored upstream synchronization by IP address**
    - I added `162.159.200.1` and `162.159.200.123` with `chronyc add server` and `iburst`. Chrony selected the first server, and `chronyc tracking` reported a normal leap status. Using IP addresses let Chrony synchronize while the DNS issue remained open.\
      ![Chrony selecting an upstream time source and reporting normal status](Step-14/15-upstream-ntp-synchronization.png)

16. **Saved the upstream servers in Chrony’s configuration**
    - I added both addresses to `/etc/chrony/conf.d/upstream.conf`. I checked the parsed configuration with `chronyd -p` and verified that it included both servers, the original pool, the lab address, and the two access rules.\
      ![Persistent upstream servers and lab access rules in the parsed configuration](Step-14/16-persistent-ntp-configuration.png)

17. **Tested NTP from DC1**
    - I ran `w32tm /stripchart /computer:192.168.100.1 /dataonly /samples:5`. All five requests timed out with `0x800705B4`, so I followed the traffic on Proxmox.\
      ![Five timed-out NTP requests from DC1](Step-14/17-domain-controller-ntp-timeout.png)

18. **Captured NTP traffic on Proxmox**
    - I filtered `tcpdump` for traffic involving `192.168.100.10` on UDP 123. I saw the requests reach `vmbr1`, but the capture showed no replies. The same requests appeared on several virtual interfaces, and `chronyc clients` was empty.\
      ![DC1 requests reaching the lab bridge with no replies in the capture](Step-14/18-ntp-packet-capture.png)

19. **Checked the Proxmox host firewall**
    - The packets were addressed to Proxmox itself, so I inspected `PVEFW-HOST-IN`. I found no rule allowing NTP from the lab before the final drop. Chrony’s server statistics showed zero NTP packets received.\
      ![Proxmox host input rules and Chrony’s zero received packet count](Step-14/19-proxmox-firewall-investigation.png)

20. **Allowed NTP from DC1 and Splunk**
    - I added two inbound rules on `vmbr1` for UDP destination port `123` at `192.168.100.1`. I limited the sources to `192.168.100.10` and `192.168.100.12` to match Chrony’s access rules.\
      ![Two enabled inbound NTP rules for DC1 and Splunk](Step-14/20-restricted-ntp-firewall-rules.png)

21. **Measured DC1’s offset after restoring connectivity**
    - I repeated the five-sample test and received five replies. Each showed an offset near −3,598.896 seconds. DC1 could now reach Proxmox, and the measured gap matched the one I had found in Splunk.\
      ![Five successful NTP samples showing an offset of almost one hour](Step-14/21-domain-controller-clock-offset.png)

22. **Synchronized DC1 with Proxmox**
    - I restarted the Windows Time service and ran `w32tm /resync /rediscover`. The command succeeded. I verified that DC1 reported `192.168.100.1,0x8` as its source and stratum 4.\
      ![DC1 reporting a successful resync and Proxmox as its source](Step-14/22-domain-controller-ntp-synchronization.png)

23. **Repeated the offset measurement on DC1**
    - I collected five more samples against Proxmox. All five offsets were below one millisecond, compared with almost an hour before the resync.\
      ![DC1 offsets between 0.57 and 0.68 milliseconds](Step-14/23-domain-controller-offset-verification.png)

24. **Verified Windows 10 against the domain controller**
    - I configured the client to follow the domain hierarchy. The manual resync returned “no time data was available,” so I checked the source, last successful sync, and actual offset. The client reported stratum 5 with DC1 as its source, and all five measurements against DC1 were below 0.2 milliseconds.\
      ![Windows 10 time service status and five offset samples against DC1](Step-14/24-windows-client-domain-synchronization.png)

25. **Checked fresh events from both Windows hosts in Splunk**
    - With the Splunk server also synchronized to Proxmox as documented in [Step 13](Step-13.md), I searched for `NTP-SYNC-VERIFICATION`. I found one new Application event per host and compared each event’s timestamp with its index time.\
      ![Two new Application events with timestamp differences under one second](Step-14/25-splunk-timestamp-verification.png)

    ```spl
    index=windows "NTP-SYNC-VERIFICATION"
    | eval delay_seconds=round(_indextime-_time,3)
    | table _time host source delay_seconds
    ```

## Result

I confirmed that Splunk had received the Windows 10 test event. The Windows clocks were nearly an hour ahead, which put recent events outside the time window I was searching. After synchronization, both new test events fell within the same second as their index timestamps.

| Windows host | Before correction, median `_indextime - _time` | After correction, one test event per host |
| --- | ---: | ---: |
| DC1 | −3,598.933 s | −0.161 s |
| Windows 10 | −3,598.902 s | −0.074 s |

I used the two new events to verify that the hour-long discrepancy was gone. The small negative values do not measure exact forwarding latency.

## Lesson Learned

When a host is missing from a search, I can use a unique test message and a historical search to check whether Splunk received the event. Comparing `_time` with `_indextime` then tells me whether the event landed where I expected it on the timeline. In this case, a search limited to recent activity could have left me with an incomplete incident timeline.

The packet capture also helped me separate two problems. Seeing a request on the bridge told me it reached Proxmox. Checking Chrony’s counters told me the service had received none of those requests. Once I allowed UDP 123, I could measure the clock error and verify the correction with the same test.

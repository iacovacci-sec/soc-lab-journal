# Exercise 01 – Investigating Failed Windows Logins

**December 30, 2026 · Splunk · Windows Security logs · Active Directory**

Windows 10 recorded a failed sign-in, but my first search of the domain controller’s logs returned no matching events. I found that DC1 audited only successful authentication for two relevant categories. After I enabled failure auditing and repeated the test, Splunk showed two records for the same account, **30 milliseconds apart**.

## Objective

I wanted to determine why a domain sign-in failed, identify the workstation involved, and decide whether the activity warranted escalation. I also wanted to verify that I could follow the same attempt across the workstation and the domain controller.

## Lab Setup

I used the [post-ingestion baseline](step-15-post-ingestion-baseline.md) and the [synchronized clocks](step-14-investigating-missing-windows-events-and-correcting-clock-skew-in-splunk.md) from my Proxmox lab. All times below are in JST.

| System | Lab address | Role |
| --- | --- | --- |
| Windows 10 client | `192.168.100.11` | Recorded the interactive logon attempt |
| DC1 | `192.168.100.10` | Handled domain authentication for `SOCLAB` |
| Splunk | `192.168.100.12` | Collected both hosts’ Security logs in the `windows` index |

I made two controlled attempts with the same domain account, one before the audit policy change and one afterward. I assessed the second attempt using only the evidence available in Splunk.

## Actions Taken

### 1. Established a baseline

I checked which hosts had contributed Security events in the last 15 minutes.

```spl
index=windows source="WinEventLog:Security"
| stats count by host
```

Splunk returned 264 events. DC1 contributed 137 and Windows 10 contributed 127.

![Security event counts for DC1 and Windows 10](Exercise-01/01-security-log-baseline.png)

I added a filter for failed logons. The search returned zero matches in that window.

```spl
index=windows source="WinEventLog:Security" EventCode=4625
| stats count by host
```

![No matching 4625 events before the first test](Exercise-01/02-failed-logon-baseline.png)

I checked whether Splunk was extracting the field I had just filtered on.

```spl
index=windows source="WinEventLog:Security"
| stats count by EventCode
| sort - count
```

The rolling 15-minute window had moved. This sample contained 560 events grouped into 11 event codes, including 70 successful logons (4624). The counts accounted for all 560 events.

![EventCode distribution in the second sample](Exercise-01/03-eventcode-extraction-verification.png)

On Windows 10, I ran `auditpol /get /subcategory:"Logon"` and confirmed that the client audited both successful and failed logons.

![Windows client Logon policy showing Success and Failure](Exercise-01/04-windows-logon-audit-policy.png)

### 2. Investigated the first failure on Windows 10

I entered an incorrect password once for my lab account at the Windows sign-in screen. Windows rejected the attempt.

![Windows rejecting the test password with the display name masked](Exercise-01/05-controlled-failed-logon.png)

I removed the aggregation so I could inspect the individual record.

```spl
index=windows source="WinEventLog:Security" EventCode=4625
```

Splunk returned one event from Windows 10 at **20:08:56.826**.

![Single 4625 event on the Windows client](Exercise-01/06-splunk-failed-logon-detection.png)

I found two account names in the expanded record. The **Subject** identified the workstation’s machine account. **Account For Which Logon Failed** identified the user, `SOCLAB\moevacci`. The general status `0xC000006D` left the cause open, while the substatus `0xC000006A` pointed to an incorrect password.

![Failed account, interactive logon type, status and bad-password substatus](Exercise-01/07-failed-logon-event-analysis.png)

Logon Type `2`, the `User32` logon process, and the loopback address `127.0.0.1` supported a local interactive sign-in. The authentication package was `Negotiate`. I could not determine from that field alone whether Windows had used Kerberos or NTLM.

![Loopback address, User32 logon process and Negotiate authentication package](Exercise-01/08-network-authentication-details.png)

### 3. Investigated the missing domain controller evidence

I searched DC1 over a 60-minute window that included the first attempt. I looked for Kerberos pre-authentication failures (4771) and NTLM credential validation events (4776).

```spl
index=windows host=DC1 source="WinEventLog:Security"
(EventCode=4771 OR EventCode=4776)
| table _time host EventCode Account_Name
| sort - _time
```

The search returned no matches. Since DC1 had already contributed other Security events, I checked what it was configured to record.

![DC1 search returning no 4771 or 4776 events during the first test window](Exercise-01/09-domain-controller-correlation-search.png)

I ran these checks in an elevated PowerShell session on DC1.

```powershell
auditpol /get /subcategory:"Kerberos Authentication Service"
auditpol /get /subcategory:"Credential Validation"
```

Both subcategories showed **Success** only. That left a gap in failure auditing and limited what I could establish about the first attempt.

![DC1 auditing successful Kerberos authentication and credential validation only](Exercise-01/10-domain-controller-audit-policy-before.png)

### 4. Enabled failure auditing and repeated the test

I kept success auditing enabled and added failure auditing to both subcategories on DC1.

```powershell
auditpol /set /subcategory:"Kerberos Authentication Service" /success:enable /failure:enable
auditpol /set /subcategory:"Credential Validation" /success:enable /failure:enable
```

I repeated both policy checks. Each returned **Success and Failure**.

![DC1 confirming both updated audit settings](Exercise-01/11-domain-controller-audit-policy-after.png)

The policy change could not recreate the missing record. I made a second controlled sign-in attempt with an incorrect password on Windows 10. This time, my DC1 search returned Event 4771 for `moevacci` at **20:31:06.274**.

![Kerberos pre-authentication failure recorded by DC1 after the change](Exercise-01/12-kerberos-failure-detection.png)

### 5. Correlated the second attempt across both hosts

I removed the DC1 filter and included Event 4625 to compare the two hosts in a single search.

```spl
index=windows source="WinEventLog:Security"
(EventCode=4625 OR EventCode=4771 OR EventCode=4776)
| table _time host EventCode Account_Name
| sort - _time
```

| Recorded time (JST) | Host | Event ID | Observation |
| --- | --- | --- | --- |
| 20:31:06.244 | Windows 10 | 4625 | Failed logon involving `moevacci` |
| 20:31:06.274 | DC1 | 4771 | Kerberos pre-authentication failed for `moevacci` |

The two timestamps differed by 30 milliseconds. I checked the account and source address before treating the records as evidence of a single attempt.

![Splunk showing both records for the same user 30 milliseconds apart](Exercise-01/13-cross-host-event-correlation.png)

I opened the DC1 record to identify the requesting machine.

```spl
index=windows host=DC1 source="WinEventLog:Security" EventCode=4771
```

DC1 recorded `::ffff:192.168.100.11`, the IPv4-mapped IPv6 representation of the Windows client’s address. The service name `krbtgt/SOCLAB` identified a request for a Kerberos ticket-granting ticket in the lab domain.

![DC1 event showing the account, Kerberos service and requesting client address](Exercise-01/14-kerberos-event-analysis.png)

Failure code `0x18` indicated invalid pre-authentication information. Pre-authentication type `2` indicated an encrypted timestamp, commonly used with password authentication. Together, these findings were consistent with an incorrect password.

![Kerberos failure code 0x18 and pre-authentication type 2](Exercise-01/15-kerberos-failure-code.png)

## Findings

I verified that the second failed sign-in was visible from both systems. The account, workstation address, failure details, and timing strongly supported a single authentication attempt. Counting the two records as separate failed sign-ins would have doubled the count.

The retest demonstrated Kerberos failure logging. I verified the Credential Validation policy setting, but the search returned no 4776 event, so NTLM failure collection remained untested.

## Analyst Assessment

**Likely benign · Low severity · No immediate escalation**

The final search covered 20:19:50–20:34:50 JST. I found one correlated failure involving a known lab workstation and one domain account. An incorrect password was a plausible explanation. The records alone could not establish who entered it or their intent.

I would reopen the investigation if failures continued, involved multiple accounts, came from an unfamiliar workstation, or preceded an unexpected successful logon. I would escalate to Tier 2 if the broader pattern suggested password guessing or unauthorized access.

## Lesson Learned

When my first DC1 search came back empty, I had to answer two separate questions. Was Splunk receiving logs from DC1? Was DC1 recording the specific activity I wanted to investigate? The host counts answered the first question. Checking the audit policy and repeating the test answered the second for Kerberos.

## References

- [Microsoft Learn – Event 4625 and logon failure status codes](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4625)
- [Microsoft Learn – Event 4771 and Kerberos failure codes](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4771)
- [Microsoft Learn – Event 4776 and credential validation](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4776)
- [Microsoft Learn – auditpol set](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/auditpol-set)

# Error 09 – Post-Quantum TLS Handshake Failure

## Context (what I was doing)

While assessing the cryptographic security of my Splunk Enterprise deployment, I attempted to establish a TLS 1.3 connection using the hybrid post-quantum cryptographic group X25519MLKEM768.

My objective was to determine whether Splunk Web could negotiate hybrid key exchange combining classical X25519 elliptic-curve key agreement with ML-KEM-768 post-quantum key encapsulation.

During testing, I encountered two separate TLS handshake failures at different stages of the migration.

The first occurred before upgrading Splunk Enterprise. The second occurred after upgrading the application and confirming TLS 1.3 functionality.

### Environment

| Component | Configuration |
|---|---|
| Hypervisor | Proxmox VE |
| Target Server | Splunk-Server |
| Operating System | Ubuntu Server 22.04.5 LTS |
| Original Splunk Version | 10.0.0 |
| Upgraded Splunk Version | 10.4.7 |
| Upgraded OpenSSL Version | 3.5.9 |
| Target IP Address | 192.168.100.12 |
| Target Port | 8000 |
| Requested Protocol | TLS 1.3 |
| Requested Cryptographic Group | X25519MLKEM768 |

### Related Documentation

- [Step 16 – Cryptographic Security Baseline](step-16-cryptographic-security-baseline.md)
- [Step 21 – Splunk Enterprise Upgrade](step-21-splunk-enterprise-upgrade.md)
- [Step 22 – Post-Quantum Compatibility Assessment](step-22-post-quantum-compatibility-assessment.md)
- [Step 23 – Implementing Hybrid Post-Quantum TLS](step-23-hybrid-post-quantum-tls.md)

## Error Message

### Failure 1 – TLS Protocol Version Error

I initially established a standard TLS connection from the Proxmox host to Splunk Web.

```bash
openssl s_client \
-connect 192.168.100.12:8000 \
-servername splunk-server \
-brief </dev/null
```

The connection successfully negotiated TLS 1.2 using classical elliptic-curve key exchange.

```text
CONNECTION ESTABLISHED
Protocol version: TLSv1.2
Ciphersuite: ECDHE-RSA-AES256-GCM-SHA384
Peer Temp Key: ECDH, prime256v1, 256 bits
```

I then explicitly requested TLS 1.3 and the X25519MLKEM768 hybrid group.

```bash
openssl s_client \
-connect 192.168.100.12:8000 \
-servername splunk-server \
-tls1_3 \
-groups X25519MLKEM768 \
-brief </dev/null
```

The handshake failed with the following error.

```text
SSL routines:ssl3_read_bytes:tlsv1 alert protocol version
SSL alert number 70
```

![Initial TLS 1.2 baseline and protocol version failure](Error-09/01-tls-protocol-version-failure.png)

The original Splunk Web deployment did not accept the requested TLS 1.3 connection.

### Failure 2 – TLS Handshake Failure

Following the upgrade to Splunk Enterprise 10.4.7, I repeated the initial connection test.

The upgraded server successfully negotiated TLS 1.3.

```text
CONNECTION ESTABLISHED
Protocol version: TLSv1.3
Ciphersuite: TLS_AES_256_GCM_SHA384
Peer Temp Key: ECDH, prime256v1, 256 bits
```

I independently confirmed TLS 1.3 support by explicitly restricting the connection to that protocol version.

```bash
openssl s_client \
-connect 192.168.100.12:8000 \
-servername splunk-server \
-tls1_3 \
-brief </dev/null
```

The connection completed successfully.

However, when I repeated the hybrid post-quantum handshake test, I encountered a different error.

```bash
openssl s_client \
-connect 192.168.100.12:8000 \
-servername splunk-server \
-tls1_3 \
-groups X25519MLKEM768 \
-brief </dev/null
```

```text
SSL routines:ssl3_read_bytes:sslv3 alert handshake failure
SSL alert number 40
```

![Successful TLS 1.3 negotiation followed by hybrid handshake failure](Step-22/01-tls13-post-quantum-handshake-testing.png)

The change in error messages provided a new direction for troubleshooting.

TLS 1.3 was operational, but the connection still failed when restricted to the requested hybrid cryptographic group.

## Investigation

1. **Verified the upgraded application and cryptographic library.**

   I checked the installed Splunk Enterprise version.

   ```bash
   sudo -u splunk /opt/splunk/bin/splunk version
   ```

   ```text
   Splunk 10.4.7 (build 9ef1278f727f)
   ```

   I then checked the OpenSSL version bundled with Splunk.

   ```bash
   sudo -u splunk /opt/splunk/bin/splunk cmd openssl version
   ```

   ```text
   OpenSSL 3.5.9 29 Sep 2026 (Library: OpenSSL 3.5.9 29 Sep 2026)
   ```

   I also verified that the systemd service was operational.

   ```bash
   systemctl status Splunkd.service --no-pager
   ```

   The service reported an active and running state.

   ![Upgraded Splunk Enterprise and bundled OpenSSL verification](Step-21/03-splunk-version-service-verification.png)

2. **Inspected the effective TLS 1.3 configuration.**

   I used Splunk's `btool` utility to identify the effective cryptographic configuration and its originating configuration file.

   ```bash
   sudo -u splunk /opt/splunk/bin/splunk \
   btool server list tls1.3 --debug
   ```

   The effective TLS configuration originated from:

   ```text
   /opt/splunk/etc/system/default/server.conf
   ```

   The default configuration contained the following settings.

   ```ini
   [tls1.3]
   cipherSuite = TLS_AES_256_GCM_SHA384:TLS_CHACHA20_POLY1305_SHA256:TLS_AES_128_GCM_SHA256
   groups = prime256v1, secp384r1, secp521r1
   ```

   All three configured groups used classical elliptic-curve cryptography.

   | Configured Group | Classification |
   |---|---|
   | prime256v1 | Classical P-256 |
   | secp384r1 | Classical P-384 |
   | secp521r1 | Classical P-521 |

   The requested X25519MLKEM768 group was absent from the effective configuration.

3. **Verified Splunk Web protocol support.**

   I inspected the effective Splunk Web configuration.

   ```bash
   sudo -u splunk /opt/splunk/bin/splunk \
   btool web list settings --debug |
   grep -Ei 'sslVersions|ecdhCurves|cipherSuite|tls1'
   ```

   Relevant configuration values:

   ```ini
   sslVersions = tls1.2, tls1.3
   ecdhCurves = prime256v1, secp384r1, secp521r1
   ```

   This confirmed that the upgraded application permitted TLS 1.3 connections.

4. **Enumerated supported cryptographic groups.**

   To determine whether the required hybrid group was available within Splunk's bundled cryptographic library, I executed the following command.

   ```bash
   sudo -u splunk /opt/splunk/bin/splunk \
   cmd openssl list -tls-groups -tls1_3
   ```

   The output included several post-quantum and hybrid cryptographic groups.

   ```text
   MLKEM512
   MLKEM768
   MLKEM1024
   SecP256r1MLKEM768
   X25519MLKEM768
   SecP384r1MLKEM1024
   ```

   The required hybrid group was available within the bundled OpenSSL library.

   ![Effective TLS configuration and supported cryptographic groups](Step-22/02-splunk-cryptographic-capability-assessment.png)

## Root Cause

The investigation identified two successive barriers to hybrid post-quantum TLS negotiation.

### Initial Protocol Compatibility

The original Splunk Enterprise 10.0.0 deployment negotiated TLS 1.2 and rejected the explicit TLS 1.3 hybrid connection with SSL alert number 70.

Following the software upgrade, TLS 1.3 negotiation succeeded.

### Cryptographic Group Configuration

The upgraded Splunk Enterprise deployment included a cryptographic library capable of supporting X25519MLKEM768.

However, the effective TLS 1.3 configuration restricted the enabled groups to classical elliptic curves.

When the OpenSSL client exclusively requested X25519MLKEM768, the client and server had no mutually enabled key exchange group.

This resulted in SSL alert number 40.

The subsequent successful handshake following the configuration change confirmed the cause of the second failure.

### Diagnostic Summary

| Diagnostic Check | Before Upgrade | After Upgrade |
|---|---|---|
| Standard TLS connection | Successful | Successful |
| Negotiated protocol | TLS 1.2 | TLS 1.3 |
| Classical key exchange | Successful | Successful |
| Hybrid library capability | Unconfirmed | Confirmed |
| Hybrid group enabled | Unconfirmed | No |
| Forced hybrid handshake | Failed | Failed |
| SSL alert number | 70 | 40 |

## Fix Applied

1. **Upgraded Splunk Enterprise.**

   I upgraded Splunk Enterprise from version 10.0.0 to 10.4.7 after completing disaster recovery preparation and software integrity verification.

   The upgraded environment successfully negotiated TLS 1.3 and included OpenSSL 3.5.9.

   The complete upgrade procedure is documented in [Step 21](step-21-splunk-enterprise-upgrade.md).

2. **Implemented a local TLS 1.3 configuration override.**

   I updated the local server configuration to include the required hybrid cryptographic group.

   Configuration file:

   ```text
   /opt/splunk/etc/system/local/server.conf
   ```

   Previous configuration:

   ```ini
   [tls1.3]
   groups = prime256v1, secp384r1, secp521r1
   ```

   Updated configuration:

   ```ini
   [tls1.3]
   groups = X25519MLKEM768, X25519, prime256v1, secp384r1, secp521r1
   ```

   I placed X25519MLKEM768 first in the group list while retaining classical compatibility options.

   I preserved the vendor-supplied default configuration by applying the override within the local configuration directory.

3. **Validated the effective configuration.**

   ```bash
   sudo -u splunk /opt/splunk/bin/splunk \
   btool server list tls1.3 --debug
   ```

   The output confirmed that the effective cryptographic group configuration originated from the local `server.conf` file.

   ```text
   /opt/splunk/etc/system/local/server.conf

   groups = X25519MLKEM768, X25519, prime256v1, secp384r1, secp521r1
   ```

   ![Corrected hybrid TLS cryptographic group configuration](Step-23/01-hybrid-tls-configuration.png)

4. **Restarted the Splunk service.**

   I restarted the native systemd service to apply the configuration changes.

   ```bash
   sudo systemctl restart Splunkd.service
   systemctl is-active Splunkd.service
   ```

   ```text
   active
   ```

   I also verified that both Windows forwarders reconnected.

   ```bash
   sudo ss -tnp | grep ':9997'
   ```

   ![Splunk service restart and Windows forwarder verification](Step-23/02-service-restart-forwarder-verification.png)

5. **Repeated the previously unsuccessful handshake test.**

   From the Proxmox host, I executed the same OpenSSL command that previously returned SSL alerts 70 and 40.

   ```bash
   openssl s_client \
   -connect 192.168.100.12:8000 \
   -servername splunk-server \
   -tls1_3 \
   -groups X25519MLKEM768 \
   -brief </dev/null
   ```

   The handshake completed successfully.

   ```text
   CONNECTION ESTABLISHED
   Protocol version: TLSv1.3
   Ciphersuite: TLS_AES_256_GCM_SHA384
   Peer certificate: CN=splunk-server, O=SplunkUser
   Hash used: SHA256
   Signature type: rsa_pss_rsae_sha256
   Verification error: unable to verify the first certificate
   Negotiated TLS1.3 group: X25519MLKEM768
   DONE
   ```

   The negotiated TLS group confirmed that the requested hybrid key exchange was operational.

   ```text
   Negotiated TLS1.3 group: X25519MLKEM768
   ```

   ![Successful forced hybrid post-quantum TLS negotiation](Step-23/04-forced-hybrid-tls-validation.png)

6. **Verified automatic hybrid negotiation.**

   I established another connection without explicitly specifying the TLS version or cryptographic group.

   ```bash
   openssl s_client \
   -connect 192.168.100.12:8000 \
   -servername splunk-server \
   -brief </dev/null
   ```

   The client and server automatically negotiated the hybrid group.

   ```text
   Protocol version: TLSv1.3
   Ciphersuite: TLS_AES_256_GCM_SHA384
   Negotiated TLS1.3 group: X25519MLKEM768
   ```

   This confirmed that hybrid key exchange was successfully negotiated during a standard connection between the tested client and server.

   ![Automatic hybrid post-quantum TLS negotiation](Step-23/03-default-hybrid-tls-negotiation.png)

## Troubleshooting Workflow

```mermaid
flowchart TD
    A["Hybrid TLS handshake fails"] --> B{"SSL alert"}
    B -->|70| C["Investigate protocol compatibility"]
    C --> D["Upgrade Splunk Enterprise"]
    D --> E["Confirm TLS 1.3 negotiation"]
    E --> F["Repeat hybrid handshake"]
    F --> G["SSL alert 40"]
    B -->|40| G
    G --> H["Inspect effective TLS groups"]
    H --> I["Verify OpenSSL group support"]
    I --> J["Enable X25519MLKEM768"]
    J --> K["Restart Splunk"]
    K --> L["Verify hybrid negotiation"]
```

## Result

Successfully resolved both TLS handshake failures and established hybrid post-quantum key exchange between the Proxmox OpenSSL client and Splunk Web.

| Validation Check | Result |
|---|---|
| TLS protocol version failure | Resolved |
| SSL alert number 70 | Resolved |
| SSL alert number 40 | Resolved |
| TLS 1.3 negotiation | Passed |
| Hybrid group library support | Confirmed |
| Hybrid configuration override | Passed |
| Forced X25519MLKEM768 negotiation | Passed |
| Automatic X25519MLKEM768 negotiation | Passed |
| Splunk service availability | Passed |
| Windows forwarder reconnection | Passed |

### Remaining Certificate Trust Issue

The successful hybrid handshake continued to produce the following certificate verification errors.

```text
verify error:num=20:unable to get local issuer certificate
verify error:num=21:unable to verify the first certificate
```

I tracked these errors as a separate certificate authentication issue.

The subsequent remediation involved establishing a private Certificate Authority, issuing a custom TLS server certificate, and validating the resulting trust relationship.

Related remediation:

- [Error 10 – Splunk Certificate Trust Failure](error-10-splunk-certificate-trust-failure.md)
- [Step 24 – Private PKI Deployment](step-24-private-pki-deployment.md)
- [Step 25 – Deploying Custom TLS Certificates](step-25-splunk-custom-tls-certificates.md)
- [Step 26 – Post-Quantum Browser Validation](step-26-post-quantum-browser-validation.md)

## Lesson Learned

This troubleshooting process demonstrated the importance of isolating individual components of a TLS handshake when diagnosing cryptographic compatibility failures.

I initially encountered a protocol version failure. After upgrading Splunk Enterprise, the change in SSL alert behavior allowed me to investigate cryptographic group negotiation independently.

I learned to evaluate four separate aspects of a TLS implementation.

- **Protocol support:** Whether both endpoints can negotiate the required TLS version.
- **Library capability:** Whether the cryptographic implementation supports the requested algorithm.
- **Application configuration:** Whether the required cryptographic group is enabled.
- **Network negotiation:** Whether the client and server successfully negotiate the intended group during a live connection.

Repeating the same failed connection test after each corrective action allowed me to verify the effect of each change.

I also learned that successful hybrid key exchange and certificate authentication are separate validation requirements. Resolving the handshake failure established hybrid post-quantum key exchange while leaving certificate trust as the next remediation task.

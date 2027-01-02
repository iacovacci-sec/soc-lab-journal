# Step 22 – Post-Quantum Compatibility Assessment

## Context (what I was doing)

Following the successful upgrade of Splunk Enterprise from version 10.0.0 to 10.4.7, I assessed whether the upgraded environment supported TLS 1.3 and hybrid post-quantum key exchange.

The previous cryptographic assessment established that Splunk Web negotiated TLS 1.2 and failed when attempting to establish a TLS 1.3 hybrid post-quantum connection.

The upgrade introduced OpenSSL 3.5.9, providing an opportunity to investigate the availability of post-quantum cryptographic algorithms within Splunk's bundled cryptographic library.

My objective was to determine whether hybrid post-quantum key exchange was supported, enabled, and successfully negotiated before making additional configuration changes.

### Environment

| Component | Configuration |
|---|---|
| Hypervisor | Proxmox VE |
| Virtual Machine | 104 – Splunk-Server |
| Operating System | Ubuntu Server 22.04.5 LTS |
| Splunk Enterprise | 10.4.7 |
| Bundled OpenSSL | 3.5.9 |
| Target IP Address | 192.168.100.12 |
| Target Port | 8000 |
| Target Protocol | TLS 1.3 |
| Target Key Exchange | X25519MLKEM768 |

### Related Documentation

- [Step 16 – Cryptographic Security Baseline](step-16-cryptographic-security-baseline.md)
- [Step 21 – Splunk Enterprise Upgrade](step-21-splunk-enterprise-upgrade.md)

## Actions Taken

1. **Established a post-upgrade TLS baseline.**

   From the Proxmox host, I initiated an HTTPS connection to Splunk Web using OpenSSL to determine which cryptographic parameters were negotiated by default.

   ```bash
   openssl s_client \
   -connect 192.168.100.12:8000 \
   -servername splunk-server \
   -brief </dev/null
   ```

   The connection successfully negotiated TLS 1.3.

   ```text
   CONNECTION ESTABLISHED
   Protocol version: TLSv1.3
   Ciphersuite: TLS_AES_256_GCM_SHA384
   Hash used: SHA256
   Signature type: rsa_pss_rsae_sha256
   Peer Temp Key: ECDH, prime256v1, 256 bits
   ```

   The negotiated cryptographic parameters were recorded.

   | Parameter | Negotiated Value |
   |---|---|
   | Protocol | TLS 1.3 |
   | Cipher Suite | TLS_AES_256_GCM_SHA384 |
   | Symmetric Encryption | AES-256-GCM |
   | Key Exchange | ECDH |
   | Elliptic Curve | prime256v1 (P-256) |
   | Signature Scheme | RSA-PSS with SHA-256 |
   | Hybrid Post-Quantum Exchange | No |

   Although TLS 1.3 was operational, the connection continued to use classical elliptic-curve key exchange.

2. **Explicitly tested TLS 1.3 compatibility.**

   I restricted the connection to TLS 1.3 to independently confirm protocol support.

   ```bash
   openssl s_client \
   -connect 192.168.100.12:8000 \
   -servername splunk-server \
   -tls1_3 \
   -brief </dev/null
   ```

   The connection successfully established using the same cipher suite and elliptic curve.

   ```text
   CONNECTION ESTABLISHED
   Protocol version: TLSv1.3
   Ciphersuite: TLS_AES_256_GCM_SHA384
   Peer Temp Key: ECDH, prime256v1, 256 bits
   ```

   This confirmed that Splunk Web supported TLS 1.3 following the upgrade.

3. **Attempted hybrid post-quantum key exchange.**

   I restricted the client to the `X25519MLKEM768` hybrid cryptographic group.

   This group combines two cryptographic mechanisms.

   | Component | Purpose |
   |---|---|
   | X25519 | Classical elliptic-curve key agreement |
   | ML-KEM-768 | Post-quantum key encapsulation |
   | X25519MLKEM768 | Hybrid key establishment incorporating both mechanisms |

   I executed the following command from the Proxmox host.

   ```bash
   openssl s_client \
   -connect 192.168.100.12:8000 \
   -servername splunk-server \
   -tls1_3 \
   -groups X25519MLKEM768 \
   -brief </dev/null
   ```

   The handshake failed.

   ```text
   ssl/tls alert handshake failure
   SSL alert number 40
   ```

   The server supported TLS 1.3 but failed to negotiate the requested hybrid post-quantum group.

   ![TLS 1.3 baseline and failed hybrid post-quantum handshake](Step-22/01-tls13-post-quantum-handshake-testing.png)

4. **Inspected the effective Splunk TLS configuration.**

   I used Splunk's `btool` utility to identify the active TLS 1.3 configuration and determine which configuration files supplied the effective settings.

   ```bash
   sudo -u splunk /opt/splunk/bin/splunk btool server list tls1.3 --debug
   ```

   The effective configuration originated from the default `server.conf` file.

   ```text
   /opt/splunk/etc/system/default/server.conf
   ```

   The following cryptographic groups were configured.

   ```ini
   [tls1.3]
   cipherSuite = TLS_AES_256_GCM_SHA384:TLS_CHACHA20_POLY1305_SHA256:TLS_AES_128_GCM_SHA256
   groups = prime256v1, secp384r1, secp521r1
   ```

   All three configured groups used classical elliptic-curve cryptography.

   | Configured Group | Classification |
   |---|---|
   | prime256v1 | Classical – P-256 |
   | secp384r1 | Classical – P-384 |
   | secp521r1 | Classical – P-521 |

   The effective TLS 1.3 configuration did not include any hybrid post-quantum groups.

5. **Inspected Splunk Web protocol settings.**

   I reviewed the effective Splunk Web configuration to determine which TLS versions and elliptic curves were enabled.

   ```bash
   sudo -u splunk /opt/splunk/bin/splunk btool web list settings --debug |
   grep -Ei 'sslVersions|ecdhCurves|cipherSuite|tls1'
   ```

   The relevant settings were:

   ```ini
   sslVersions = tls1.2, tls1.3
   ecdhCurves = prime256v1, secp384r1, secp521r1
   ```

   I also inspected the default TLS 1.3 configuration directly.

   ```bash
   sudo grep -A 15 '^\[tls1.3\]' \
   /opt/splunk/etc/system/default/server.conf
   ```

   These checks confirmed that TLS 1.3 was enabled and that the default TLS group configuration contained only classical cryptographic groups.

6. **Enumerated supported cryptographic groups within Splunk's bundled OpenSSL library.**

   To determine whether the handshake failure resulted from unavailable cryptographic functionality or application configuration, I queried Splunk's bundled OpenSSL installation.

   ```bash
   sudo -u splunk /opt/splunk/bin/splunk cmd openssl list -tls-groups -tls1_3
   ```

   The output included the following post-quantum and hybrid cryptographic groups.

   | Cryptographic Group | Classification |
   |---|---|
   | MLKEM512 | Post-quantum |
   | MLKEM768 | Post-quantum |
   | MLKEM1024 | Post-quantum |
   | SecP256r1MLKEM768 | Hybrid post-quantum |
   | X25519MLKEM768 | Hybrid post-quantum |
   | SecP384r1MLKEM1024 | Hybrid post-quantum |

   The presence of `X25519MLKEM768` confirmed that the bundled OpenSSL library exposed the required hybrid cryptographic group.

   ![Splunk TLS configuration and supported post-quantum cryptographic groups](Step-22/02-splunk-cryptographic-capability-assessment.png)

## Findings

The assessment identified a discrepancy between the cryptographic capabilities available within Splunk's bundled OpenSSL library and the cryptographic groups enabled in Splunk's effective configuration.

| Assessment | Result |
|---|---|
| Default TLS 1.3 negotiation | Successful |
| Explicit TLS 1.3 negotiation | Successful |
| Classical ECDH key exchange | Successful |
| ML-KEM availability | Confirmed |
| X25519MLKEM768 library availability | Confirmed |
| X25519MLKEM768 enabled in TLS group configuration | No |
| Forced hybrid post-quantum handshake | Failed |
| Certificate chain verification | Failed |

The absence of `X25519MLKEM768` from the configured TLS 1.3 groups provided a likely explanation for the failed hybrid handshake and identified the next configuration change to test.

### Certificate Trust Findings

During testing, OpenSSL also reported the following certificate verification errors.

```text
verify error:num=20:unable to get local issuer certificate
verify error:num=21:unable to verify the first certificate
```

Although the classical TLS connections successfully established, the client could not validate the server's certificate chain.

I recorded this as a separate certificate trust issue requiring remediation through the planned private Public Key Infrastructure deployment.

## Pre-Upgrade and Post-Upgrade Comparison

| Security Component | Before Upgrade | After Upgrade |
|---|---|---|
| Splunk Enterprise | 10.0.0 | 10.4.7 |
| Negotiated TLS Version | TLS 1.2 | TLS 1.3 |
| Negotiated Cipher Suite | ECDHE-RSA-AES256-GCM-SHA384 | TLS_AES_256_GCM_SHA384 |
| Hybrid Handshake | Failed | Failed |
| TLS Alert Number | 70 | 40 |
| Post-Quantum Library Capability | Unconfirmed | Confirmed |
| Active Hybrid Key Exchange | No | No |

The change in handshake behavior demonstrated progress toward post-quantum compatibility. The upgraded server successfully negotiated TLS 1.3, allowing further investigation into hybrid key exchange configuration.

## Result

Successfully established a post-upgrade cryptographic baseline and confirmed that Splunk Enterprise 10.4.7 included the cryptographic functionality required to test hybrid post-quantum key exchange.

The assessment established that:

- TLS 1.3 was operational.
- Splunk continued to negotiate classical elliptic-curve key exchange.
- The bundled OpenSSL library supported ML-KEM algorithms.
- The required hybrid group was absent from the effective TLS 1.3 configuration.
- Hybrid post-quantum negotiation remained unsuccessful.
- Certificate trust remediation remained outstanding.

No configuration changes were made during this assessment.

The next phase would involve implementing a local TLS configuration override and validating hybrid post-quantum key exchange.

## Lesson Learned

Upgrading software to a version containing post-quantum cryptographic capabilities does not automatically enable those capabilities.

I learned to evaluate cryptographic readiness across three distinct areas.

- **Library support:** Which cryptographic algorithms are available?
- **Application configuration:** Which algorithms are enabled?
- **Network negotiation:** Which algorithms are actually used during a connection?

This assessment reinforced the importance of validating security controls through observed network behavior, configuration inspection, and cryptographic library enumeration.

It also demonstrated that protocol versions, key exchange mechanisms, symmetric encryption, and certificate authentication must be evaluated independently when assessing post-quantum readiness.

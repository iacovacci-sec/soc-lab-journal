# Step 23 – Implementing Hybrid Post-Quantum TLS

## Context (what I was doing)

Following the post-quantum compatibility assessment, I confirmed that Splunk Enterprise 10.4.7 and its bundled OpenSSL 3.5.9 library supported hybrid post-quantum cryptographic groups.

However, the default Splunk TLS 1.3 configuration only enabled classical elliptic-curve groups, resulting in a failed handshake when explicitly requesting X25519MLKEM768.

My objective was to enable hybrid post-quantum key exchange for Splunk Web, preserve classical compatibility options, and verify successful negotiation through independent network testing.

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
| Protocol | TLS 1.3 |
| Hybrid Cryptographic Group | X25519MLKEM768 |

### Related Documentation

- [Step 16 – Cryptographic Security Baseline](step-16-cryptographic-security-baseline.md)
- [Step 21 – Splunk Enterprise Upgrade](step-21-splunk-enterprise-upgrade.md)
- [Step 22 – Post-Quantum Compatibility Assessment](step-22-post-quantum-compatibility-assessment.md)

## Actions Taken

1. **Implemented a local TLS 1.3 configuration override.**

   I modified the local Splunk server configuration to include hybrid post-quantum key exchange while retaining classical cryptographic groups.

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

   I placed X25519MLKEM768 first in the configured group list and retained classical groups to accommodate clients without hybrid key exchange support.

   | Cryptographic Group | Classification |
   |---|---|
   | X25519MLKEM768 | Hybrid post-quantum |
   | X25519 | Classical elliptic-curve |
   | prime256v1 | Classical elliptic-curve (P-256) |
   | secp384r1 | Classical elliptic-curve (P-384) |
   | secp521r1 | Classical elliptic-curve (P-521) |

   Using the local configuration directory preserved the vendor-supplied default configuration.

2. **Validated the effective TLS configuration.**

   I used Splunk's `btool` utility to verify that the local configuration override was recognized.

   ```bash
   sudo -u splunk /opt/splunk/bin/splunk btool server list tls1.3 --debug
   ```

   The effective configuration confirmed that the cryptographic group settings originated from the local `server.conf` file.

   ```text
   /opt/splunk/etc/system/local/server.conf
   [tls1.3]

   groups = X25519MLKEM768, X25519, prime256v1, secp384r1, secp521r1
   ```

   The existing TLS 1.3 cipher suites remained unchanged.

   ```text
   TLS_AES_256_GCM_SHA384
   TLS_CHACHA20_POLY1305_SHA256
   TLS_AES_128_GCM_SHA256
   ```

   ![Effective hybrid post-quantum TLS configuration](Step-23/01-hybrid-tls-configuration.png)

3. **Restarted Splunk and verified forwarder connectivity.**

   I restarted the systemd-managed Splunk service to apply the updated cryptographic configuration.

   ```bash
   sudo systemctl restart Splunkd.service
   ```

   I then verified the service state.

   ```bash
   systemctl is-active Splunkd.service
   ```

   ```text
   active
   ```

   I inspected established TCP connections on the Splunk receiving port.

   ```bash
   sudo ss -tnp | grep ':9997'
   ```

   Both Windows forwarders successfully reconnected.

   | Source | IP Address | Destination Port | Status |
   |---|---|---|---|
   | Windows Server – Domain Controller | 192.168.100.10 | 9997 | Established |
   | Windows 10 Client | 192.168.100.11 | 9997 | Established |

   ![Splunk service restart and forwarder connectivity verification](Step-23/02-service-restart-forwarder-verification.png)

4. **Verified automatic hybrid post-quantum TLS negotiation.**

   From the Proxmox host, I initiated a new connection to Splunk Web without explicitly specifying a TLS version or cryptographic group.

   ```bash
   openssl s_client \
   -connect 192.168.100.12:8000 \
   -servername splunk-server \
   -brief </dev/null
   ```

   The connection successfully negotiated the following cryptographic parameters.

   ```text
   CONNECTION ESTABLISHED
   Protocol version: TLSv1.3
   Ciphersuite: TLS_AES_256_GCM_SHA384
   Peer certificate: CN=splunk-server, O=SplunkUser
   Hash used: SHA256
   Signature type: rsa_pss_rsae_sha256
   Negotiated TLS1.3 group: X25519MLKEM768
   DONE
   ```

   The most significant result was:

   ```text
   Negotiated TLS1.3 group: X25519MLKEM768
   ```

   This confirmed that the tested client and server automatically negotiated hybrid post-quantum key exchange without requiring an explicit client-side group selection.

   ![Automatic hybrid post-quantum TLS negotiation](Step-23/03-default-hybrid-tls-negotiation.png)

5. **Explicitly validated hybrid post-quantum key exchange.**

   I repeated the previously unsuccessful handshake test from Step 22, restricting the client to TLS 1.3 and X25519MLKEM768.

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
   Hash used: SHA256
   Signature type: rsa_pss_rsae_sha256
   Negotiated TLS1.3 group: X25519MLKEM768
   DONE
   ```

   Restricting the client to a single hybrid group eliminated the possibility of silently negotiating an alternative classical group during this test.

   The previous SSL alert number 40 was no longer present.

   ![Explicit hybrid post-quantum TLS handshake validation](Step-23/04-forced-hybrid-tls-validation.png)

## Cryptographic Architecture

The successfully negotiated TLS connection incorporated the following cryptographic components.

| Component | Algorithm | Function |
|---|---|---|
| Transport Protocol | TLS 1.3 | Secure transport |
| Classical Key Agreement | X25519 | Elliptic-curve key agreement |
| Post-Quantum Key Encapsulation | ML-KEM-768 | Post-quantum key establishment |
| Hybrid Group | X25519MLKEM768 | Combined key establishment |
| Symmetric Encryption | AES-256-GCM | Confidentiality and integrity |
| Cipher Suite Hash | SHA-384 | TLS 1.3 key derivation |
| Handshake Signature | RSA-PSS with SHA-256 | Classical authentication signature |

### Hybrid Key Exchange

X25519MLKEM768 combines classical elliptic-curve cryptography with a post-quantum key encapsulation mechanism.

- **X25519** provides classical elliptic-curve key agreement.
- **ML-KEM-768** provides a lattice-based post-quantum key encapsulation mechanism.
- **TLS 1.3** incorporates both shared secrets into its key establishment process.

This hybrid approach addresses the risk of adversaries collecting encrypted communications today and attempting to decrypt them in the future using sufficiently capable quantum computers.

This threat model is commonly referred to as **Harvest Now, Decrypt Later (HNDL)**.

## Before and After Comparison

| Security Component | Before Configuration | After Configuration |
|---|---|---|
| Splunk Enterprise | 10.4.7 | 10.4.7 |
| Bundled OpenSSL | 3.5.9 | 3.5.9 |
| TLS Version | TLS 1.3 | TLS 1.3 |
| Cipher Suite | TLS_AES_256_GCM_SHA384 | TLS_AES_256_GCM_SHA384 |
| Negotiated Group | prime256v1 | X25519MLKEM768 |
| Classical Key Agreement | P-256 | X25519 |
| Post-Quantum Key Encapsulation | None | ML-KEM-768 |
| Forced Hybrid Handshake | Failed | Successful |
| Automatic Hybrid Negotiation | No | Yes |
| Certificate Chain Verification | Failed | Failed |

## Outstanding Security Findings

Although hybrid post-quantum key exchange was successfully implemented, OpenSSL continued to report certificate verification errors.

```text
verify error:num=20:unable to get local issuer certificate
verify error:num=21:unable to verify the first certificate
```

The connection successfully established encrypted communication, but the client could not validate the server's certificate chain.

Additionally, the handshake continued to use RSA-PSS for authentication, which remained a classical cryptographic mechanism.

The implementation therefore achieved hybrid post-quantum key establishment while retaining classical authentication.

The following items remained outstanding:

- Establish a trusted private certificate authority.
- Issue a custom server certificate with appropriate Subject Alternative Names.
- Deploy the custom certificate to Splunk Web.
- Validate certificate trust and server identity.
- Verify hybrid key exchange through a web browser.
- Independently test classical client fallback compatibility.

## Result

Successfully implemented and validated hybrid post-quantum TLS 1.3 key exchange on the Splunk Web interface.

| Validation Check | Result |
|---|---|
| Local TLS configuration override | Passed |
| Effective configuration verification | Passed |
| Splunk service restart | Passed |
| Windows forwarder connectivity | Passed |
| TLS 1.3 negotiation | Passed |
| Automatic X25519MLKEM768 negotiation | Passed |
| Explicit X25519MLKEM768 negotiation | Passed |
| Previous handshake failure resolved | Passed |
| Certificate chain verification | Outstanding |
| Post-quantum authentication | Not implemented |
| Classical fallback compatibility | Pending validation |

The implementation demonstrated successful hybrid post-quantum key exchange between the Proxmox OpenSSL client and Splunk Web over TCP port 8000.

The scope of this validation was limited to Splunk Web. Post-quantum protection of forwarder traffic and other Splunk management interfaces was not established by these tests.

## Lesson Learned

Implementing post-quantum cryptography requires evaluating application configuration, cryptographic library capabilities, and actual network negotiation.

I learned that TLS 1.3 support alone does not guarantee post-quantum key exchange and that the negotiated cryptographic group must be independently verified.

I also learned that key establishment, symmetric encryption, certificate trust, and digital signatures represent distinct components of a secure TLS deployment.

Successfully implementing hybrid key exchange addressed one component of the post-quantum migration while identifying the remaining authentication and certificate management requirements.

The next phase would focus on establishing a private Public Key Infrastructure and deploying trusted certificates to Splunk Web.

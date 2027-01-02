# Step 25 – Deploying Custom TLS Certificates to Splunk Web

## Context (what I was doing)

After establishing a private Public Key Infrastructure (PKI) and issuing a custom TLS server certificate, I proceeded with deploying the certificate to Splunk Web.

During previous testing, Splunk successfully negotiated hybrid post-quantum key exchange using X25519MLKEM768. However, the client was unable to establish certificate trust using the existing Splunk certificate.

My objective was to replace the existing Splunk Web certificate with a certificate issued by my private SOC Lab Root Certificate Authority, validate server identity, and preserve the existing hybrid post-quantum TLS configuration.

### Environment

| Component | Configuration |
|---|---|
| Hypervisor | Proxmox VE |
| Virtual Machine | 104 – Splunk-Server |
| Operating System | Ubuntu Server 22.04.5 LTS |
| Splunk Enterprise | 10.4.7 |
| Bundled OpenSSL | 3.5.9 |
| Server IP Address | 192.168.100.12 |
| Splunk Web Port | 8000 |
| Certificate Authority | Iacovacci SOC Lab Root CA |
| Server Certificate | splunk-web.crt |
| Server Private Key | splunk-web.key |
| Hybrid Cryptographic Group | X25519MLKEM768 |

### Related Documentation

- [Step 22 – Post-Quantum Compatibility Assessment](step-22-post-quantum-compatibility-assessment.md)
- [Step 23 – Implementing Hybrid Post-Quantum TLS](step-23-hybrid-post-quantum-tls.md)
- [Step 24 – Private PKI Deployment](step-24-private-pki-deployment.md)

## Actions Taken

1. **Transferred the signed server certificate and Root CA certificate.**

   I transferred the newly issued server certificate and public Root CA certificate from my macOS management workstation to the Splunk server through the Proxmox jump host.

   The following files were transferred.

   | File | Purpose | Size |
   |---|---|---|
   | `splunk-web.crt` | Signed TLS server certificate | 2,021 bytes |
   | `soc-lab-ca.crt` | Public Root CA certificate | 1,891 bytes |

   The Root CA private key remained on the management workstation, and the server private key remained on the Splunk server.

   I recorded SHA-256 checksums for both certificate files to support transfer integrity verification.

   Both transfers completed successfully.

   ```text
   splunk-web.crt    100% 2021
   soc-lab-ca.crt    100% 1891

   ===== TRANSFER COMPLETE =====
   ```

   ![Signed server certificate and Root CA certificate transfer](Step-25/01-certificate-transfer.png)

2. **Installed and validated the certificate files.**

   On the Splunk server, I compared the SHA-256 checksums against the values recorded on the management workstation.

   Both certificate files matched their original checksums.

   I installed the certificates within the restricted authentication directory established during the previous step.

   ```text
   /opt/splunk/etc/auth/soc-lab/
   ```

   I then performed several validation checks before modifying the active Splunk Web configuration.

   **Certificate chain verification**

   I verified that the server certificate could be validated using the private SOC Lab Root CA certificate.

   ```text
   ===== CERTIFICATE CHAIN =====
   /opt/splunk/etc/auth/soc-lab/splunk-web.crt: OK
   ```

   **IP address validation**

   I validated the certificate against its intended IP identities.

   | IP Address | Purpose | Result |
   |---|---|---|
   | 192.168.100.12 | Internal server access | Passed |
   | 127.0.0.1 | Loopback and SSH tunnel access | Passed |

   **Private key verification**

   I confirmed that the issued server certificate corresponded to the private key generated on the Splunk server.

   ```text
   ===== PRIVATE KEY MATCH =====
   PRIVATE KEY AND CERTIFICATE MATCH
   ```

   **File permission verification**

   I inspected the ownership and permissions of the authentication directory contents.

   | File | Owner | Group | Permissions |
   |---|---|---|---|
   | `soc-lab-ca.crt` | splunk | splunk | 644 |
   | `splunk-web.crt` | splunk | splunk | 644 |
   | `splunk-web.csr` | splunk | splunk | 664 |
   | `splunk-web.key` | splunk | splunk | 600 |

   The server private key retained owner-only read and write permissions.

   ```text
   ===== ALL CERTIFICATE CHECKS PASSED =====
   ```

   ![Certificate installation, chain validation, private key matching and file permissions](Step-25/02-certificate-installation-validation.png)

3. **Backed up the existing Splunk Web configuration.**

   Before modifying the active TLS configuration, I created a backup of the existing `web.conf` file.

   Original configuration:

   ```text
   /opt/splunk/etc/system/local/web.conf
   ```

   Backup location:

   ```text
   /root/splunk-pre-upgrade/web.conf.pre-custom-ca
   ```

   This provided a configuration-level rollback option if the custom certificate deployment prevented Splunk Web from starting correctly.

4. **Configured Splunk Web to use the custom TLS certificate.**

   I updated the local `web.conf` file to reference the newly installed server certificate and its corresponding private key.

   ```ini
   [settings]
   enableSplunkWebSSL = true
   httpport = 8000
   privKeyPath = /opt/splunk/etc/auth/soc-lab/splunk-web.key
   serverCert = /opt/splunk/etc/auth/soc-lab/splunk-web.crt
   ```

   The relevant configuration parameters were:

   | Parameter | Purpose |
   |---|---|
   | `enableSplunkWebSSL` | Enables HTTPS for Splunk Web |
   | `httpport` | Defines the Splunk Web listening port |
   | `privKeyPath` | Specifies the server private key |
   | `serverCert` | Specifies the signed server certificate |

   I retained the existing HTTPS configuration and listening port.

5. **Validated the effective Splunk configuration.**

   I used Splunk's `btool` utility to check for configuration errors.

   ```bash
   sudo -u splunk /opt/splunk/bin/splunk btool check
   ```

   The configuration check returned no errors.

   I then inspected the effective Splunk Web settings.

   ```bash
   sudo -u splunk /opt/splunk/bin/splunk \
   btool web list settings --debug |
   grep -E '(serverCert|privKeyPath|enableSplunkWebSSL|httpport|sslVersions) ='
   ```

   The effective configuration confirmed that Splunk recognized the custom certificate and private key paths.

   ```ini
   enableSplunkWebSSL = true
   httpport = 8000
   privKeyPath = /opt/splunk/etc/auth/soc-lab/splunk-web.key
   serverCert = /opt/splunk/etc/auth/soc-lab/splunk-web.crt
   sslVersions = tls1.2, tls1.3
   ```

   I also verified that the hybrid post-quantum configuration implemented during Step 23 remained intact.

   ```bash
   sudo -u splunk /opt/splunk/bin/splunk \
   btool server list tls1.3 --debug
   ```

   ```ini
   [tls1.3]
   groups = X25519MLKEM768, X25519, prime256v1, secp384r1, secp521r1
   ```

   The local TLS configuration continued to include the hybrid post-quantum group.

   I additionally verified that the active configuration and backup retained restrictive file permissions.

   | File | Permissions |
   |---|---|
   | web.conf | 600 |
   | web.conf.pre-custom-ca | 600 |

   ![Effective Splunk Web certificate configuration and preserved hybrid TLS settings](Step-25/03-splunk-web-tls-configuration.png)

6. **Restarted Splunk and verified service availability.**

   I restarted the systemd-managed Splunk service to apply the certificate configuration.

   ```bash
   sudo systemctl restart Splunkd.service
   ```

   I verified the service state.

   ```bash
   systemctl is-active Splunkd.service
   ```

   ```text
   active
   ```

   I also checked the Splunk daemon using the dedicated service account.

   ```bash
   sudo -u splunk /opt/splunk/bin/splunk status
   ```

   ```text
   splunkd is running (PID: 61543).
   splunk helpers are running.
   ```

   I inspected the listening ports.

   ```bash
   sudo ss -lntp | grep -E ':(8000|8089|9997)\b'
   ```

   | Port | Service | Status |
   |---|---|---|
   | 8000 | Splunk Web | Listening |
   | 8089 | Splunk Management | Listening |
   | 9997 | Splunk Forwarder Receiver | Listening |

   I confirmed that the expected listening ports were available following the service restart.

7. **Validated certificate trust, server identity, and hybrid post-quantum TLS negotiation.**

   I performed a local TLS connection test using Splunk's bundled OpenSSL library.

   I explicitly supplied the private Root CA certificate, required certificate verification to succeed, and validated the loopback IP address against the server certificate.

   ```bash
   sudo -u splunk /opt/splunk/bin/splunk cmd openssl s_client \
   -connect 127.0.0.1:8000 \
   -servername splunk-server \
   -CAfile /opt/splunk/etc/auth/soc-lab/soc-lab-ca.crt \
   -verify_return_error \
   -verify_ip 127.0.0.1 \
   -tls1_3 \
   -groups X25519MLKEM768 \
   -brief </dev/null
   ```

   The following parameters controlled the validation process.

   | Parameter | Purpose |
   |---|---|
   | `-connect` | Specifies the target address and port |
   | `-servername` | Supplies the TLS Server Name Indication |
   | `-CAfile` | Supplies the trusted Root CA certificate |
   | `-verify_return_error` | Aborts the connection if certificate verification fails |
   | `-verify_ip` | Validates the specified IP identity against the certificate |
   | `-tls1_3` | Requires TLS 1.3 |
   | `-groups` | Restricts negotiation to the specified hybrid group |
   | `-brief` | Displays a concise handshake summary |

   The connection completed successfully.

   ```text
   CONNECTION ESTABLISHED
   Protocol version: TLSv1.3
   Ciphersuite: TLS_AES_256_GCM_SHA384
   Peer certificate: O=Iacovacci SOC Lab, CN=splunk-server
   Hash used: SHA256
   Signature type: rsa_pss_rsae_sha256
   Verification: OK
   Negotiated TLS1.3 group: X25519MLKEM768
   DONE
   ```

   Two results confirmed the primary objectives of the deployment.

   ```text
   Verification: OK
   Negotiated TLS1.3 group: X25519MLKEM768
   ```

   The client successfully validated the server certificate against the supplied Root CA, verified the loopback IP identity, and negotiated hybrid post-quantum key exchange within the same TLS session.

   ![Successful authenticated hybrid post-quantum TLS connection and service verification](Step-25/04-authenticated-hybrid-tls-verification.png)

## Before and After Comparison

| Security Component | Before Deployment | After Deployment |
|---|---|---|
| Certificate Organization | SplunkUser | Iacovacci SOC Lab |
| Certificate Issuer | SplunkCommonCA | Iacovacci SOC Lab Root CA |
| Certificate Management | Vendor-provided | Private PKI |
| Certificate Chain Verification | Failed | Passed with supplied Root CA |
| Loopback IP Identity Verification | Unverified | Passed |
| TLS Version | TLS 1.3 | TLS 1.3 |
| Cipher Suite | TLS_AES_256_GCM_SHA384 | TLS_AES_256_GCM_SHA384 |
| Hybrid Key Exchange | X25519MLKEM768 | X25519MLKEM768 |
| Authentication Signature | RSA-PSS | RSA-PSS |
| OpenSSL Verification Errors 20 and 21 | Present | Absent during validated test |

## Security Controls Implemented

### Certificate Trust

The custom server certificate established a verifiable relationship between the Splunk Web server and the private SOC Lab Root CA.

### Server Identity Validation

Subject Alternative Names supported certificate identity validation for the intended internal hostnames and IP addresses.

The live TLS test successfully validated the loopback address `127.0.0.1`.

### Private Key Protection

The server private key remained accessible through restrictive filesystem permissions under the dedicated Splunk service account.

The Root CA private key remained separate from the Splunk server.

### Hybrid Post-Quantum Key Exchange

The certificate deployment preserved the previously implemented X25519MLKEM768 hybrid key exchange configuration.

### Configuration Recovery

A backup of the original Splunk Web configuration was retained to support rollback if necessary.

## Cryptographic Security Architecture

| Security Function | Implementation |
|---|---|
| Transport Security | TLS 1.3 |
| Classical Key Agreement | X25519 |
| Post-Quantum Key Encapsulation | ML-KEM-768 |
| Hybrid Key Establishment | X25519MLKEM768 |
| Symmetric Encryption | AES-256-GCM |
| TLS Cipher Suite Hash | SHA-384 |
| Server Authentication | RSA-PSS with SHA-256 |
| Server Certificate Key | RSA-4096 |
| Certificate Trust | Private Root CA |
| Identity Validation | X.509 Subject Alternative Names |

The deployment combined hybrid post-quantum key establishment with conventional PKI-based server authentication.

RSA-based authentication remained classical. Post-quantum digital signatures were outside the scope of this implementation.

## Result

Successfully deployed a custom TLS server certificate to Splunk Web and validated an authenticated TLS 1.3 connection using hybrid post-quantum key exchange.

| Validation Check | Result |
|---|---|
| Certificate file transfer | Passed |
| SHA-256 transfer integrity | Passed |
| Certificate chain validation | Passed |
| Certificate IP address checks | Passed |
| Private key and certificate matching | Passed |
| Private key permissions | Passed |
| Configuration backup | Completed |
| Splunk configuration validation | Passed |
| Custom certificate deployment | Passed |
| Splunk service restart | Passed |
| Required listening ports | Passed |
| TLS 1.3 negotiation | Passed |
| Live loopback identity verification | Passed |
| X25519MLKEM768 negotiation | Passed |
| Certificate verification using supplied CA | Passed |
| Browser certificate trust | Pending validation |
| End-to-end event ingestion | Pending validation |

The certificate verification errors encountered during previous testing were resolved for the local OpenSSL connection using the explicitly supplied Root CA certificate.

Client-side browser trust and remote identity validation remained separate verification tasks.

## Lesson Learned

This deployment reinforced the importance of independently validating certificate trust, server identity, private key ownership, and cryptographic negotiation.

I learned that successful encryption alone does not establish the identity of a remote server. Certificate chain verification and identity validation are necessary to authenticate the intended endpoint.

I also developed practical experience deploying custom X.509 certificates, maintaining restrictive private key permissions, managing configuration backups, and validating security controls following a service restart.

The successful combination of private certificate authentication and hybrid post-quantum key exchange established the foundation for browser-based validation.

The next phase would involve validating the certificate trust relationship and negotiated cryptographic parameters from a remote web browser through an SSH tunnel.

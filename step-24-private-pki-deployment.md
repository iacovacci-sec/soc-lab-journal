# Step 24 – Private PKI Deployment

## Context (what I was doing)

Following the successful implementation of hybrid post-quantum TLS key exchange, I identified an outstanding certificate trust issue affecting Splunk Web.

Although the client successfully negotiated TLS 1.3 using X25519MLKEM768, OpenSSL continued to report certificate verification errors.

```text
verify error:num=20:unable to get local issuer certificate
verify error:num=21:unable to verify the first certificate
```

To address this issue, I established a private Public Key Infrastructure (PKI) for the SOC lab.

My objective was to create a dedicated Root Certificate Authority (CA), generate a server-specific private key and Certificate Signing Request (CSR), and issue a custom TLS certificate containing the appropriate server identities.

### Environment

| Component | Configuration |
|---|---|
| Certificate Authority Host | macOS |
| Certificate Authority | Iacovacci SOC Lab Root CA |
| Organization | Iacovacci SOC Lab |
| Target Server | splunk-server |
| Target Operating System | Ubuntu Server 22.04.5 LTS |
| Target Application | Splunk Enterprise 10.4.7 |
| Server IP Address | 192.168.100.12 |
| CA Key Algorithm | RSA-4096 |
| Server Key Algorithm | RSA-4096 |
| CSR Digest Algorithm | SHA-256 |
| Certificate Purpose | TLS Web Server Authentication |

### Related Documentation

- [Step 21 – Splunk Enterprise Upgrade](step-21-splunk-enterprise-upgrade.md)
- [Step 22 – Post-Quantum Compatibility Assessment](step-22-post-quantum-compatibility-assessment.md)
- [Step 23 – Implementing Hybrid Post-Quantum TLS](step-23-hybrid-post-quantum-tls.md)

## Actions Taken

1. **Established a private Root Certificate Authority.**

   I generated a dedicated RSA-4096 private key on my macOS management workstation and protected it with a passphrase.

   I then created a self-signed Root CA certificate to serve as the trust anchor for certificates issued within the SOC lab.

   The following files were generated.

   | File | Purpose |
   |---|---|
   | `ca.cnf` | Root CA configuration |
   | `soc-lab-ca.key` | Passphrase-protected Root CA private key |
   | `soc-lab-ca.crt` | Public Root CA certificate |

   I inspected the certificate subject, issuer, validity period, and SHA-256 fingerprint.

   | Certificate Attribute | Value |
   |---|---|
   | Organization | Iacovacci SOC Lab |
   | Common Name | Iacovacci SOC Lab Root CA |
   | Issuer | Iacovacci SOC Lab Root CA |
   | Key Size | 4096 bits |
   | Valid From | January 1, 2027 |
   | Valid Until | December 29, 2036 |
   | Private Key Protection | Passphrase |
   | Private Key Permissions | 600 |

   Root CA SHA-256 fingerprint:

   ```text
   79:F6:E1:DF:46:C6:A9:31:77:B9:E3:6C:C5:F5:2A:20:DB:7B:82:DF:6D:A5:AD:73:BE:4C:E3:BE:42:34:42:58
   ```

   Certificate verification completed successfully.

   ```text
   soc-lab-ca.crt: OK
   ```

   The Root CA private key remained on the management workstation, separate from the Splunk server.

   ![Private Root Certificate Authority generation and verification](Step-24/01-root-ca-generation.png)

2. **Generated a dedicated server private key and Certificate Signing Request.**

   On the Splunk server, I created a restricted directory for the custom TLS certificate and private key.

   ```bash
   DIR="/opt/splunk/etc/auth/soc-lab"

   sudo -u splunk mkdir -m 700 "$DIR"
   ```

   I generated a new RSA-4096 private key and CSR using the dedicated Splunk service account.

   ```bash
   sudo -u splunk openssl req \
   -new \
   -newkey rsa:4096 \
   -noenc \
   -sha256 \
   -keyout "$DIR/splunk-web.key" \
   -out "$DIR/splunk-web.csr" \
   -subj "/O=Iacovacci SOC Lab/CN=splunk-server" \
   -addext "subjectAltName=DNS:splunk-server,DNS:localhost,IP:192.168.100.12,IP:127.0.0.1"
   ```

   The server private key was generated without a passphrase to accommodate unattended service startup.

   I restricted access to the private key using filesystem permissions.

   ```bash
   sudo -u splunk chmod 600 "$DIR/splunk-web.key"
   ```

   The following files were created.

   | File | Purpose |
   |---|---|
   | `splunk-web.key` | Server private key |
   | `splunk-web.csr` | Certificate Signing Request |

   Generating the private key directly on the Splunk server allowed it to remain on the system where it would be used.

   ![Splunk server private key and CSR generation](Step-24/02-server-key-csr-generation.png)

3. **Verified the Certificate Signing Request and Subject Alternative Names.**

   I validated the CSR's self-signature and inspected its subject information.

   ```bash
   sudo -u splunk openssl req \
   -in "$DIR/splunk-web.csr" \
   -noout -verify -subject
   ```

   ```text
   Certificate request self-signature verify OK
   subject=O = Iacovacci SOC Lab, CN = splunk-server
   ```

   I then inspected the requested Subject Alternative Names (SANs).

   ```bash
   sudo -u splunk openssl req \
   -in "$DIR/splunk-web.csr" \
   -noout -text | grep -A 1 "Subject Alternative Name"
   ```

   The CSR contained the following identities.

   | Type | Value | Purpose |
   |---|---|---|
   | DNS | splunk-server | Internal server hostname |
   | DNS | localhost | Local hostname access |
   | IP | 192.168.100.12 | Direct internal network access |
   | IP | 127.0.0.1 | Loopback and SSH tunnel access |

   Including these identities allowed the certificate to accommodate multiple intended access methods, including local port forwarding.

   I also verified file ownership and permissions.

   ```bash
   sudo ls -lh "$DIR"
   ```

   | File | Owner | Group | Permissions |
   |---|---|---|---|
   | splunk-web.csr | splunk | splunk | 664 |
   | splunk-web.key | splunk | splunk | 600 |

   The containing directory was restricted to the Splunk service account using permission mode `700`.

   ![CSR signature, Subject Alternative Names and file permission verification](Step-24/03-csr-san-verification.png)

4. **Prepared the CSR for secure transfer.**

   I created a restricted copy of the CSR within my administrative user's home directory to facilitate transfer to the Certificate Authority workstation.

   The administrative username has been replaced with a shell variable in the documented command.

   ```bash
   sudo install -m 600 \
   -o "$(id -un)" -g "$(id -gn)" \
   /opt/splunk/etc/auth/soc-lab/splunk-web.csr \
   "$HOME/splunk-web.csr"
   ```

   I calculated the SHA-256 checksum before transferring the request.

   ```bash
   sha256sum "$HOME/splunk-web.csr"
   ```

   ```text
   b897fba7e4278d968188f565179c43d90822b1f5723a79cf7acd823282dc7bd7
   ```

   Only the Certificate Signing Request was prepared for transfer. The server private key remained within the restricted Splunk authentication directory.

   ![CSR transfer preparation and SHA-256 checksum generation](Step-24/04-csr-transfer-preparation.png)

5. **Transferred the CSR and verified its integrity.**

   I transferred the CSR to the macOS management workstation through the Proxmox jump host using SSH-based file transfer.

   After receiving the file, I calculated its SHA-256 checksum and compared it against the original checksum generated on the Splunk server.

   | Verification | Result |
   |---|---|
   | CSR transfer | Successful |
   | File size | 1,716 bytes |
   | Source SHA-256 | Recorded |
   | Destination SHA-256 | Matched |
   | Transfer integrity | Passed |

   The destination checksum matched the original value.

   ```text
   b897fba7e4278d968188f565179c43d90822b1f5723a79cf7acd823282dc7bd7
   ```

   I independently verified the CSR on the Certificate Authority workstation.

   ```bash
   openssl req \
   -in splunk-web.csr \
   -noout -verify -subject
   ```

   ```text
   verify OK
   subject=/O=Iacovacci SOC Lab/CN=splunk-server
   ```

   This confirmed that the transferred CSR matched the original file and retained a valid request signature.

   ![CSR transfer integrity and signature verification](Step-24/05-csr-transfer-integrity-verification.png)

6. **Signed and issued the Splunk Web server certificate.**

   Using the private SOC Lab Root CA, I signed the verified Certificate Signing Request and issued a dedicated server certificate.

   The resulting certificate was saved as:

   ```text
   splunk-web.crt
   ```

   I inspected the issued certificate's X.509 extensions to verify its intended purpose and server identities.

   ```text
   X509v3 Basic Constraints: critical
       CA:FALSE

   X509v3 Key Usage: critical
       Digital Signature, Key Encipherment

   X509v3 Extended Key Usage:
       TLS Web Server Authentication

   X509v3 Subject Alternative Name:
       DNS:splunk-server
       DNS:localhost
       IP Address:192.168.100.12
       IP Address:127.0.0.1
   ```

   ### Certificate Extension Validation

   | Extension | Value | Purpose |
   |---|---|---|
   | Basic Constraints | CA:FALSE | Identifies an end-entity certificate |
   | Key Usage | Digital Signature | Permits digital signatures |
   | Key Usage | Key Encipherment | Permits RSA key encipherment |
   | Extended Key Usage | TLS Web Server Authentication | Identifies the intended server authentication purpose |
   | Subject Alternative Name | Four identities | Supports hostname and IP address validation |

   I recorded the issued certificate's SHA-256 fingerprint for subsequent deployment verification.

   ```text
   AC:F9:83:79:59:18:55:53:F1:3E:99:F0:BE:27:78:D7:D4:C4:1B:DE:F1:7A:0D:64:83:83:09:55:5A:6B:21:75
   ```

   Finally, I compared the public key contained in the issued certificate against the public key contained in the original CSR.

   ```text
   PUBLIC KEYS MATCH
   ===== CERTIFICATE SIGNING COMPLETE =====
   ```

   This confirmed that the issued certificate contained the public key submitted by the Splunk server.

   ![Signed server certificate extensions and public key verification](Step-24/06-certificate-signing-validation.png)

## PKI Architecture

The resulting PKI used a single private Root CA to issue the Splunk Web server certificate.

```mermaid
flowchart TD
    A["SOC Lab Root CA"] --> B["Signs verified CSR"]
    C["Splunk Server"] --> D["Generates RSA-4096 key pair"]
    D --> E["Certificate Signing Request"]
    D --> F["Private key retained on server"]
    E --> B
    B --> G["Splunk Web certificate"]
    G --> H["Prepared for deployment"]
    F --> H
```

## Private Key Management

I maintained separation between the Certificate Authority and the application server throughout the certificate issuance process.

| Artifact | Storage Location | Access Control |
|---|---|---|
| Root CA private key | macOS management workstation | Passphrase and mode 600 |
| Root CA certificate | macOS management workstation | Mode 600 |
| Server private key | Splunk server | Mode 600 |
| Server authentication directory | Splunk server | Mode 700 |
| Certificate Signing Request | Splunk server and management workstation | Restricted transfer copy |
| Issued server certificate | macOS management workstation | Prepared for deployment |

The Root CA private key remained separate from the application server, and the Splunk server private key remained on the server throughout certificate issuance.

## Relationship to Post-Quantum Cryptography

The private PKI deployment addressed the certificate authentication and trust requirements identified during the previous TLS assessment.

The environment now contained the following cryptographic components.

| Security Function | Algorithm or Mechanism | Classification |
|---|---|---|
| Transport Protocol | TLS 1.3 | Secure transport |
| Classical Key Agreement | X25519 | Classical |
| Post-Quantum Key Encapsulation | ML-KEM-768 | Post-quantum |
| Hybrid Key Establishment | X25519MLKEM768 | Hybrid |
| Symmetric Encryption | AES-256-GCM | Symmetric |
| Root CA Key | RSA-4096 | Classical |
| Server Certificate Key | RSA-4096 | Classical |
| Certificate Management | Private PKI | Trust infrastructure |

The existing hybrid TLS implementation provided post-quantum key establishment. The newly created PKI retained classical RSA-based certificate authentication.

Post-quantum digital signatures remained outside the scope of this deployment.

## Result

Successfully established a private Public Key Infrastructure and issued a custom TLS server certificate for Splunk Web.

| Validation Check | Result |
|---|---|
| Private Root CA generation | Passed |
| Root CA passphrase protection | Confirmed |
| Root CA certificate verification | Passed |
| RSA-4096 server key generation | Passed |
| Server private key permissions | Passed |
| CSR generation | Passed |
| CSR signature verification | Passed |
| Subject Alternative Name verification | Passed |
| CSR transfer integrity | Passed |
| Certificate signing | Passed |
| Certificate extension verification | Passed |
| CSR and certificate public key comparison | Passed |
| Custom certificate deployment | Pending |
| Client certificate trust validation | Pending |
| Browser identity validation | Pending |

The private PKI was established, and the signed server certificate was ready for deployment to Splunk Web.

## Lesson Learned

Building a private Certificate Authority provided practical experience with certificate lifecycle management, asymmetric cryptography, private key protection, and trust relationships.

I learned the importance of generating private keys directly on their intended systems, validating Certificate Signing Requests before issuance, and verifying certificate extensions after signing.

I also learned how Subject Alternative Names affect server identity validation across different access methods, particularly when accessing internal services through SSH tunnels.

This implementation reinforced the distinction between encrypted communication, authenticated server identity, and post-quantum key establishment.

The next phase would involve deploying the signed certificate to Splunk Web and validating the resulting certificate chain, server identity, and hybrid TLS negotiation.

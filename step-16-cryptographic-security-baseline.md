# Step 16 – Establishing a Cryptographic Security Baseline

## Context (what I was doing)

After establishing and verifying Windows event log ingestion in my SOC lab, I began assessing the cryptographic security of my existing infrastructure in preparation for implementing post-quantum cryptography (PQC).

My first objective was to determine the existing cryptographic capabilities of Splunk Enterprise before making any configuration changes or software upgrades.

I wanted to establish a documented baseline that would allow me to compare the existing environment against future security improvements and verify whether hybrid post-quantum key exchange could be implemented.

The assessment focused on the following areas:

- Installed Splunk Enterprise and OpenSSL versions
- Existing Windows forwarder connections
- TLS protocol negotiation
- Cipher suites and key exchange algorithms
- Digital certificate configuration
- Certificate trust and validation
- Hybrid post-quantum cryptographic compatibility

## Actions Taken

1. **Established the existing software and connectivity baseline**

   I connected to my Splunk server (VM 104) and verified that both Windows machines maintained established connections to the Splunk receiving port.

   I also checked the installed system OpenSSL version and Splunk Enterprise version.

   ```bash
   sudo ss -tnp | grep ':9997'

   openssl version

   sudo /opt/splunk/bin/splunk version
   ```

   I recorded the following results.

   | Component | Configuration |
   | --- | --- |
   | Splunk Enterprise | 10.0.0 |
   | Splunk Build | e8eb0c4654f8 |
   | System OpenSSL | 3.0.2 |
   | Splunk Server | 192.168.100.12 |
   | Windows Server | 192.168.100.10 |
   | Windows Client | 192.168.100.11 |
   | Receiving Port | TCP 9997 |
   | Established Forwarder Connections | 2 |

   Both Windows machines maintained established TCP connections to the Splunk server.

   The OpenSSL version recorded during this check belonged to the operating system. Splunk's bundled OpenSSL version was not captured during this initial assessment.

   ![Splunk Enterprise version, system OpenSSL version and established Windows forwarder connections](Step-16/01-splunk-openssl-baseline.png)

2. **Inspected the existing TLS configuration**

   From my Proxmox host, I used OpenSSL to establish a connection to Splunk Web over HTTPS on port 8000.

   I allowed the client and server to negotiate their preferred cryptographic parameters without manually specifying a TLS version or key exchange group.

   ```bash
   openssl s_client \
   -connect 192.168.100.12:8000 \
   -servername splunk-server \
   -brief </dev/null
   ```

   The connection successfully negotiated the following parameters.

   | Parameter | Observed Value |
   | --- | --- |
   | Protocol | TLS 1.2 |
   | Cipher Suite | ECDHE-RSA-AES256-GCM-SHA384 |
   | Key Exchange | ECDHE |
   | Elliptic Curve | prime256v1 (P-256) |
   | Temporary Key Size | 256 bits |
   | Symmetric Encryption | AES-256-GCM |
   | Handshake Signature | RSA-PSS with SHA-256 |
   | Certificate Verification | Failed |

   The connection established an encrypted session using classical cryptographic algorithms.

   However, OpenSSL returned two certificate verification errors.

   ```text
   verify error:num=20:unable to get local issuer certificate

   verify error:num=21:unable to verify the first certificate
   ```

   These errors indicated that the OpenSSL client could not establish a trusted certificate chain for Splunk Web.

   I documented the certificate validation issue for separate investigation and remediation.

3. **Tested initial post-quantum cryptographic compatibility**

   I performed a second connection attempt from the Proxmox host, explicitly requesting TLS 1.3 and the hybrid post-quantum key exchange group `X25519MLKEM768`.

   This hybrid group combines classical X25519 key agreement with the ML-KEM-768 post-quantum key encapsulation mechanism.

   ```bash
   openssl s_client \
   -connect 192.168.100.12:8000 \
   -servername splunk-server \
   -tls1_3 \
   -groups X25519MLKEM768 \
   -brief </dev/null
   ```

   The connection failed during TLS negotiation.

   ```text
   SSL routines:ssl3_read_bytes:tlsv1 alert protocol version
   SSL alert number 70
   ```

   The server rejected the requested protocol negotiation before a hybrid key exchange could be established.

   Because I had simultaneously required TLS 1.3 and a specific hybrid key exchange group, further testing was necessary to isolate the compatibility limitation.

   This established the initial failure condition that I would use to evaluate future software upgrades and configuration changes.

   ![Successful TLS 1.2 negotiation and unsuccessful TLS 1.3 hybrid post-quantum handshake](Step-16/02-tls-handshake-pqc-testing.png)

4. **Inspected the existing Splunk Web certificate**

   I returned to the Splunk server and inspected the existing certificate to identify its subject, issuing certificate authority, validity period and signature algorithm.

   ```bash
   sudo openssl x509 \
   -in /opt/splunk/etc/auth/splunkweb/cert.pem \
   -noout -subject -issuer -dates
   ```

   I then inspected the certificate signature algorithm.

   ```bash
   sudo openssl x509 \
   -in /opt/splunk/etc/auth/splunkweb/cert.pem \
   -noout -text | grep 'Signature Algorithm'
   ```

   I recorded the following certificate information.

   | Certificate Attribute | Value |
   | --- | --- |
   | Common Name | splunk-server |
   | Organization | SplunkUser |
   | Issuing Authority | SplunkCommonCA |
   | Issuer Organization | Splunk |
   | Valid From | August 25, 2025 |
   | Valid Until | August 24, 2028 |
   | Signature Algorithm | sha256WithRSAEncryption |

   The existing certificate was within its validity period at the time of testing.

   This ruled out certificate expiration as the cause of the previously observed verification errors.

   The certificate used a classical RSA-based digital signature and was issued by the default Splunk certificate authority.

   ![Existing Splunk Web certificate subject, issuer, validity period and digital signature algorithm](Step-16/03-splunk-certificate-inspection.png)

## Result

I successfully established a pre-upgrade cryptographic security baseline for Splunk Enterprise.

The assessment identified the following conditions.

| Security Component | Baseline Result | Status |
| --- | --- | --- |
| Splunk Enterprise | 10.0.0 | Verified |
| System OpenSSL | 3.0.2 | Verified |
| Windows Forwarder Connectivity | Two established connections | Verified |
| HTTPS Connectivity | Port 8000 | Verified |
| TLS 1.2 | Successfully negotiated | Verified |
| TLS 1.3 with Hybrid Key Exchange | Protocol alert 70 | Failed |
| Classical Key Exchange | ECDHE P-256 | Verified |
| Symmetric Encryption | AES-256-GCM | Verified |
| Certificate Validity Period | Within validity period | Verified |
| Certificate Chain Validation | OpenSSL errors 20 and 21 | Failed |
| Hybrid Post-Quantum Key Exchange | Not established | Unresolved |

The assessment identified three areas requiring further investigation.

- Compatibility with newer TLS and cryptographic libraries
- Support for hybrid post-quantum key exchange
- Certificate trust and server identity validation

No changes were made to the Splunk configuration during these baseline tests.

The results provided a reference point for evaluating future upgrades, implementing hybrid post-quantum cryptography and deploying a private certificate authority within my SOC lab.

## Lesson Learned

I learned the importance of establishing a measurable security baseline before implementing cryptographic changes.

An HTTPS connection can successfully encrypt traffic while certificate validation remains unsuccessful. This demonstrated the importance of evaluating encryption, authentication and certificate trust independently.

I also learned that the cryptographic capabilities of an operating system and an application can differ when the application maintains its own bundled cryptographic libraries.

Finally, the unsuccessful hybrid post-quantum handshake demonstrated the importance of isolating individual variables during compatibility testing. Future testing would independently evaluate TLS protocol support, available cryptographic groups and negotiated key exchange algorithms.

Documenting these findings before making changes would allow me to demonstrate measurable security improvements throughout the migration process.

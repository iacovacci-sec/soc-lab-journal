# Step 26 – Post-Quantum Browser Validation

## Context (what I was doing)

Following the deployment of custom TLS certificates and the successful validation of hybrid post-quantum key exchange directly on the Splunk server, I proceeded with validating the implementation from my macOS management workstation.

Previous testing established that Splunk Web could negotiate TLS 1.3 using X25519MLKEM768 and successfully validate its custom certificate when explicitly provided with the private Root Certificate Authority.

My objective was to verify the complete HTTPS connection from a remote browser through an SSH tunnel, including certificate identity, certificate trust, application accessibility, and hybrid post-quantum key exchange.

### Environment

| Component | Configuration |
|---|---|
| Management Workstation | macOS |
| Web Browser | Brave |
| Browser Developer Tools | Chromium DevTools |
| Remote Access | Tailscale |
| Jump Host | Proxmox VE |
| Target Server | Splunk-Server |
| Splunk Enterprise | 10.4.7 |
| Target IP Address | 192.168.100.12 |
| Splunk Web Port | 8000 |
| Local Forwarded Port | 8443 |
| Certificate Authority | Iacovacci SOC Lab Root CA |
| Target TLS Version | TLS 1.3 |
| Target Hybrid Group | X25519MLKEM768 |

### Related Documentation

- [Step 22 – Post-Quantum Compatibility Assessment](step-22-post-quantum-compatibility-assessment.md)
- [Step 23 – Implementing Hybrid Post-Quantum TLS](step-23-hybrid-post-quantum-tls.md)
- [Step 24 – Private PKI Deployment](step-24-private-pki-deployment.md)
- [Step 25 – Deploying Custom TLS Certificates to Splunk Web](step-25-splunk-custom-tls-certificates.md)

## Actions Taken

1. **Established an SSH tunnel to Splunk Web.**

   I used the Proxmox host as an SSH jump point to access Splunk Web from my macOS management workstation.

   Local port forwarding allowed me to access the internal Splunk service without directly exposing its web interface to the public internet.

   The Tailscale address has been replaced with a placeholder for documentation purposes.

   ```bash
   ssh -N -o ExitOnForwardFailure=yes \
   -L 127.0.0.1:8443:192.168.100.12:8000 \
   root@<TAILSCALE_IP>
   ```

   The following SSH parameters were used.

   | Parameter | Purpose |
   |---|---|
   | `-N` | Establishes the connection without executing a remote command |
   | `-L` | Enables local TCP port forwarding |
   | `ExitOnForwardFailure=yes` | Terminates SSH if the requested forwarding cannot be established |
   | `127.0.0.1:8443` | Restricts the local listener to the loopback interface |
   | `192.168.100.12:8000` | Identifies the internal Splunk Web destination |

   The resulting browser access URL was:

   ```text
   https://127.0.0.1:8443
   ```

   This architecture preserved the existing lab network isolation while providing remote administrative access.

2. **Established the original certificate baseline.**

   Before deploying the custom certificate, I inspected the certificate presented through the SSH tunnel.

   ```bash
   openssl s_client \
   -connect 127.0.0.1:8443 \
   -showcerts </dev/null 2>/dev/null |
   openssl x509 -noout \
   -subject \
   -issuer \
   -fingerprint -sha256
   ```

   The original certificate contained the following information.

   | Certificate Attribute | Original Value |
   |---|---|
   | Common Name | splunk-server |
   | Organization | SplunkUser |
   | Issuer | SplunkCommonCA |

   Original SHA-256 certificate fingerprint:

   ```text
   86:2C:4F:A6:8E:61:59:01:3A:4B:62:4D:B4:E4:52:56:11:FA:0C:71:A0:ED:D9:89:B3:E8:CC:81:A5:F3:39:1F
   ```

   I also identified the cryptographic utility installed by default on the management workstation.

   ```bash
   openssl version
   which openssl
   ```

   ```text
   LibreSSL 3.3.6
   /usr/bin/openssl
   ```

   This established the original certificate identity and identified the local command-line cryptographic implementation before browser validation.

   ![SSH tunnel establishment and original Splunk certificate baseline](Step-26/01-ssh-tunnel-certificate-baseline.png)

3. **Verified the SSH tunnel and deployed certificate.**

   Following the custom certificate deployment completed in Step 25, I verified that SSH was listening on the intended local port.

   ```bash
   lsof -nP -iTCP:8443 -sTCP:LISTEN
   ```

   The output confirmed that the SSH process was listening on the loopback interface.

   ```text
   TCP 127.0.0.1:8443 (LISTEN)
   ```

   I then retrieved the certificate presented by the live Splunk Web service.

   ```bash
   openssl s_client \
   -connect 127.0.0.1:8443 \
   -showcerts </dev/null |
   openssl x509 -noout -subject -issuer -fingerprint -sha256
   ```

   The returned certificate now identified the custom SOC Lab certificate authority.

   ```text
   subject= /O=Iacovacci SOC Lab/CN=splunk-server
   issuer= /O=Iacovacci SOC Lab/CN=Iacovacci SOC Lab Root CA
   ```

   Live server certificate SHA-256 fingerprint:

   ```text
   AC:F9:83:79:59:18:55:53:F1:3E:99:F0:BE:27:78:D7:D4:C4:1B:DE:F1:7A:0D:64:83:83:09:55:5A:6B:21:75
   ```

   I compared the live certificate fingerprint against the certificate issued during Step 24.

   Both fingerprints matched.

   | Validation Check | Result |
   |---|---|
   | Local SSH listener | Active |
   | Certificate subject | Correct |
   | Certificate issuer | Correct |
   | Certificate fingerprint | Matched |
   | Original certificate replaced | Confirmed |

   The initial certificate retrieval continued to report verification errors 20 and 21 when performed without explicitly supplying the private Root CA.

   I proceeded with a separate certificate trust validation using curl.

4. **Validated certificate trust and server identity using curl.**

   I issued an HTTPS request through the SSH tunnel while explicitly supplying the private Root CA certificate.

   ```bash
   curl --cacert "$HOME/soc-lab-pki/soc-lab-ca.crt" \
   --connect-timeout 10 \
   --max-time 20 \
   -v https://127.0.0.1:8443/ \
   -o /dev/null
   ```

   The following parameters controlled the connection.

   | Parameter | Purpose |
   |---|---|
   | `--cacert` | Supplies the trusted Root CA certificate |
   | `--connect-timeout 10` | Limits connection establishment time |
   | `--max-time 20` | Limits total request duration |
   | `-v` | Displays TLS and HTTP connection details |
   | `-o /dev/null` | Discards the response body |

   The TLS connection successfully established.

   ```text
   SSL connection using TLSv1.3 / AEAD-CHACHA20-POLY1305-SHA256
   ```

   The certificate verification output confirmed the intended server identity.

   ```text
   subject: O=Iacovacci SOC Lab; CN=splunk-server

   start date: Jan 1 03:19:06 2027 GMT
   expire date: Jan 1 03:19:06 2028 GMT

   subjectAltName: host "127.0.0.1" matched cert's IP address!

   issuer: O=Iacovacci SOC Lab; CN=Iacovacci SOC Lab Root CA

   SSL certificate verify ok.
   ```

   This confirmed that the certificate chain was valid when using the supplied Root CA and that the loopback IP address matched the certificate's Subject Alternative Name.

   Certificate verification remained enabled throughout the curl test.

   ![Live certificate fingerprint, private CA trust and HTTPS identity verification](Step-26/02-certificate-trust-verification.png)

5. **Validated the Splunk Web HTTPS response.**

   I inspected the HTTP response returned by Splunk Web following the successful TLS handshake.

   ```text
   HTTP/1.1 303 See Other
   Location: https://127.0.0.1:8443/en-US/
   ```

   The server redirected the request to the localized Splunk Web interface while preserving HTTPS and the forwarded port.

   I also observed the following response headers.

   | HTTP Header | Value |
   |---|---|
   | Location | https://127.0.0.1:8443/en-US/ |
   | X-Content-Type-Options | nosniff |
   | X-Frame-Options | SAMEORIGIN |
   | Connection | Keep-Alive |
   | Server | Splunkd |

   The response confirmed that the application was accessible through the authenticated HTTPS connection.

   ![Splunk HTTPS redirect and response header validation](Step-26/03-https-response-validation.png)

6. **Verified Splunk Web accessibility through Brave.**

   I opened Brave and navigated to the locally forwarded HTTPS address.

   ```text
   https://127.0.0.1:8443
   ```

   The Splunk Enterprise web interface loaded successfully, and I confirmed access to the authenticated application dashboard.

   This verified application accessibility from the management workstation through the SSH tunnel following the custom certificate deployment.

   ![Splunk Enterprise dashboard accessed through HTTPS and SSH port forwarding](Step-26/04-splunk-browser-access.png)

7. **Inspected browser-level cryptographic negotiation.**

   I opened Brave Developer Tools and navigated to the Security panel to inspect the cryptographic parameters negotiated by the browser.

   I selected the main origin.

   ```text
   https://127.0.0.1:8443
   ```

   The browser reported the following connection details.

   | Security Parameter | Negotiated Value |
   |---|---|
   | Protocol | TLS 1.3 |
   | Key Exchange | X25519MLKEM768 |
   | Server Signature | RSA-PSS with SHA-256 |
   | Cipher | AES_128_GCM |

   The most significant result was the negotiated key exchange.

   ```text
   Key exchange: X25519MLKEM768
   ```

   This confirmed that Brave successfully negotiated hybrid post-quantum key exchange with Splunk Web during a standard browser connection.

   The browser also displayed the custom server certificate.

   | Certificate Attribute | Value |
   |---|---|
   | Subject | splunk-server |
   | Issuer | Iacovacci SOC Lab Root CA |
   | Subject Alternative Names | 4 |
   | Valid From | January 1, 2027 |
   | Valid Until | January 1, 2028 |

   The browser displayed the main origin with a green security indicator and identified the expected private certificate authority.

   ![Brave Developer Tools confirming TLS 1.3 and X25519MLKEM768 hybrid post-quantum key exchange](Step-26/05-browser-hybrid-pqc-verification.png)

## Network Architecture

The following diagram illustrates the remote access architecture used during browser validation.

```mermaid
flowchart TD
    A["Brave Browser"] --> B["127.0.0.1:8443"]
    B --> C["SSH Local Port Forwarding"]
    C --> D["Proxmox VE via Tailscale"]
    D --> E["Splunk Web 192.168.100.12:8000"]
    A -. "TLS 1.3 with X25519MLKEM768" .-> E
    F["SOC Lab Root CA"] -. "Issues server certificate" .-> E
```

The SSH tunnel forwarded TCP traffic between the management workstation and Splunk Web.

TLS negotiation occurred between the browser and the Splunk Web endpoint, allowing the browser to independently validate the server certificate and negotiate hybrid post-quantum key exchange.

## Cryptographic Validation Across Clients

I compared the cryptographic parameters observed across the different client implementations used throughout the migration.

| Client | TLS Version | Symmetric Cipher | Key Exchange |
|---|---|---|---|
| Proxmox OpenSSL | TLS 1.3 | AES-256-GCM | X25519MLKEM768 |
| Splunk Bundled OpenSSL | TLS 1.3 | AES-256-GCM | X25519MLKEM768 |
| macOS curl | TLS 1.3 | ChaCha20-Poly1305 | Unconfirmed |
| Brave Browser | TLS 1.3 | AES-128-GCM | X25519MLKEM768 |

The clients negotiated different symmetric encryption algorithms while maintaining TLS 1.3 connectivity.

The Brave Developer Tools Security panel independently confirmed hybrid post-quantum key exchange within the browser session.

The curl output confirmed certificate trust and identity validation but did not identify its negotiated key exchange group.

## Certificate Transparency Observation

During browser validation, Chromium Developer Tools displayed the following message.

```text
This request doesn't comply with Chrome's Certificate Transparency policy.
```

The deployed certificate was issued by a private SOC Lab Root Certificate Authority and had not been submitted to public Certificate Transparency logs.

I documented this observation separately from certificate chain validation and hybrid key exchange verification.

The browser displayed the main origin as secure and successfully established the HTTPS connection.

Publicly trusted certificate issuance remained outside the scope of this private lab deployment.

## Security Controls Validated

### Network Access Control

The SSH tunnel provided remote access to the internal Splunk Web service while restricting the local forwarding listener to the loopback interface.

### Certificate Integrity

The SHA-256 fingerprint presented by the live server matched the certificate previously issued by the private Certificate Authority.

### Certificate Trust

The curl client successfully validated the server certificate using the explicitly supplied private Root CA certificate.

### Server Identity

The certificate's Subject Alternative Name successfully validated the loopback address used for SSH tunnel access.

### Hybrid Post-Quantum Key Exchange

Brave independently negotiated X25519MLKEM768 during the HTTPS session.

### Application Availability

The Splunk Enterprise dashboard remained accessible through the encrypted connection following the cryptographic migration.

## Before and After Comparison

| Security Component | Original Baseline | Validated Browser Session |
|---|---|---|
| TLS Protocol | TLS 1.2 | TLS 1.3 |
| Key Exchange | Classical ECDHE | X25519MLKEM768 |
| Post-Quantum Key Encapsulation | None | ML-KEM-768 |
| Certificate Issuer | SplunkCommonCA | Iacovacci SOC Lab Root CA |
| Certificate Organization | SplunkUser | Iacovacci SOC Lab |
| Certificate Identity Validation | Previously unresolved | Passed through curl |
| Browser Hybrid Negotiation | Unconfirmed | Confirmed |
| Browser Security Indicator | Unconfirmed | Secure |
| Server Authentication | Classical RSA | Classical RSA-PSS |

## Result

Successfully validated hybrid post-quantum HTTPS connectivity between the Brave browser and Splunk Web through an SSH tunnel.

| Validation Check | Result |
|---|---|
| SSH local port forwarding | Passed |
| Loopback listener verification | Passed |
| Custom server certificate deployment | Confirmed |
| SHA-256 certificate fingerprint comparison | Passed |
| Certificate chain verification using private CA | Passed |
| Subject Alternative Name validation | Passed |
| HTTPS application response | Passed |
| Browser dashboard accessibility | Passed |
| Browser TLS 1.3 negotiation | Passed |
| Browser X25519MLKEM768 negotiation | Passed |
| Browser certificate issuer verification | Passed |
| Public Certificate Transparency compliance | Outside deployment scope |
| Post-quantum digital signatures | Not implemented |

The migration progressed from a classical TLS 1.2 baseline to a browser-validated TLS 1.3 deployment incorporating hybrid post-quantum key establishment and private PKI-based server authentication.

The scope of this validation was limited to the Splunk Web HTTPS interface.

The SSH transport, Tailscale connection, Splunk management interface, and Windows forwarder traffic were not independently validated for post-quantum cryptographic protection during this step.

## Lesson Learned

This phase demonstrated the importance of validating cryptographic implementations from the perspective of an actual application client.

Command-line testing established the underlying cryptographic capabilities of the server. Browser-level inspection confirmed that those capabilities were successfully negotiated during normal application access.

I also learned that certificate integrity, certificate trust, server identity, and cryptographic negotiation require distinct validation methods.

Using multiple client implementations allowed me to compare negotiated cipher suites and independently verify the behavior of the deployed security controls.

The successful browser negotiation of X25519MLKEM768 demonstrated a practical implementation of hybrid post-quantum key exchange within an operational SIEM web interface.

The final phase would focus on validating SIEM functionality, Windows event ingestion, service persistence, and establishing a new disaster recovery baseline.

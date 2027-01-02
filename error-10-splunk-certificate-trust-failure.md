# Error 10 – Splunk Certificate Trust Failure

## Context (what I was doing)

While upgrading my Splunk Enterprise deployment and implementing hybrid post-quantum cryptography (PQC), I encountered persistent TLS certificate verification errors.

After resolving the TLS handshake failure documented in [Error 09](error-09-post-quantum-tls-handshake-failure.md), I successfully established TLS 1.3 connections using the X25519MLKEM768 hybrid key exchange group.

However, OpenSSL continued to report certificate verification failures.

Although the connection was encrypted, I could not establish trust in the server's presented certificate using the client's existing trust configuration.

I investigated the certificate chain, inspected the default Splunk certificate and implemented a private Public Key Infrastructure (PKI) to establish authenticated HTTPS connections within my SOC lab.

## Error Message

During my initial TLS assessment from the Proxmox host, I executed the following command.

```bash
openssl s_client \
-connect 192.168.100.12:8000 \
-servername splunk-server \
-brief </dev/null
```

OpenSSL returned the following certificate verification errors.

```text
verify error:num=20:unable to get local issuer certificate

verify error:num=21:unable to verify the first certificate

Verification error: unable to verify the first certificate
```

The initial connection successfully negotiated TLS 1.2.

![Initial TLS certificate verification failure](Error-09/01-tls-protocol-version-failure.png)

After upgrading Splunk and enabling hybrid post-quantum key exchange, I repeated the connection test.

```bash
openssl s_client \
-connect 192.168.100.12:8000 \
-servername splunk-server \
-tls1_3 \
-groups X25519MLKEM768 \
-brief </dev/null
```

The connection successfully negotiated hybrid TLS 1.3, but the certificate verification errors persisted.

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

![Successful hybrid TLS negotiation with certificate verification failure](Step-23/04-forced-hybrid-tls-validation.png)

This confirmed that TLS protocol negotiation and certificate authentication were separate issues requiring independent remediation.

## Root Cause

I inspected the certificate presented by Splunk Web to identify its issuer, validity period, certificate extensions and SHA-256 fingerprint.

```bash
openssl s_client \
-connect 192.168.100.12:8000 \
-servername splunk-server \
-showcerts </dev/null 2>/dev/null |
openssl x509 -noout \
-subject \
-issuer \
-dates \
-ext subjectAltName \
-fingerprint -sha256
```

The inspection returned the following information.

| Certificate Property | Original Value |
|---|---|
| Common Name | splunk-server |
| Organization | SplunkUser |
| Issuer | SplunkCommonCA |
| Valid From | August 25, 2025 |
| Valid Until | August 24, 2028 |
| Subject Alternative Names | None |
| Certificate Extensions | None |
| Certificate Verification | Failed |

```text
No extensions in certificate
```

![Default Splunk certificate inspection](Error-10/01-default-certificate-inspection.png)

The investigation identified two separate certificate problems.

### 1. Untrusted Certificate Chain

Splunk Web was presenting its default certificate issued by SplunkCommonCA.

The OpenSSL client could not construct a certificate chain to a trusted certificate authority using its existing trust configuration.

This resulted in the following verification errors.

| Error Code | Description |
|---|---|
| 20 | Unable to get local issuer certificate |
| 21 | Unable to verify the first certificate |

### 2. Missing Subject Alternative Names

The original certificate contained no Subject Alternative Name (SAN) extension.

My environment required certificate identity validation across several connection methods.

| Connection Method | Required Identity |
|---|---|
| Splunk server hostname | splunk-server |
| Local hostname | localhost |
| Internal network access | 192.168.100.12 |
| SSH tunnel access | 127.0.0.1 |

The original certificate lacked the SAN entries necessary to validate these identities, including the IP address used through my SSH tunnel.

The certificate was still within its validity period, ruling out certificate expiration as the cause of the observed failures.

## Fix Applied

### 1. Established a Private Certificate Authority

I created a private Certificate Authority (CA) dedicated to my SOC lab environment.

The private CA allowed me to issue and manage certificates for internal services under my own trust hierarchy.

| Property | Configuration |
|---|---|
| Certificate Authority | Iacovacci SOC Lab Root CA |
| Organization | Iacovacci SOC Lab |
| Key Algorithm | RSA |
| Key Length | 4096 bits |
| Private Key Protection | Passphrase protected |
| Signing Environment | macOS |

I maintained the root CA private key separately from the Splunk server.

The complete PKI deployment process is documented in [Step 24 – Private PKI Deployment](step-24-private-pki-deployment.md).

### 2. Generated and Signed a Custom Server Certificate

I generated a new server private key and Certificate Signing Request (CSR) on the Splunk server.

I transferred the CSR to my certificate authority and signed it using the private SOC lab root CA.

The replacement certificate included the required X.509 extensions.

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

I verified that the public key contained in the signed certificate matched the original CSR.

```text
PUBLIC KEYS MATCH
CERTIFICATE SIGNING COMPLETE
```

![Custom certificate signing and extension validation](Step-24/06-certificate-signing-validation.png)

### 3. Replaced the Default Splunk Web Certificate

I transferred the signed server certificate and root CA certificate to the Splunk server.

I installed the certificates in the following directory.

```text
/opt/splunk/etc/auth/soc-lab/
```

| File | Purpose |
|---|---|
| soc-lab-ca.crt | Root CA certificate |
| splunk-web.crt | Signed server certificate |
| splunk-web.key | Server private key |
| splunk-web.csr | Certificate signing request |

After validating the certificate chain, IP addresses and private key match, I updated the local Splunk Web configuration.

```text
/opt/splunk/etc/system/local/web.conf
```

```ini
[settings]
enableSplunkWebSSL = true
httpport = 8000
privKeyPath = /opt/splunk/etc/auth/soc-lab/splunk-web.key
serverCert = /opt/splunk/etc/auth/soc-lab/splunk-web.crt
```

I restarted the Splunk service to apply the configuration.

```bash
sudo systemctl restart Splunkd.service
```

I confirmed that the service returned to an active state.

```bash
systemctl is-active Splunkd.service

sudo -u splunk /opt/splunk/bin/splunk status
```

The complete certificate installation process is documented in [Step 25 – Splunk Custom TLS Certificates](step-25-splunk-custom-tls-certificates.md).

### 4. Validated Authenticated Hybrid TLS

I performed another TLS handshake using Splunk's bundled OpenSSL installation.

This time, I explicitly supplied the trusted root CA certificate, enabled strict verification and validated the loopback IP address against the certificate.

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

The connection returned the following results.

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

![Authenticated hybrid TLS certificate verification](Step-25/04-authenticated-hybrid-tls-verification.png)

This confirmed successful certificate chain validation, IP address verification and hybrid post-quantum key exchange.

### 5. Validated Certificate Trust Through the SSH Tunnel

I independently tested the replacement certificate from my macOS workstation through the existing SSH tunnel.

```bash
openssl s_client \
-connect 127.0.0.1:8443 \
-showcerts </dev/null |
openssl x509 -noout \
-subject \
-issuer \
-fingerprint -sha256
```

I confirmed that Splunk Web was presenting the newly issued certificate.

| Property | Value |
|---|---|
| Subject | splunk-server |
| Organization | Iacovacci SOC Lab |
| Issuer | Iacovacci SOC Lab Root CA |
| SHA-256 Fingerprint | Matched locally signed certificate |

The standalone certificate inspection still reported verification errors when executed without the private root CA.

I then explicitly supplied the trusted CA certificate using curl.

```bash
curl --cacert "$HOME/soc-lab-pki/soc-lab-ca.crt" \
--connect-timeout 10 \
--max-time 20 \
-v https://127.0.0.1:8443/ \
-o /dev/null
```

The HTTPS connection successfully validated the certificate.

```text
subjectAltName: host "127.0.0.1" matched cert's IP address!

issuer: O=Iacovacci SOC Lab; CN=Iacovacci SOC Lab Root CA

SSL certificate verify ok.

HTTP/1.1 303 See Other
```

![Remote certificate trust and HTTPS verification](Step-26/02-certificate-trust-verification.png)

The HTTP 303 response confirmed that Splunk Web responded to the authenticated HTTPS request with a redirect.

### 6. Confirmed Certificate Trust Through the Browser

I accessed Splunk Web through Brave using the existing SSH tunnel.

```text
https://127.0.0.1:8443/
```

I opened the browser's Developer Tools Security panel and inspected the main origin.

| Security Property | Verified Value |
|---|---|
| Protocol | TLS 1.3 |
| Key Exchange | X25519MLKEM768 |
| Server Signature | RSA-PSS with SHA-256 |
| Cipher | AES_128_GCM |
| Certificate Subject | splunk-server |
| Certificate Issuer | Iacovacci SOC Lab Root CA |
| Subject Alternative Names | 4 |
| Valid From | January 1, 2027 |
| Valid Until | January 1, 2028 |
| Browser Origin | Secure |

![Browser certificate trust and hybrid post-quantum TLS verification](Step-26/05-browser-hybrid-pqc-verification.png)

The browser displayed a secure main origin and confirmed that the connection negotiated hybrid post-quantum key exchange.

The Security panel also displayed a Certificate Transparency policy notice, which I documented separately from the successful private CA trust validation.

## Result

I resolved the Splunk Web certificate trust failure by deploying a private PKI, replacing the default Splunk certificate and validating the server identity against my trusted root CA.

### Before and After

| Security Property | Before | After |
|---|---|---|
| Certificate Authority | SplunkCommonCA | Iacovacci SOC Lab Root CA |
| Certificate Type | Default Splunk certificate | Custom CA-signed certificate |
| Subject Alternative Names | None | 4 |
| IP Address Validation | Unsupported by original certificate | Successful |
| Certificate Chain Verification | Failed | Successful with trusted CA |
| TLS Protocol | TLS 1.2 initially | TLS 1.3 negotiated |
| Key Exchange | ECDH prime256v1 initially | X25519MLKEM768 negotiated |
| Browser Security Validation | Unverified | Secure origin confirmed |
| HTTPS Response | Unverified | HTTP 303 confirmed |

The final configuration provided authenticated HTTPS access to Splunk Web while preserving hybrid post-quantum key exchange.

Certificate verification remained dependent on the connecting client having access to the trusted private root CA.

The validated deployment used hybrid post-quantum key exchange with classical RSA-PSS server authentication.

## Lesson Learned

This incident demonstrated the importance of independently validating encryption, key exchange and certificate authentication.

A successful TLS handshake can occur even when certificate verification fails. During my initial testing, OpenSSL established encrypted connections while simultaneously reporting certificate trust errors.

Implementing hybrid post-quantum cryptography addressed the key exchange component of the connection. Establishing a private PKI addressed certificate trust and server identity verification.

Through this troubleshooting process, I gained practical experience with:

- Public Key Infrastructure (PKI)
- Private Certificate Authority administration
- X.509 certificate inspection
- Certificate chain troubleshooting
- Certificate Signing Requests (CSRs)
- Subject Alternative Name configuration
- SHA-256 certificate fingerprint verification
- TLS server authentication
- Hybrid post-quantum key exchange
- OpenSSL and curl diagnostics
- Browser-based security validation
- Splunk Enterprise certificate management

I also learned to distinguish successful TLS negotiation from successful server authentication and to verify both before considering a secure deployment complete.

## Related Documentation

- [Error 09 – Post-Quantum TLS Handshake Failure](error-09-post-quantum-tls-handshake-failure.md)
- [Step 23 – Hybrid Post-Quantum TLS](step-23-hybrid-post-quantum-tls.md)
- [Step 24 – Private PKI Deployment](step-24-private-pki-deployment.md)
- [Step 25 – Splunk Custom TLS Certificates](step-25-splunk-custom-tls-certificates.md)
- [Step 26 – Post-Quantum Browser Validation](step-26-post-quantum-browser-validation.md)
- [Step 27 – Post-Upgrade SIEM Validation](step-27-post-upgrade-siem-validation.md)

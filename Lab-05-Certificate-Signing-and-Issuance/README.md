
# Lab 05 – Signing and Issuing Digital Certificates

## 1. Lab Overview

This lab demonstrates how to issue a digital certificate by signing a Certificate Signing Request (CSR) using a Root Certificate Authority (Root CA) with OpenSSL.

## 2. Objectives

- Understand the certificate issuance process.
- Sign a CSR using a Root CA.
- Generate an X.509 digital certificate.
- Inspect certificate information.
- Verify the certificate against the Root CA.

## 3. Prerequisites

- Kali Linux
- OpenSSL installed
- Root CA created in Lab 04
- CSR generated in Lab 03

## 4. Environment

- Operating System: Kali Linux
- Cryptographic Tool: OpenSSL
- Certificate Authority: Kaady Root CA
- Certificate Subject: pki-lab.local

## 5. Configuration Steps

### Step 1: Create the Issued Certificates Directory

```bash
mkdir -p ~/PKI-Lab/Lab-05/issued
```

### Step 2: Inspect the CSR

```bash
openssl req -in ~/PKI-Lab/Lab-03/user_request.csr -noout -subject
```

### Step 3: Sign the CSR Using the Root CA

```bash
openssl x509 -req \
-in ~/PKI-Lab/Lab-03/user_request.csr \
-CA ~/PKI-Lab/Lab-04/CA/certs/rootCA.cert.pem \
-CAkey ~/PKI-Lab/Lab-04/CA/private/rootCA.key.pem \
-CAcreateserial \
-out ~/PKI-Lab/Lab-05/issued/server.cert.pem \
-days 365 \
-sha256
```

### Step 4: Inspect the Issued Certificate

```bash
openssl x509 -in ~/PKI-Lab/Lab-05/issued/server.cert.pem -noout -subject -issuer -dates -serial
```

### Step 5: Verify the Certificate

```bash
openssl verify -CAfile ~/PKI-Lab/Lab-04/CA/certs/rootCA.cert.pem ~/PKI-Lab/Lab-05/issued/server.cert.pem
```

## 6. Testing and Verification

The certificate verification command returned:

```text
server.cert.pem: OK
```

This confirms that the certificate signature was successfully verified against the Root CA certificate.

## 7. Results

- Successfully signed a Certificate Signing Request.
- Generated an X.509 digital certificate.
- Inspected the certificate's subject, issuer, validity period, and serial number.
- Successfully verified the issued certificate against the Root CA.

## 8. Key Learning Points

- A Certificate Authority signs certificate requests using its private key.
- A digital certificate contains identity information and a public key.
- The issuer identifies the authority that signed the certificate.
- Certificate verification checks the certificate's signature against a trusted CA certificate.

## 9. Conclusion

This lab demonstrated the basic certificate issuance process using OpenSSL. A CSR was signed by the Root CA, producing an X.509 certificate that was successfully verified.

**Note:** This lab uses the simplified `openssl x509 -req` signing method. It does not implement a complete CA database or production certificate lifecycle management.

## 10. Screenshots

The screenshots are available in the `screenshots/` directory.

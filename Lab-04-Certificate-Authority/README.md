# Lab 04 – Creating a Certificate Authority (CA)

## 1. Lab Overview

This lab focuses on creating a Root Certificate Authority (Root CA) using OpenSSL in a Kali Linux environment.

A Certificate Authority (CA) is a trusted entity responsible for issuing and digitally signing certificates. It plays a fundamental role in a Public Key Infrastructure (PKI).

## 2. Objectives

- Understand the role of a Root Certificate Authority.
- Create a dedicated directory structure for the CA.
- Generate an encrypted RSA private key.
- Create a self-signed Root CA certificate.
- Inspect and verify the Root CA certificate.
- Apply secure permissions to the CA private key.

## 3. Environment

- Operating System: Kali Linux
- Cryptographic Tool: OpenSSL
- Key Algorithm: RSA
- Key Size: 4096 bits
- Encryption Algorithm: AES-256
- Signature Algorithm: SHA-256
- Certificate Format: X.509

## 4. CA Directory Structure

The following directory structure was created:

```text
CA/
├── certs/
├── crl/
├── csr/
├── newcerts/
└── private/
```

Each directory has a specific purpose:

- `certs/`: Stores CA certificates.
- `crl/`: Stores Certificate Revocation Lists.
- `csr/`: Stores Certificate Signing Requests.
- `newcerts/`: Stores issued certificates.
- `private/`: Stores sensitive private keys.

## 5. Configuration Steps

### Step 1: Create the CA Directory Structure

```bash
mkdir -p ~/PKI-Lab/Lab-04/CA/{private,certs,newcerts,crl,csr}
```

### Step 2: Generate the Root CA Private Key

```bash
openssl genrsa -aes256 -out ~/PKI-Lab/Lab-04/CA/private/rootCA.key.pem 4096
```

This command generates a 4096-bit RSA private key protected with AES-256 encryption and a passphrase.

### Step 3: Verify the Private Key

```bash
openssl rsa -in ~/PKI-Lab/Lab-04/CA/private/rootCA.key.pem -check -noout
```

Expected output:

```text
RSA key ok
```

### Step 4: Create the Self-Signed Root CA Certificate

```bash
openssl req -x509 -new -key ~/PKI-Lab/Lab-04/CA/private/rootCA.key.pem -sha256 -days 3650 -out ~/PKI-Lab/Lab-04/CA/certs/rootCA.cert.pem
```

The certificate was created with the following identity information:

- Country: GN
- State/Province: Conakry
- Locality: Conakry
- Organization: ANDE PKI Lab
- Organizational Unit: Root CA
- Common Name: ANDE Root CA

The certificate has a validity period of 10 years.

### Step 5: Inspect the Root CA Certificate

```bash
openssl x509 -in ~/PKI-Lab/Lab-04/CA/certs/rootCA.cert.pem -text -noout
```

This command displays the certificate information, including its subject, issuer, public key, validity period and signature algorithm.

### Step 6: Verify the Root CA Certificate

```bash
openssl verify -CAfile ~/PKI-Lab/Lab-04/CA/certs/rootCA.cert.pem ~/PKI-Lab/Lab-04/CA/certs/rootCA.cert.pem
```

Expected output:

```text
rootCA.cert.pem: OK
```

### Step 7: Secure the Root CA Private Key

```bash
chmod 400 ~/PKI-Lab/Lab-04/CA/private/rootCA.key.pem
```

This command restricts file permissions so that only its owner can read the private key.

### Step 8: Verify the Basic Constraints Extension

```bash
openssl x509 -in ~/PKI-Lab/Lab-04/CA/certs/rootCA.cert.pem -noout -text | grep -A5 "Basic Constraints"
```

Verified output:

```text
X509v3 Basic Constraints: critical
    CA:TRUE
```

The `CA:TRUE` value identifies the certificate as a Certificate Authority certificate.

## 6. Testing and Verification

The following checks were successfully completed:

- RSA private key generation and validation.
- Root CA certificate creation.
- Certificate information inspection.
- Root CA self-signature verification.
- Private key permission restriction.
- Basic Constraints extension verification.

## 7. Results

A self-signed Root CA certificate was successfully created using OpenSSL.

The Root CA uses a 4096-bit RSA private key protected with AES-256 encryption.

The certificate contains the `CA:TRUE` Basic Constraints extension and passed the OpenSSL verification test.

## 8. Security Considerations

- The Root CA private key must remain confidential.
- The private key must never be uploaded to GitHub.
- Strong passphrases must be used to protect private keys.
- Root CA private keys should be stored offline in a properly secured environment in production.
- Access to CA infrastructure must be strictly controlled.

## 9. Conclusion

This lab demonstrated how to establish a Root Certificate Authority using OpenSSL.

The practical work covered private key generation, self-signed certificate creation, certificate verification and private key protection.

This Root CA will serve as the foundation for subsequent certificate issuance and management activities in the PKI project.

## 10. Screenshots

The `screenshots/` directory contains evidence of the practical activities and verification results performed during this lab.

# Lab 03 – Certificate Signing Request (CSR)

## 1. Lab Overview
This lab focuses on generating and verifying a Certificate Signing Request (CSR) using OpenSSL in a Kali Linux environment.

A CSR contains the applicant's identity information and public key. It is digitally signed using the corresponding private key and submitted to a Certificate Authority (CA) to request a digital certificate.

## 2. Objectives
- Understand the purpose of a CSR.
- Generate a CSR using OpenSSL.
- Configure certificate identity information.
- Inspect CSR contents.
- Verify the CSR's digital signature.

## 3. Environment
- Operating System: Kali Linux
- Tool: OpenSSL
- Key Algorithm: RSA
- Key Size: 2048 bits
- Certificate Request Format: PKCS#10

## 4. Configuration Steps

### Step 1: Generate the CSR

```bash
mkdir -p ~/PKI-Lab/Lab-03

openssl req -new \
-key ~/PKI-Lab/Lab-02/private/private_key.pem \
-out ~/PKI-Lab/Lab-03/user_request.csr
```

The requester provided the following information:
- Country: GN
- State/Province: Conakry
- Locality: Conakry
- Organization: PKI Lab
- Organizational Unit: IT Security
- Common Name: pki-lab.local

### Step 2: Inspect the CSR

```bash
openssl req -in ~/PKI-Lab/Lab-03/user_request.csr -text -noout
```

This command displays the subject information, public key and signature algorithm.

### Step 3: Verify the CSR Signature

```bash
openssl req -in ~/PKI-Lab/Lab-03/user_request.csr -noout -verify
```

Expected output:

```text
Certificate request self-signature verify OK
```

## 5. Testing and Verification
- Confirmed the Common Name was set to `pki-lab.local`.
- Successfully inspected the CSR contents.
- Successfully verified the CSR's self-signature.

## 6. Results
The CSR was successfully generated and verified using OpenSSL. The request contains the applicant's identity information and public key.

## 7. Key Learning Points
- A CSR is required when requesting a digital certificate from a CA.
- The CSR contains a public key and identity information.
- The CSR is signed using the applicant's private key.
- A valid CSR signature confirms that the request has not been altered and that the signer possesses the corresponding private key.

## 8. Security Considerations
- Private keys must remain confidential.
- Private keys must never be uploaded to public repositories.
- A valid CSR does not mean that a CA has approved or issued a certificate.

## 9. Conclusion
This lab demonstrated how to generate, inspect and verify a Certificate Signing Request using OpenSSL. It represents an important step in the digital certificate issuance process.

## 10. Screenshots
Screenshots of CSR generation, inspection and signature verification are available in the `screenshots/` directory.

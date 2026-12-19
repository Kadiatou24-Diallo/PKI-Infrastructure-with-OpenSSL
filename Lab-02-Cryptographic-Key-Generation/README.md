# Lab 02 – Cryptographic Key Generation

## 1. Lab Overview

This lab focuses on generating and managing an RSA cryptographic key pair using OpenSSL in a Kali Linux environment.

The objective is to generate a private key, extract its corresponding public key, verify both keys, and test digital signatures.

## 2. Objectives

- Generate a 2048-bit RSA private key.
- Extract the corresponding public key.
- Verify the validity of the generated keys.
- Confirm that the public and private keys match.
- Create and verify a digital signature using SHA-256.

## 3. Environment

- Operating System: Kali Linux
- Cryptographic Tool: OpenSSL
- Algorithm: RSA
- Key Size: 2048 bits
- Hash Algorithm: SHA-256

## 4. Practical Implementation

### Step 1: Generate the RSA Private Key

An RSA private key was generated using OpenSSL.

```bash
openssl genrsa -out private_key.pem 2048
```

### Step 2: Extract the Public Key

The corresponding public key was extracted from the private key.

```bash
openssl rsa -in private_key.pem -pubout -out public_key.pem
```

### Step 3: Verify the Private Key

The private key was checked to ensure that it was valid.

```bash
openssl rsa -in private_key.pem -check -noout
```

**Result:** RSA key ok

### Step 4: Verify the Public Key

The public key was inspected to confirm its RSA parameters.

```bash
openssl pkey -pubin -in public_key.pem -text -noout
```

### Step 5: Verify Key Pair Matching

SHA-256 fingerprints were calculated from both public key representations and compared.

The matching fingerprints confirmed that the public key corresponds to the generated private key.

### Step 6: Digital Signature Testing

A test message was created and digitally signed using the private key.

```bash
openssl dgst -sha256 -sign private_key.pem -out signature.bin message.txt
```

The signature was then verified using the public key.

```bash
openssl dgst -sha256 -verify public_key.pem -signature signature.bin message.txt
```

**Result:** Verified OK

## 5. Results

- Successfully generated a 2048-bit RSA private key.
- Successfully extracted the corresponding public key.
- Verified the validity of the generated keys.
- Confirmed that both keys belong to the same key pair.
- Successfully created and verified a digital signature.

## 6. Key Learning Points

- Understanding RSA public-key cryptography.
- Learning how to generate and manage RSA key pairs.
- Understanding the role of private and public keys.
- Learning how digital signatures provide authenticity and integrity.

## 7. Security Considerations

Private keys must remain confidential and must never be uploaded to public repositories.

## 8. Conclusion

This lab demonstrated the generation and verification of an RSA key pair using OpenSSL. It also introduced digital signatures and their role in ensuring message integrity and authenticity.

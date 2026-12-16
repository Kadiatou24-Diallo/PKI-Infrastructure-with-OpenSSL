# Lab 01 – OpenSSL Installation and Verification

## 1. Lab Overview

This laboratory introduces OpenSSL and verifies its installation in a Kali Linux environment.

OpenSSL is an open-source cryptographic toolkit used for cryptographic operations, digital certificate management, key generation, and secure communications.

## 2. Objectives

- Understand the role of OpenSSL in PKI.
- Verify OpenSSL installation on Kali Linux.
- Identify the installed OpenSSL version.
- Locate the OpenSSL executable.
- Verify the installed OpenSSL package.

## 3. Prerequisites

- Kali Linux
- Terminal access
- OpenSSL

## 4. Environment

| Component | Description |
|---|---|
| Operating System | Kali Linux |
| Cryptographic Tool | OpenSSL |
| Package Manager | APT |
| Environment | Virtual Machine |

## 5. Practical Implementation

### Step 1: Check the OpenSSL version

Command:

```bash
openssl version
```

**Explanation:**

Displays the version of OpenSSL installed on the system.

### Step 2: Locate the OpenSSL executable

Command:

```bash
which openssl
```

**Explanation:**

Displays the filesystem path of the OpenSSL executable.

### Step 3: Verify the installed package

Command:

```bash
dpkg -l openssl
```

**Explanation:**

Displays package information and installation status for OpenSSL.

## 6. Testing and Verification

The three commands were executed successfully to verify:

- OpenSSL version information.
- OpenSSL executable location.
- OpenSSL package installation status.

## 7. Results

OpenSSL installation was verified successfully in the Kali Linux environment.

## 8. Screenshots

### OpenSSL Installation and Verification

![OpenSSL version and installation verification](screenshots/01-openssl-version.png)

## 9. Key Learning Points

- Understanding the purpose of OpenSSL.
- Verifying cryptographic tools on Linux.
- Locating installed executables.
- Checking package installation status using APT tools.

## 10. Conclusion

This laboratory established the initial OpenSSL environment required for practical PKI implementation.

The next laboratory will focus on cryptographic key generation using RSA.



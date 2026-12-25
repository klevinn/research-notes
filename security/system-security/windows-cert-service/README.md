# 06 - Deploying and Managing Windows Certificate Services

## Overview

This topic introduces Public Key Infrastructure (PKI), digital certificates, certificate formats, and Windows Certificate Services.

## 1. Public Key Infrastructure

PKI provides a framework for digital authentication of users and devices.

It uses trusted parties, known as Certificate Authorities (CAs), to digitally sign certificates that associate cryptographic keys with identities.

Certificates can then be used as digital identities within network environments.

## 2. Public Key Cryptography

Public key cryptography uses a key pair:
- Public key.
- Private key.

The two keys are mathematically related but serve different roles.

The lecture introduces their use in encryption and digital signing.

## 3. X.509 Certificate Standard

X.509 defines a standard structure for digital certificates.

The certificate data structure is expressed using Abstract Syntax Notation One (ASN.1).

The supplied lecture identifies X.509v3 as the relevant certificate version in its historical course context.

## 4. Certificate Formats

The lecture covers four certificate formats.

### PEM

- Base64 ASCII encoding.
- Commonly uses `.pem`, `.crt`, `.cer`, and `.key` extensions.
- Can contain certificates and, depending on the file, private keys.

### PKCS#7

- Base64 ASCII encoding.
- Commonly uses `.p7b` and `.p7c`.
- Cannot contain private keys.

### DER

- Binary encoding.
- Commonly uses `.der` and `.cer`.
- Requires suitable software to inspect its contents.

### PKCS#12

- Binary encoding.
- Commonly used on Windows platforms.
- Can contain certificates and private keys.

## 5. Certificate Authority

A Certificate Authority issues and signs digital certificates.

The lecture discusses trusted root CAs and the role of certificate chains in establishing trust.

## 6. Windows Certificate Services

Windows Certificate Services provides certificate management capabilities within a Windows environment.

It supports the issuance and management of certificates for users, computers, and network resources.

## Key Takeaway

PKI provides a framework for establishing digital trust. Certificate services allow organisations to manage certificates and support authentication and secure communication.
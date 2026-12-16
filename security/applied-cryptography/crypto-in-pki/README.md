# 07 – Cryptography in PKI

## Overview

This topic introduces Public Key Infrastructure (PKI) and its role in establishing trust between communicating parties.

It covers digital certificates, Certificate Authorities, Registration Authorities, certificate creation and verification, certificate hierarchies and revocation.

## Key Areas

### 1. Need for PKI

PKI is introduced as a framework for managing public key cryptography across systems and organisations.

The lecture explains that PKI supports:

- Authentication.
- Confidentiality.
- Trust in public key ownership.

Without a trusted framework, individuals may be vulnerable to public key substitution and man-in-the-middle attacks.

### 2. Digital Certificates

Digital certificates are introduced as a way of associating an identity with a public key.

They help communicating parties establish trust in the public keys they use.

### 3. Certificate Authority (CA) and Registration Authority (RA)

The lecture introduces two important PKI entities:

- **Certificate Authority (CA):** Responsible for issuing and managing digital certificates.
- **Registration Authority (RA):** Performs registration-related functions and helps verify certificate applicants.

### 4. Certificate Creation and Verification

The slides cover the process of creating and verifying digital certificates.

This includes the relationship between the certificate, its associated identity and the issuing authority.

### 5. CA Hierarchy and Cross-Certification

The lecture introduces hierarchical CA structures and cross-certification.

These concepts allow different certification authorities and trust relationships to work together.

### 6. Certificate Revocation

The material explains that certificates may need to be revoked before their original expiry date.

It introduces common reasons for revocation and the importance of checking certificate validity.

### 7. PKI Issues

The final section discusses issues and challenges associated with PKI.
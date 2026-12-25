# 06 - Digital Signatures

## Overview

This topic introduces digital signatures and their role in securing digital documents and transactions.

It explains how digital signatures are created and verified using cryptographic techniques.

## Key Areas

### 1. Motivation

The lecture discusses the increasing use of digital documents and transactions, along with the security risks associated with sharing digital information.

It compares conventional signatures with digital signatures.

### 2. Basis for Digital Signatures

The lecture introduces the use of asymmetric cryptography to create digital signatures.

A sender uses their private key to create a signature, while the corresponding public key is used for verification.

### 3. Creating a Digital Signature

The slides demonstrate the following process:

1. Calculate a message digest of the original document.
2. Use the sender's private key to create a digital signature from the digest.
3. Send the document and signature to the recipient.

### 4. Verifying a Digital Signature

The recipient performs the following steps:

1. Calculate a message digest from the received document.
2. Use the sender's public key to verify the signature and recover or validate the signed digest.
3. Compare the resulting digest values.

The comparison determines whether the document matches the signed content.

### 5. Security Properties

The lecture identifies three important properties provided by digital signatures:

- Authentication.
- Integrity.
- Non-repudiation.

### 6. Encryption and Signing

The slides also demonstrate how encryption and digital signatures can be combined to provide confidentiality alongside signature-related security properties.

### 7. Signature Standards

The final section introduces the Digital Signature Standard (DSS), the Digital Signature Algorithm (DSA) and the historical role of NIST.
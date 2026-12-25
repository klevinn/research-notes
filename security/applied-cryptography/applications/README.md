# 08 - Applications of Cryptography

## Overview

This final topic explores how cryptographic techniques are applied in real-world systems.

The lecture focuses on password protection, SSL/TLS and blockchain.

## Key Areas

### 1. Passwords

The lecture introduces the importance of protecting stored passwords.

It compares storing passwords directly with encrypting or hashing them.

The slides introduce two important properties of password hashing:

- A hash function produces the same hash value for the same password.
- A hash function is designed to be irreversible.

The presentation demonstrates how a stored hash can be compared with a newly calculated hash during login.

### 2. SSL/TLS

The lecture introduces SSL (Secure Socket Layer) and TLS (Transport Layer Security) as protocols for securing communication over the Internet.

The stated objectives include:

- Data confidentiality.
- Data integrity.
- Client/server authentication.

The slides explain that SSL/TLS uses symmetric cryptography, asymmetric cryptography and PKI.

### 3. SSL/TLS Handshake

The lecture introduces the handshake process, which includes:

- Negotiating cipher suites.
- Authentication.
- Key exchange.

The handshake allows the communicating parties to establish the cryptographic parameters used for secure communication.

### 4. Blockchain

The lecture introduces blockchain as a method of storing data in linked blocks.

Each block contains:

- Transaction data.
- A hash representing the block's data.
- A hash of the previous block's data.

### 5. Blockchain Network and Digital Signatures

The slides introduce the peer-to-peer network structure and the role of digital signatures in blockchain.

They also discuss possible blockchain applications and Bitcoin as an example.
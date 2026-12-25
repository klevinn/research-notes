# Public-Key Cryptography

## Overview

Public-key cryptography uses a key pair:

- **Public key:** may be distributed openly.
- **Private key:** must remain secret and is held by its owner.

For public-key encryption, a sender encrypts using the recipient's public key and the recipient decrypts using the corresponding private key.

Public-key cryptography can help with key establishment and digital signatures, but it does not remove the need for sound key management.

## RSA

RSA is based on the computational difficulty of factoring a suitably large composite integer. Its security depends on correct key generation, secure parameter choices, and correct implementation.

RSA should be used through established cryptographic libraries and standardised schemes. Textbook RSA without appropriate padding is not a secure general-purpose encryption method.

## Diffie-Hellman key exchange

Diffie-Hellman allows two parties to derive a shared secret over a public channel. The exchanged public values do not directly reveal the resulting shared secret under the relevant computational assumptions.

Unauthenticated Diffie-Hellman is vulnerable to a man-in-the-middle attack. The parties need an authentication mechanism to verify who they are communicating with.

## Forward secrecy

A protocol has forward secrecy when compromise of a long-term key does not reveal previously established session keys.

Ephemeral Diffie-Hellman can provide forward secrecy when fresh ephemeral secrets are generated for sessions and securely erased. A protocol that relies only on a long-term RSA key to protect session-key exchange does not provide the same property.

## Digital signatures

A digital signature is generated using a private signing key and verified using the corresponding public key. It can provide evidence of message origin and integrity, subject to key ownership, protocol design, and implementation.

A signature does not automatically provide confidentiality. Anyone with the public key may be able to verify it.

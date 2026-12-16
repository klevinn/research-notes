# 05 – Hash Functions

## Overview

This topic introduces hash functions and message digests as methods of representing data through fixed-length values.

It covers hash requirements, collisions, MD5, other hash functions, Message Authentication Codes and HMAC.

## Key Areas

### 1. Message Digests

A message digest is also called a hash or hash value.

It provides a representation of a message, similar to a fingerprint.

The lecture introduces the relationship between a message, a message digest algorithm and the resulting hash value.

### 2. Requirements of a Hash Function

The slides introduce three main requirements:

- **Repeatability:** The same input produces the same hash value.
- **Irreversibility:** It should not be possible to recover the original message from the hash value.
- **Collision resistance:** Different messages should not produce the same hash value.

### 3. Collisions

A collision occurs when two different messages produce the same message digest.

The lecture introduces the birthday paradox and birthday attacks to explain how collisions can be discovered.

### 4. MD5 and Other Hash Functions

The material introduces the MD5 algorithm and other hash functions.

It also discusses the general process of generating message digests.

### 5. Message Authentication Code (MAC)

A MAC is used to provide message integrity and data origin authentication.

The lecture discusses how a MAC is created and verified using a shared secret.

### 6. HMAC

The slides introduce Hash-based Message Authentication Code (HMAC).

HMAC combines a cryptographic hash function with a secret key to provide message authentication.
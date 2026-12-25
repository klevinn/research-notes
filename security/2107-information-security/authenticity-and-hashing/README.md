# Message Authenticity and Hash Functions

## Cryptographic hash functions

A cryptographic hash function maps an input of arbitrary length to a fixed-length digest.

Important security properties include:

- **Preimage resistance:** given a digest, it should be computationally infeasible to find an input that hashes to it.
- **Second-preimage resistance:** given one input, it should be infeasible to find a different input with the same digest.
- **Collision resistance:** it should be infeasible to find any two distinct inputs with the same digest.

A checksum or simple truncation is not a substitute for a cryptographic hash function.

## Hash algorithms

Algorithm strength changes over time as attacks improve. MD5 and SHA-1 are no longer suitable where collision resistance is required. Use current, standardised hash functions such as members of the SHA-2 or SHA-3 families, according to the application and current guidance.

## Birthday bound

For an ideal hash with an \(n\)-bit output, the probability of at least one collision becomes significant after roughly \(2^{n/2}\) independent outputs. This is why collision resistance has approximately half the digest length in bits as its security strength.

The birthday approximation is a guide, not a replacement for calculating the probability under the actual number of attempts and assumptions.

## Message Authentication Codes

A MAC uses a secret key to produce an authentication tag for a message. A verifier with the same key can check whether the message and tag are consistent.

A MAC can provide integrity and data-origin authentication among parties that share the key. It does not provide public verifiability or non-repudiation because every holder of the shared key can generate a valid tag.

## Digital signatures

Digital signatures use an asymmetric key pair. A private key creates the signature, and the public key verifies it. A signature can support integrity and evidence of origin, but the verifier still needs confidence that the public key belongs to the claimed signer.

## Hash trees

A Merkle tree combines hashes in a tree structure. The root hash commits to the underlying collection of data. If an element changes, the hashes along its path to the root change, allowing efficient integrity checks.

## Personal Research

This section contains supplementary information researched independently to expand on the original course material.

Hash choice should be based on the required property. SHA-2 or SHA-3 is suitable for a data digest, while password storage needs an adaptive password hashing function such as Argon2id. Applying a fast general-purpose hash to passwords does not make it expensive enough to slow a large guessing attack.

A fixed digest length is not evidence of a collision: longer digests increase the cost of finding collisions, and protocol security should use a key length and hash construction appropriate to the threat model. MACs should use established constructions such as HMAC or a modern authenticated-encryption primitive.

### References

- [NIST FIPS 202: SHA-3 Standard](https://csrc.nist.gov/pubs/fips/202/final)
- [NIST FIPS 180-4: Secure Hash Standard](https://csrc.nist.gov/pubs/fips/180-4/upd1/final)
- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)

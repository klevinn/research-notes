# Public-Key Infrastructure (PKI)

## Why PKI is needed

Public-key cryptography depends on knowing that a public key belongs to the entity it claims to represent. PKI provides processes and infrastructure for issuing, distributing, validating, and revoking digital certificates.

## Digital certificates

A certificate binds an identity to a public key and is digitally signed by a Certificate Authority (CA). It commonly contains:
- Subject identity and public key.
- Issuer information.
- Validity period.
- Key usage and other constraints.
- CA signature.

A certificate does not prove that a website or organisation is trustworthy in every sense. It provides a signed binding that a verifier evaluates under a trust policy.

## Certificate Authorities and chain of trust

A CA signs certificates. A verifier may validate a certificate through a chain of intermediate certificates up to a trusted root.

Validation includes checking signatures, validity periods, name matching, key usage, constraints, and revocation status where applicable.

## Revocation and expiry

Certificates have validity periods and may be revoked before expiry. Expiry and revocation are different:
- **Expiry** means the certificate is outside its stated validity period.
- **Revocation** indicates that the issuer or relevant authority has withdrawn trust in the certificate before its expiry.

Accepting an expired or otherwise invalid certificate can expose users to impersonation, particularly when a domain or service changes ownership.

## Limitations and trust

PKI relies on trusted roots, CA operations, correct certificate validation, and secure private-key handling. A trusted CA that issues a certificate for an attacker-controlled key can undermine the trust chain for the affected identity.

HTTPS protects a connection only when certificate validation and endpoint authentication are performed correctly.

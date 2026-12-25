# Authentication

## Definition

Authentication is the process of establishing that a communicating entity or the origin of information is the party it claims to be.

Authentication should be distinguished from authorisation. Authentication verifies an identity or source; authorisation determines what that identity is allowed to do.

## Data-origin and entity authentication

- **Data-origin authentication** gives a verifier evidence about the source of a particular message or data item. Message Authentication Codes (MACs) and digital signatures can support this.
- **Entity authentication** verifies the identity of a party involved in a communication. It commonly requires an interactive protocol.

A protocol must be designed to resist replay, impersonation, and man-in-the-middle attacks.

## Password authentication

Passwords are shared secrets used to authenticate a user. Their strength depends on unpredictability, length, storage practices, and resistance to online and offline guessing.

Password entropy is a way of describing uncertainty. A password policy should not be judged only by character composition rules; predictable patterns and reused passwords can weaken security.

Systems should store password verifiers using purpose-built password hashing functions with unique salts and appropriate work factors, rather than storing plaintext passwords or using a fast general-purpose hash alone.

When a password is changed or a credential is suspected to be compromised, the system should invalidate the relevant sessions and require a fresh authentication. Password verification should use a rate limit for repeated guesses and a timing-safe comparison performed by the password library.

## Multi-factor authentication

Authentication factors are commonly grouped into:
- Something the user knows.
- Something the user has.
- Something the user is.

Using two factors from different categories is generally stronger than using two instances of the same category. The threat model matters: a compromised computer, intercepted SMS, or compromised authenticator can change which method is preferable.

## Biometrics

Biometric systems compare a measured sample against an enrolled reference. A decision threshold trades off false matches and false non-matches.

- **False Match Rate (FMR):** rate at which an impostor is incorrectly accepted.
- **False Non-Match Rate (FNMR):** rate at which a legitimate user is incorrectly rejected.

A stricter threshold generally reduces false matches but may increase false non-matches. The appropriate threshold depends on the consequences of each error.

## Challenge-response

Challenge-response protocols use a fresh challenge to demonstrate knowledge of a secret without simply transmitting the secret itself. Challenges should be unpredictable and protocol messages must be bound to the intended session and context to prevent replay or reflection attacks.

## Personal Research

This section contains supplementary information researched independently to expand on the original course material.

Current digital identity guidance distinguishes identity assurance, authenticator assurance and session management. It recommends offering phishing-resistant authentication at higher assurance levels and treating SMS or voice as less resistant to impersonation than passkeys or hardware-backed authenticators.

For password storage, widely used recommendations favour Argon2id or, where unavailable, scrypt or bcrypt. The library should manage the salt and the algorithm settings should be tuned to the supported server hardware. Fast general-purpose hashes are unsuitable for password verification because they allow many guesses in parallel.

### References

- [NIST SP 800-63B, Digital Identity Guidelines](https://pages.nist.gov/800-63-4/sp800-63b.html)
- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)

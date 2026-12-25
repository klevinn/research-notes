# Encryption

## Purpose

Encryption is primarily used to protect confidentiality. A plaintext message is transformed into ciphertext using a cryptographic key. Decryption uses the appropriate key to recover the plaintext.

A secure encryption scheme should remain secure even when an attacker knows the algorithm. Security should depend on keeping the key secret, not on hiding how the algorithm works.

## Symmetric-key encryption

Symmetric encryption uses the same secret key, or closely related secret key material, for encryption and decryption.

The main challenge is key distribution: communicating parties need a secure way to obtain the shared key. If an attacker obtains the key, confidentiality may be lost.

## Threat models and attack goals

Attacks can be described by the attacker's capabilities and objectives. Common objectives include:

- **Total break:** recover the secret key.
- **Partial break:** recover plaintext or useful information about it.
- **Distinguishability:** distinguish ciphertexts or make a meaningful guess about which plaintext was encrypted.

A security definition should specify the attacker's capabilities, such as whether they can obtain known plaintexts, choose plaintexts, or request decryptions.

## Block cipher modes

A block cipher encrypts fixed-size blocks. A mode of operation explains how to use the cipher for messages longer than one block.

### ECB

Electronic Codebook mode encrypts each block independently. Identical plaintext blocks under the same key produce identical ciphertext blocks, revealing patterns. It generally should not be used for ordinary multi-block data encryption.

### CBC

Cipher Block Chaining combines each plaintext block with the previous ciphertext block before encryption. The first block uses an initialisation vector (IV).

Important properties:
- The IV must be selected according to the scheme's security requirements.
- Reusing or predictably selecting IVs can expose information.
- Decryption of a block can be performed in parallel, while encryption depends on the previous ciphertext block.
- Changes to a ciphertext block can affect the corresponding plaintext block and the following block.

CBC encryption alone does not provide integrity or authenticity. A separate authentication mechanism is needed, and the order and construction of encryption and authentication matter.

### CTR

Counter mode encrypts successive counter values to generate a keystream, which is combined with plaintext using XOR. It supports parallel processing and does not require padding in the same way as block-aligned modes.

A counter/nonce must not be reused with the same key. Reuse can repeat the keystream and reveal relationships between plaintexts.

## Malleability and integrity

Some encryption modes are malleable: an attacker may be able to modify ciphertext in a way that causes predictable changes to the decrypted plaintext, even without learning the key.

Confidentiality does not automatically provide integrity. Authenticated encryption, or a correctly designed encryption-and-MAC construction, should be used where both properties are required.

## Padding and padding-oracle risks

Block cipher modes that require block-aligned input may use padding. If a system reveals whether decrypted padding is valid, the response can become an oracle that leaks information about plaintext.

Applications should avoid exposing distinguishable error behaviour and should use authenticated encryption or an appropriately designed encrypt-then-authenticate construction.

# CS2107 - Information Security

A public-facing set of independently rewritten topic notes for CS2107. The topic content is based primarily on the supplied personal Markdown notes, with the course lecture materials used as supporting context. The original personal notes and their phrasing are not included.

## Repository structure

```text
CS2107/
├── README.md
├── fundamentals/
│   └── introduction/
│       └── README.md
├── cryptography/
│   ├── encryption/
│   │   └── README.md
│   ├── public-key-cryptography/
│   │   └── README.md
│   └── authenticity-and-hashing/
│       └── README.md
├── authentication/
│   └── authentication/
│       └── README.md
├── trust-and-certificates/
│   └── public-key-infrastructure/
│       └── README.md
├── network-security/
│   └── network-security/
│       └── README.md
├── software-security/
│   └── secure-programming/
│       └── README.md
├── web-security/
│   └── web-security/
│       └── README.md
└── access-control/
    └── access-control/
        └── README.md
```

## Topic index

| Folder | Coverage |
|---|---|
| [Introduction](fundamentals/introduction/README.md) | Security requirements and threat modelling |
| [Encryption](cryptography/encryption/README.md) | Symmetric encryption, block cipher modes, malleability, and padding-oracle risks |
| [Public-Key Cryptography](cryptography/public-key-cryptography/README.md) | RSA, Diffie-Hellman, digital signatures, and forward secrecy |
| [Authenticity and Hashing](cryptography/authenticity-and-hashing/README.md) | Hash properties, birthday bound, MACs, signatures, and Merkle trees |
| [Authentication](authentication/authentication/README.md) | Passwords, multi-factor authentication, biometrics, and challenge-response |
| [PKI](trust-and-certificates/public-key-infrastructure/README.md) | Certificates, CAs, chain of trust, expiry, and revocation |
| [Network Security](network-security/network-security/README.md) | Network attacker capabilities and network security controls |
| [Secure Programming](software-security/secure-programming/README.md) | Memory safety, format strings, TOCTTOU, and mitigations |
| [Web Security](web-security/web-security/README.md) | Cookies, SOP, CSRF, XSS, and SQL injection |
| [Access Control](access-control/access-control/README.md) | DAC, MAC, RBAC, ACLs, capabilities, Unix permissions, Bell-LaPadula, and Biba |

## Source and scope

The supplied `notes/` Markdown files are the primary source for the topic sequence and core concepts. The lecture PDFs provide supporting course context. Tutorial notes were used to identify practical application areas and common reasoning tasks.

The repository intentionally excludes:
- Personal assignment write-ups and submitted PDFs.
- Individual exploit scripts, payloads, challenge flags, and challenge solution artefacts.
- Personal midterm/final revision notes and cheat sheets.
- Tutorial answer PDFs and completed personal tutorial solutions.
- Packet captures and other raw challenge artefacts.
- Embedded screenshots and image dumps from the personal note vault.

This repository is intended to be a public learning reference, not a publication of personal notes or course assessment answers.

## Security and redistribution

Before publishing, inspect the original archive and any files you later add. Do not upload credentials, private keys, tokens, challenge flags, personal identifiers, or exploit artefacts. Course-provided slides, worksheets, and PDFs may have redistribution restrictions and are not copied here.

## Disclaimer

These are independently written study notes, not an official NUS publication and not endorsed by the course teaching team. Cryptographic and security recommendations can change. Use current standards and trusted libraries rather than implementing cryptographic primitives yourself.

# 03 – Enterprise Security

## Overview

Enterprise security involves the strategies, techniques, and processes used to protect an organisation's IT assets against unauthorised access and risks that may affect confidentiality, integrity, or availability.

As an organisation's attack surface expands, relying only on perimeter security becomes insufficient.

## 1. Defence in Depth

Defence in depth is a layered security approach that uses multiple, overlapping security controls to achieve the same security objective.

If one security control fails, another control may still provide protection.

### Control Diversity

Control diversity involves using different categories of controls to achieve the same security objective.

Organisations may also use products from different vendors to reduce reliance on a single security solution.

## 2. Security Architecture

A security architecture consists of preventive, detective, and corrective controls implemented to protect an organisation.

The architecture should be designed according to:
- Business requirements.
- Assessed risks.
- Security objectives.
- The organisation's infrastructure.

A security architecture diagram should illustrate how the selected security components work together using a defence-in-depth approach.

## 3. Authentication

Authentication is the process of verifying the identity of a user or process.

### Directory Services

Directory services provide a centralised database of usernames, passwords, computers, and other device information.

Examples include:
- Microsoft Active Directory.
- OpenLDAP.

### Attestation

Attestation provides hardware information that can be checked to establish whether a device is trusted.

The lecture mentions TPM-based hardware encryption and hardware identifiers as examples.

### Multi-Factor Authentication (MFA)

MFA requires two or more forms of authentication.

The three categories are:

1. **Something you know:** Passwords, PINs, or patterns.
2. **Something you have:** Smartcards, USB tokens, or generated authentication codes.
3. **Something you are:** Biometrics such as facial recognition and fingerprints.

## 4. Operating System Hardening

Operating system hardening involves improving system security by reducing weaknesses and unnecessary exposure.

The lecture covers measures such as:
- Configuring password protection and lockout policies.
- Disabling unnecessary accounts.
- Limiting account privileges.
- Disabling unnecessary services.

## 5. Other Enterprise Security Areas

The Enterprise Security lecture also covers:
- Endpoint security.
- Network security.
- Web Application Firewalls (WAF).
- Patch management.

These controls contribute to a layered security architecture.

## Related Project Work

Enterprise security concepts are central to the group project, where each team member selects and implements security solutions that address the chosen threats.
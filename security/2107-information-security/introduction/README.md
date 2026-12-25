# Introduction to Information Security

## Security requirements

Information security aims to protect systems and information from unauthorised actions and disruptive failures. The core requirements are:

- **Confidentiality:** information is disclosed only to authorised parties.
- **Integrity:** information and system state are modified only in authorised ways.
- **Availability:** systems and information remain accessible to authorised users when required.

Other important properties include:

- **Authenticity:** an entity or piece of information is what it claims to be.
- **Authentication:** a process for verifying an identity or claimed source.
- **Non-repudiation:** evidence that makes it difficult for a party to credibly deny a particular action or communication.

These properties overlap, but they are not interchangeable. For example, encryption can protect confidentiality without proving who sent a message.

## Threat modelling

A threat model describes what an attacker can do, what they want to achieve, and which assets or security properties are at risk.

When analysing a scenario:

1. Identify the assets and the parties involved.
2. Identify the attacker and their capabilities.
3. Identify the communication channels and trust boundaries.
4. State the security requirements.
5. Consider possible attacks and suitable controls.

Distinguish passive capabilities, such as observing traffic, from active capabilities, such as modifying, injecting, or blocking messages.

## System failures and security

Failures may arise from operator mistakes, hardware problems, poor implementation, misconfiguration, or deliberate attacks. A system that is reliable under ordinary conditions may still be vulnerable to an attacker who deliberately exploits its assumptions.

Security controls should be evaluated against a stated threat model rather than described as universally secure.

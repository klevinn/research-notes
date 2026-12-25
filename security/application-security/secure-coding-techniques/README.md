# Topic 02a - Secure Coding Techniques

## Overview

Secure coding techniques aim to reduce vulnerabilities during software development.

The lecture emphasises that building perfect software is impossible, but developers should apply practices that improve software security and reliability.

## Basic Application Security Guidelines

The lecture organises secure application development into three broad areas.

### 1. Secure the Input

- Validate all input.
- Limit maximum input length.
- Check numerical bounds, including minimum and maximum values.
- Ensure appropriate encoding.

Input received from an untrusted source should be treated as a potential security risk.

### 2. Adopt Secure Application Processing

- Avoid dangerous language constructs.
- Check bounds.
- Ensure exception safety.
- Adopt good programming practices.
- Test and verify using appropriate tools.
- Request only sufficient privileges.
- Exit safely.

### 3. Produce Safe Output

Applications should communicate safely with external systems and users.

Output handling is another part of the application-security process and should not be overlooked.

## Common Software Vulnerabilities

The lecture identifies five broad categories:

1. Unvalidated input
2. Buffer overflow
3. Race condition
4. Access-control problem
5. Weaknesses in authentication, authorisation or cryptographic practices

## Unvalidated Input

Input received from an untrusted source is a potential attack target.

Examples include:

- **Buffer overflow:** Input designed to overwrite program execution space.
- **Cross-site scripting:** Input containing scripts that may execute in another user's browser.
- **Command injection:** Input modified to contain executable commands.

Validation should be applied to all relevant input sources.

The lecture specifically advises against checking only for illegal input. It also recommends limiting input length and checking numerical ranges.

## Buffer Overflow

A buffer overflow occurs when data exceeds the allocated space of a buffer.

The practical implications depend on how the affected program handles memory and input.

The lecture's tutorial material also discusses unsafe copying operations and the importance of using safer alternatives.

## Race Conditions

A race condition can occur when multiple threads or processes access shared resources and the outcome depends on the timing of their execution.

The accompanying practical demonstrates a race condition in a multithreaded Python program and introduces synchronisation as a way to address it.

## Access Control and Authentication

Applications should enforce appropriate access restrictions and avoid relying on weak authentication or authorisation practices.

Security features should be considered as part of the application's overall design rather than treated as isolated additions.

## Key Takeaways

- Validate input from all untrusted sources.
- Apply bounds checking and safe processing practices.
- Avoid dangerous programming constructs.
- Consider concurrency-related risks.
- Use testing and verification tools to identify security problems.

## Topic 02b - Threat Modelling

## Overview

Threat modelling is a process for understanding security threats to a system, determining the risks associated with those threats and establishing suitable mitigations.

It examines a system from an adversary's perspective to anticipate potential attack goals and scenarios.

## Key Terminology

| Term | Description |
|---|---|
| Threat | Something that can cause harm. |
| Countermeasure | A measure that reduces risk. |
| Vulnerability | An exploitable weakness. |
| Asset | A valuable resource. |
| Risk | The chance of harm occurring. |

## When Should Threat Modelling Be Performed?

The lecture places threat modelling during the design stage of software development.

Identifying security issues early can reduce the cost of correcting defects later.

The lecture illustrates this using a relative cost-of-defects model, where the cost of fixing problems increases as they are discovered later in the development process.

## Benefits of Threat Modelling

Threat modelling can:

- Identify threats before coding begins.
- Reduce the cost of addressing security flaws.
- Validate system architecture and design.
- Contribute to risk management.
- Support attack-surface reduction.
- Guide code reviews.
- Help guide penetration testing.

## Threat Modelling Process

The lecture presents the following steps:

1. Define security requirements.
2. Create an application diagram.
3. Identify threats.
4. Mitigate threats.
5. Validate that threats have been mitigated.

## Creating an Application Diagram

An application diagram helps identify the system's structure and security boundaries.

The lecture highlights:

- Trust boundaries
- Data flows
- Entry points

These elements help establish where information enters, moves through and leaves a system.

## STRIDE

The lecture introduces STRIDE as a threat-identification framework.

STRIDE categories:

- **Spoofing:** Impersonating another identity.
- **Tampering:** Unauthorised modification of data.
- **Repudiation:** Denying an action or transaction.
- **Information Disclosure:** Exposing information to unauthorised parties.
- **Denial of Service:** Disrupting the availability of a system.
- **Elevation of Privilege:** Obtaining permissions beyond those authorised.

## Key Takeaways

Threat modelling is a proactive security activity. It helps developers understand potential threats before implementation and provides a structured way to identify, mitigate and validate security risks.


# Topic 03a - Web Application Security 1

## Overview

This lecture introduces web application security through data encoding, web application tools, vulnerabilities and threats.

## Data Encoding

Encoding converts data from one representation into another.

Character encoding is used to represent text as binary data.

### ASCII

ASCII stands for American Standard Code for Information Interchange.

The lecture explains that ASCII uses seven bits, allowing it to represent 128 characters.

An eight-bit byte can represent 256 possible values.

### Unicode

Unicode provides a standard for representing characters from different writing systems.

The lecture introduces three common Unicode encodings:

| Encoding | Description from lecture |
|---|---|
| UTF-8 | Uses one to four bytes. Values 0-127 use the first byte and match ASCII. |
| UTF-16 | Uses two or four bytes. |
| UTF-32 | Uses four bytes. |

### Base64 Encoding

Base64 represents binary data using printable characters.

It is useful when binary data needs to be stored or transferred through a medium designed to handle textual data.

Base64 is an encoding method, not encryption.

### HTML Encoding

HTML encoding represents certain characters in a form that can be safely displayed in HTML.

This is relevant when applications handle user-supplied text and display it in web pages.

## Web Application Security Tools

The lecture introduces tools used to examine web applications and their behaviour.

The practical materials later use OWASP ZAP to inspect browser-to-server messages and explore vulnerabilities in OWASP Juice Shop.

## Web Application Vulnerabilities and Threats

The lecture introduces the relationship between data representation, web application behaviour and security risks.

Correct handling of input, output and encoded data is important when building secure web applications.

## Key Takeaways

- Character encoding determines how text is represented.
- ASCII and Unicode support different character representations.
- Base64 is encoding, not encryption.
- HTML encoding is relevant to safe handling and display of web content.
- Web application testing tools help developers examine application behaviour.

## Topic 03b - Web Application Security 2

## Overview

This lecture introduces the OWASP Top 10 and common web application vulnerabilities.

It uses the OWASP Top 10 2017 classification.

## OWASP

The Open Worldwide Application Security Project (OWASP) provides resources and projects related to application security.

The lecture describes the OWASP Top 10 as an awareness document rather than a formal standard.

It also references tools and resources such as:

- OWASP Zed Attack Proxy
- WebScarab
- Juice Shop
- WebGoat
- OWASP API Security Top 10
- Application Security Verification Standard
- OWASP Proactive Controls
- OWASP Testing Guide

## OWASP Top 10 - 2017

The lecture lists the following categories:

| Category | Vulnerability |
|---|---|
| A1 | Injection |
| A2 | Broken Authentication |
| A3 | Sensitive Data Exposure |
| A4 | XML External Entities (XXE) |
| A5 | Broken Access Control |
| A6 | Security Misconfiguration |
| A7 | Cross-Site Scripting (XSS) |
| A8 | Insecure Deserialization |
| A9 | Using Components with Known Vulnerabilities |
| A10 | Insufficient Logging & Monitoring |

These are the classifications used in the supplied 2017 lecture material.

## A1 - Injection

Injection occurs when an application causes an interpreter to process unintended commands or data as executable instructions.

The lecture mentions several forms:

- SQL injection
- Operating-system command injection
- LDAP injection
- XPath injection
- NoSQL injection
- XML-related injection

### Prevention

The lecture recommends:

- Avoiding interpreters where possible.
- Using interfaces that support bind variables.
- Using prepared statements or parameterised stored procedures.
- Encoding user input before passing it to an interpreter where appropriate.
- Applying whitelist input validation.
- Using SQL controls such as `LIMIT` where appropriate.

Bind variables help the interpreter distinguish between code and data.

## Key Takeaways

- OWASP Top 10 is an awareness resource for common web application security risks.
- Injection vulnerabilities arise when untrusted input is interpreted as instructions.
- Parameterised queries and appropriate input validation are important prevention techniques.
- The OWASP 2017 classification should be treated as historical course material, not the current OWASP list.

## Topic 03c - Web Application Security 3

## Overview

This lecture continues the study of web application security and focuses on additional OWASP Top 10 categories and security controls.

The supplied lecture uses the OWASP Top 10 2017 classification.

## A6 - Security Misconfiguration

Security misconfiguration can occur in many parts of an application environment, including:

- Operating systems
- Web servers
- Application servers
- Frameworks
- Database management systems
- Networks
- Custom application code

Potential consequences include unauthorised access and the theft or modification of data.

### Examples

The lecture provides examples such as:

1. Directory listing being enabled on a server.
2. Application servers returning stack traces to users.
3. Vulnerable sample applications remaining on production servers.

### Prevention

The lecture discusses hardening practices, including keeping software up to date and disabling or removing unnecessary services and features.

It also discusses protecting configuration information, including connection strings.

## Other OWASP Top 10 Categories

The lecture continues the OWASP 2017 discussion, including:

- Insecure deserialization
- Using components with known vulnerabilities
- Insufficient logging and monitoring

## Security Controls

Security controls should be used to reduce the likelihood and impact of vulnerabilities.

The lecture connects application-security controls with the risks introduced by insecure configurations and other application weaknesses.

## Key Takeaways

- Security misconfiguration can occur throughout the application environment.
- Default or unnecessary features can introduce security risks.
- Configuration information should be protected.
- Software and deployed environments should be maintained and hardened.
- Logging and monitoring are important parts of application security.

## Personal Research

This section contains supplementary information researched independently to expand on the original course material.

The OWASP Top 10 is updated periodically. The 2025 release groups current web risks under categories that differ from the 2017 courseware. The historical 2017 names in this document should therefore be used to understand the original lectures, not as the current OWASP ranking.

The 2025 list includes Broken Access Control, Security Misconfiguration, Software Supply Chain Failures, Cryptographic Failures, Injection, Insecure Design, Authentication Failures, Software or Data Integrity Failures, Security Logging and Alerting Failures, and Mishandling of Exceptional Conditions.

These categories overlap. For example, SQL injection is an injection failure, while weak key selection or outdated cryptographic algorithms is a cryptographic failure. Choosing the appropriate category in a threat model is useful, but the specific failure and mitigation should be described rather than inferred from the category name alone.

### References

- [OWASP Top 10:2025](https://owasp.org/Top10/2025/)
- [OWASP Application Security Verification Standard](https://asvs.owasp.org/)


# Gaining Access

## 1. Overview

The gaining access phase follows information gathering and vulnerability identification.

It concerns understanding how vulnerabilities may be exploited and how weaknesses in a system could result in unauthorised access.

The lectures cover:
- Exploitation.
- Types of exploits.
- Privilege escalation.
- Shellcode.
- Network sniffing.
- Password attacks.

These concepts are studied to understand security weaknesses and how systems can be better protected.

## 2. Exploitation

An exploit is code or a technique that takes advantage of a vulnerability.

Successful exploitation may provide access to a system, although the resulting access may initially have limited privileges.

The lecture distinguishes between several categories of exploits.

### 2.1 Server-Side Exploits

Server-side exploits target vulnerabilities in services running on a server.

A vulnerable listening service may allow an attacker to execute code or affect the system.

### 2.2 Client-Side Exploits

Client-side exploits rely on a client application interacting with malicious content.

The lecture gives examples involving malicious web content and links in emails.

### 2.3 Consequences of Exploitation

The lecture highlights that exploitation can cause:
- Service crashes.
- System instability.
- Violations of system integrity.
- Data exposure.

This reinforces the importance of ensuring that testing is authorised and that the rules of engagement account for potential disruption.

## 3. Privilege Escalation

Privilege escalation occurs when an account or process obtains permissions beyond its existing level.

The lecture explains that gaining initial access does not necessarily provide administrator or root privileges.

It introduces three categories:

### 3.1 Race Conditions

A race condition is a flaw that occurs when the timing or ordering of events affects the correctness of a program.

### 3.2 Kernel Exploits

Kernel exploits target weaknesses in the operating system kernel.

The lecture describes how kernel-level weaknesses may allow code to operate with elevated privileges.

### 3.3 High-Privileged Application Exploits

These involve vulnerabilities in applications that already operate with elevated privileges.

The underlying security issue is that a weakness in a privileged application may have consequences beyond the application's normal user-level permissions.

## 4. Shellcode

Shellcode is a small piece of code associated with exploitation.

The lecture distinguishes between remote and local shellcode.

### 4.1 Remote Shellcode

Remote shellcode is associated with gaining access to a target system over a network.

The lecture introduces two common conceptual types:

- Port-binding shellcode.
- Connect-back shellcode.

These differ in the direction and arrangement of the resulting network connection.

### 4.2 Local Shellcode

Local shellcode is associated with local vulnerabilities.

Unlike remote shellcode, the lecture explains that local shellcode does not perform network operations.

## 5. Network Sniffing

A sniffer is a tool used to capture network traffic transmitted between systems.

The lecture introduces the concept of promiscuous mode, where a network interface can capture traffic beyond frames specifically addressed to its own MAC address.

Sniffing is relevant to understanding how network traffic may be exposed and why sensitive information should be protected in transit.

## 6. Password Attacks

The lecture introduces password attacks as one of the areas associated with gaining access.

Password security is important because weak or exposed credentials can undermine other security controls.

The practical materials also include a password-related exercise.

## 7. Security Implications

The gaining access phase highlights several important security considerations:

- Services should be patched and configured securely.
- Applications should be reviewed for vulnerabilities.
- Privileged applications require particular care.
- Network communications should be protected.
- Passwords and authentication information must be safeguarded.
- Security testing must remain within its authorised scope.

## 8. Key Takeaways

- Exploitation takes advantage of vulnerabilities.
- Server-side and client-side exploits affect different parts of an environment.
- Initial access does not necessarily provide administrative privileges.
- Privilege escalation concerns obtaining higher permissions.
- Shellcode can be categorised into remote and local types.
- Network sniffing demonstrates the importance of protecting traffic.
- Password security is an important part of access control.
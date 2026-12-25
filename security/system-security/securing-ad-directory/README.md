# 05 - Securing Active Directory Domain Services

## Overview

Active Directory is a critical component of a Windows domain environment and can become a target for cyberattacks.

This topic examines the risks associated with AD DS and the security configurations used to protect domain controllers and directory services.

## 1. Risks Associated with AD DS

The lecture identifies several categories of risk:

- Network security risks.
- Authentication attacks.
- Privilege escalation.
- Denial-of-Service attacks.
- Operating system, system, service, and application attacks.
- Operational risks.
- Physical security threats.

## 2. Securing Domain Controllers Through GPOs

An Active Directory domain usually contains two or more domain controllers to provide redundancy.

Managing security settings individually across multiple domain controllers can be administratively difficult.

GPOs help maintain consistent security configurations across domain controllers.

## 3. Default Domain Policy vs Default Domain Controller Policy

The lecture distinguishes between two default policies.

### Default Domain Policy

- Applies across the domain.
- Affects users, computers, domain controllers, and servers.

### Default Domain Controller Policy

- Linked to the Domain Controllers OU.
- Applies specifically to domain controllers.

## 4. GPO Security Settings

The lecture identifies several settings used to enhance domain controller security:

- Account policies, including password and account lockout policies.
- Local policies, including auditing and user rights.
- Event log configuration.
- Windows Firewall with Advanced Security.
- Restricted Groups.
- System Services.
- Advanced Audit Policy.

## 5. Restricted Groups

Restricted Groups allows administrators to control group membership and group configuration through Group Policy.

It helps maintain consistency in security-sensitive group memberships.

## 6. System Services

Unnecessary services should be disabled when they are not required for the domain controller's role.

This reduces the system's attack surface.

## 7. Advanced Audit Policy

Advanced Audit Policy provides more granular auditing configurations.

It helps administrators monitor security-related events through event logs.

## 8. Planning for Secure AD Services

The lecture highlights several considerations:

- Secure user accounts and passwords.
- Protect groups with elevated privileges.
- Review privileged group membership.
- Audit authentication and resource access.
- Establish account deprovisioning and cleanup processes.
- Maintain appropriate security configurations across domain controllers.

## Key Takeaway

Active Directory security requires consistent policy enforcement, controlled privileges, auditing, and regular administration of accounts and services.
# 04 - Implementing Group Policy Objects

## Overview

Group Policy Objects (GPOs) allow administrators to centrally manage and configure settings on Windows computers and user accounts.

They help reduce the administrative workload of managing individual machines.

## 1. Types of Group Policy Objects

The lecture introduces two general types:

### Local GPOs

Apply to a local computer and its users.

The lecture identifies several local policy scopes:
- Local Computer Policy.
- Administrators Local Group Policy.
- Non-Administrators Local Group Policy.
- User-specific Local Group Policy.

### Domain GPOs

Also known as Active Directory GPOs.

They allow policies to be applied across computers and accounts within a domain.

## 2. Local Group Policy Editor

Local GPOs can be managed using the Local Group Policy Editor.

The lecture identifies `gpedit.msc` as the command used to access the editor.

## 3. GPO Configuration Areas

GPO settings are divided into two main areas:

### Computer Configuration

Applies settings to the computer and affects users who log on to it.

It includes:
- Software Settings.
- Windows Settings.
- Administrative Templates.

### User Configuration

Applies settings according to the user account.

It also includes:
- Software Settings.
- Windows Settings.
- Administrative Templates.

## 4. Administrative Templates

Administrative Templates contain registry-based policy settings used to configure:
- Operating system behaviour.
- Windows components.
- Applications and programs.

## 5. GPO Activation

The lecture identifies several ways policies are activated:
- During computer startup.
- During user logon.
- Through the `gpupdate` command.
- Through periodic background refresh.

The supplied lecture describes a default refresh interval of 90 minutes with a random 30-minute offset for domain clients.

## 6. GPO Processing

GPO processing follows a hierarchy involving local, site, domain, and OU policies.

The order and linking of policies influence the effective settings applied to users and computers.

The lecture also covers policy inheritance and enforced GPOs.

## Key Takeaway

GPOs provide a centralised way to enforce consistent configurations and security policies across Windows systems.
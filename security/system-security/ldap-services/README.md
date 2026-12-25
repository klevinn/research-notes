# 10 - LDAP Service

## Overview

Lightweight Directory Access Protocol (LDAP) provides a standardised way to access directory services over a network.

The lecture focuses on OpenLDAP and its use in centralised Linux user account management.

## 1. Background

Linux user accounts are traditionally stored locally in:

```text
/etc/passwd
/etc/shadow
```

In an environment with multiple Linux machines, administrators may need to create and maintain identical accounts on each system.

This becomes difficult to manage as the number of machines increases.

LDAP provides a centralised alternative.

## 2. LDAP

LDAP is a standardised protocol for accessing directory information over a network.

Directory services store information in a hierarchical structure optimised for searching.

Information may include:
- User accounts.
- Groups.
- Network infrastructure details.
- IP addresses and MAC addresses.

## 3. OpenLDAP

OpenLDAP is a popular open-source implementation of LDAP for Linux systems.

It provides LDAP server and client applications.

The server process is identified as `slapd`.

## 4. OpenLDAP Database Structure

Unlike a relational SQL database, OpenLDAP stores information in a hierarchical structure known as the Directory Information Tree (DIT).

### Directory Information Tree

The DIT consists of entries arranged in a tree structure.

Each entry can contain multiple attributes.

Each entry is identified by a Distinguished Name (DN).

Example:

```text
uid=jsmith,ou=People,dc=example,dc=com
```

A DN must be unique within its DIT.

## 5. LDAP Attributes and Schemas

LDAP attributes describe the information stored in directory entries.

The lecture introduces common X.500 attribute types, including:
- `CN` - Common Name.
- `L` - Locality Name.
- `ST` - State or Province.
- `O` - Organisation.
- `OU` - Organisational Unit.
- `C` - Country.
- `DC` - Domain Component.
- `UID` - User ID.

Schemas define the available attribute types and object classes.

For roaming user account authentication, the lecture identifies:
- Core schema.
- COSINE schema.
- NIS schema.
- InetOrgPerson schema.

## 6. Basic OpenLDAP Operations

The lecture introduces four common LDAP commands:

| Command | Purpose |
|---|---|
| `ldapsearch` | Searches for directory entries. |
| `ldapadd` | Adds new entries. |
| `ldapmodify` | Modifies existing entries. |
| `ldapdelete` | Deletes entries. |

## 7. LDAP Data Interchange Format (LDIF)

LDIF is a text-based format used to represent LDAP entries and operations.

LDIF files generally use the `.ldif` extension.

They can be used to:
- Add entries.
- Modify attributes.
- Rename entries.
- Delete entries.

## 8. OpenLDAP Configuration

OpenLDAP stores its server configuration in a dedicated configuration DIT.

The root of this configuration structure is:

```text
cn=config
```

Configuration attributes are commonly prefixed with `olc`, indicating online configuration.

The lecture introduces attributes such as:
- `olcDatabase`
- `olcAccess`
- `olcRootDN`
- `olcRootPW`

## 9. LDAP Authentication

LDAP can centralise user authentication across multiple Linux systems.

The lecture explains that Linux LDAP authentication is commonly implemented through PAM.

It also introduces Simple Authentication and Security Layer (SASL), which supports different LDAP authentication mechanisms.

## 10. Name Service Switch

The assignment also refers to Name Service Switch (NSS).

NSS provides an interface through which Linux applications and system services retrieve information such as users and groups from different sources.

These sources may include local files and remote directory services.

## Key Takeaway

LDAP provides centralised directory information, while PAM and NSS allow Linux systems to integrate that information into their authentication and account lookup processes.
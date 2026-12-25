# 02 - Microsoft Windows Active Directory

## Overview

Microsoft Active Directory Domain Services (AD DS) is a directory service implemented by Microsoft for managing network resources and identities within a Windows environment.

## 1. Components of Active Directory Domain Services

The lecture identifies several components:

- **Domain Controller:** Handles network resource authentication and authorisation.
- **Group Policy Management and Enforcement:** Provides centralised configuration and policy management.
- **Kerberos Authentication Service:** Provides authentication within the domain.
- **DNS:** Supports name resolution and domain services.

## 2. Services That Rely on AD DS

Other Windows services can use Active Directory, including:
- Certificate Services.
- Rights Management Services.
- Active Directory Federation Services.

## 3. Active Directory Objects

Active Directory stores information using objects.

Objects can be grouped into:
- **Resources:** Such as printers.
- **Security Principals:** Such as users, groups, and computer accounts.

Security principal objects are assigned a unique Security Identifier (SID).

The AD schema defines the object classes and attributes supported by the directory.

## 4. Domains, Trees and Forests

### Domain

A logical grouping of network objects that share the same Active Directory database.

### Tree

A collection of one or more domains within a contiguous namespace, connected through a transitive trust hierarchy.

### Forest

A collection of one or more trees sharing a common global catalog, directory schema, logical structure, and configuration.

The forest represents the security boundary for accessible objects within the environment described by the lecture.

## 5. Organisational Units

Organisational Units (OUs) are used to logically group objects.

They can:
- Contain other OUs.
- Contain users, groups, and computer objects.
- Be linked to Group Policy Objects.
- Have delegated administrative permissions.

OUs differ from ordinary containers because they support Group Policy linking.

## 6. Active Directory Database Partitions

Active Directory uses three main database partitions:

- **Schema partition:** Contains object and attribute definitions.
- **Configuration partition:** Contains information about the forest's physical structure and configuration.
- **Domain partition:** Contains objects belonging to a particular domain.

The schema and configuration partitions replicate across the forest, while the domain partition replicates within its domain.

## 7. Global Catalog

The Global Catalog provides a searchable summary of objects across the forest.

It contains selected attributes of objects from different domains, allowing efficient searches without requiring a complete query against every domain.

## 8. Kerberos Authentication

Kerberos is the default authentication method used by Active Directory.

The lecture introduces the following process:

1. A client requests a Ticket Granting Ticket (TGT) from the Key Distribution Center (KDC).
2. The KDC verifies the client's credentials.
3. The client receives an encrypted TGT and session key.
4. When accessing a network service, the client presents its TGT to the Ticket Granting Service (TGS).
5. The TGS verifies the request and provides a service session key.
6. The client presents the service credentials to the requested resource.

## Key Takeaway

Active Directory provides centralised identity and resource management through domains, forests, database partitions, and authentication services.
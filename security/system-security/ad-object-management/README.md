# 03 - Active Directory Object Management

## Overview

This topic covers the management of objects within Active Directory, including users, groups, computers, containers, and Organisational Units.

## 1. Active Directory Objects

Active Directory represents network resources as objects.

Common object types include:

- **User:** Contains information about users, including names and login credentials.
- **Contact:** Stores contact information for individuals associated with an organisation.
- **Printer:** Provides a reference to a network printer.
- **Computer:** Contains information about computers in the network.
- **Shared Folder:** Provides a reference to a shared folder.
- **Group:** Contains users, computers, contacts, or other groups.

Groups simplify administration by allowing permissions and access to be managed collectively.

## 2. Containers and Organisational Units

### Containers

Containers can hold other Active Directory objects, but they cannot contain OUs or be linked to Group Policy Objects.

### Organisational Units

OUs are special container objects that:
- Hold other AD objects.
- Can contain nested OUs.
- Support Group Policy linking.
- Support delegated administrative permissions.

## 3. Active Directory Users and Computers (ADUC)

ADUC is a graphical management tool used to:
- Create and delete objects.
- Modify object attributes.
- Create and manage OUs.
- Move objects within the directory.
- Manage user and group accounts.

## 4. User Object Attributes

The lecture introduces mandatory attributes, including:
- `cn` - Common Name.
- `sAMAccountName` - Security Account Manager account name.

These attributes help identify and manage user objects.

## 5. Security Identifiers

Every Active Directory security principal receives a unique Security Identifier (SID) when created.

Windows uses SIDs for security management.

Deleting an object and recreating it with the same attributes does not restore its original SID.

## 6. Advanced Features in ADUC

Advanced Features provide access to additional management capabilities, including:
- Protecting objects against accidental deletion.
- Viewing and editing object attributes.
- Searching for directory objects.

## Key Takeaway

Active Directory object management allows administrators to organise and maintain users, groups, devices, and other resources within a centralised directory.
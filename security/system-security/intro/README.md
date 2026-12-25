# 01 - Introduction to Directory Services

## Overview

This topic introduces directory services and their role in managing shared network resources.

## 1. What Is a Directory Service?

A directory service provides a centralised way to locate, manage, and administer network resources.

These resources include:
- Disk volumes, folders, and files.
- Printers.
- Users and groups.
- Credentials.
- Other network devices.

Each network resource is represented as an object with a collection of attributes.

Every object is associated with a namespace or domain and must have a unique identity within that namespace.

## 2. X.500 Directory Access Protocol

Before standardised directory access protocols existed, different directory services used customised protocols.

The X.500 Directory Access Protocol was developed by the ITU/ISO during the 1980s.

Directory services that existed before X.500 included:
- DNS.
- Windows NT domains.
- Network Information Service (NIS).

Examples of directory services introduced after X.500 include:
- Microsoft Active Directory.
- Apache Directory Server.
- OpenLDAP.

## 3. Characteristics of Directory Services

A directory service provides:
- A single point for locating IT resources and services.
- Centralised information storage.
- Support for different object types and attributes.
- Search capabilities across network resources.
- Accessibility from different operating systems through standardised protocols.

Directory databases are optimised for searching rather than high-volume transactional data changes. Directory information is generally relatively stable.

## 4. Systems Administration Without Directory Services

Without directory services, administrators may need to:
- Create and maintain identical user accounts across multiple machines.
- Synchronise credentials manually.
- Manage shared resources independently.
- Handle password changes separately.

This increases administrative workload and the possibility of human error.

## 5. Directory Services Covered in the Module

The module focuses on two directory service implementations:

- Windows Active Directory.
- Linux OpenLDAP.

## Key Takeaway

Directory services simplify systems administration by providing a centralised information store for users, groups, devices, and shared network resources.
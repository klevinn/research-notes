# 06 - Relational Database Service (RDS)

**Original material:** `06_81002_RDS.pdf`

## Overview

Relational Database Service (RDS) is a managed relational database service. The lecture introduces database instances, backup and recovery, common applications, monitoring, security and migration.

## Key Areas

### 1. RDS Concepts

The slides compare building and managing databases independently with using a managed cloud database service.

They explain that RDS manages much of the underlying infrastructure and operating environment.

### 2. RDS Instances

This section covers:

- Database engines.
- Instance specifications.
- CPU, memory and storage.
- Network configuration.
- Different instance editions.

The lecture compares Basic, High-availability and Enterprise editions.

### 3. Backup and Recovery

The deck introduces:

- Automatic backups.
- Manual backups.
- Physical and logical backups.
- Instance backup files.
- Point-in-time recovery.
- Temporary instances.
- Cloned instances.
- Disaster recovery.

### 4. Typical Applications

The slides discuss common database deployment patterns, including:

- Read-only instances to distribute read workloads.
- Using Memcache and Redis for caching.
- Using OSS for diversified data storage.

### 5. Monitoring and Security

The lecture introduces monitoring through CloudMonitor and discusses database security features.

Topics include:

- CPU, memory and storage monitoring.
- Anti-DDoS protection.
- IP whitelisting.
- Resource Access Management (RAM).
- Database access control.
- Transparent Data Encryption (TDE).

### 6. Migration Service

The slides introduce Data Transmission Service (DTS) for migrating data between local databases and RDS.

They discuss different migration modes and the types of database objects that can be migrated.
# 07 - Managing and Recovering Active Directory Domain Services

## Overview

This topic examines the Active Directory database, its maintenance, and the procedures used to manage and recover directory services.

## 1. Active Directory Database

The Active Directory database is a core component of AD DS.

Database corruption or damage can result in the loss of directory information.

The database contains three main partitions:

- **Domain:** Contains domain objects such as users, groups, computers, and GPOs.
- **Configuration:** Contains forest and domain configuration, physical topology, sites, subnets, and services.
- **Schema:** Defines AD object classes and attributes.

## 2. Partition Replication

Active Directory automatically replicates partitions across domain controllers.

| Partition | Replication scope |
|---|---|
| Domain | Domain controllers within the same domain |
| Configuration | Domain controllers across the forest |
| Schema | Domain controllers across the forest |

Replication provides redundancy and helps maintain directory consistency.

## 3. AD DS Database Files

The lecture identifies several important database files:

- `Ntds.dit` - Main AD DS database.
- `Edb*.log` - Transaction logs.
- `Edb.chk` - Database checkpoint file.
- `Edbres00001.jrs` and `Edbres00002.jrs` - Reserved transaction log files.

The default database location is `%SystemRoot%\NTDS`.

## 4. NTDSUTIL

`ntdsutil.exe` is a command-line utility used for Active Directory database management.

The lecture introduces its use for:
- Offline defragmentation.
- Creating and mounting snapshots.
- Moving database files.
- Cleaning database metadata.
- Managing domain controller removal and demotion.
- Resetting the Directory Services Restore Mode password.

## 5. Active Directory Domain Server States

The lecture describes three possible states:

### AD DS Started

The domain controller is online and actively providing directory services.

### AD DS Stopped

The directory service is stopped.

The lecture discusses using this state for offline maintenance and domain controller updates.

### Directory Services Restore Mode (DSRM)

A special recovery mode used for directory service restoration.

The lecture identifies DSRM as the mode required for system-state or backup restoration.

## 6. Active Directory Snapshots

A snapshot is an exact copy of the directory service at a historical point in time.

Snapshots can be created and mounted using NTDSUTIL.

The supplied lecture notes that snapshots are read-only and cannot directly restore AD data.

## 7. Windows Server Backup

Windows Server Backup can be used to back up important server data.

The lecture covers full-server backups, volume backups, and system-state backups.

Backup and restoration are important for maintaining the availability and recoverability of directory services.

## Key Takeaway

Active Directory recovery depends on understanding database components, replication, maintenance tools, and appropriate backup and restoration procedures.
# 02 - Physical Storage and Disk Structures

## Overview

This topic examines physical storage devices, hard disk interfaces, the computer boot process, and disk partition structures.

## 1. Physical Storage

The lecture introduces the components of a physical hard disk drive:

- Head Disk Assembly.
- Control Logic and Computer Interface Circuit Board.
- Computer Interface Standards.

It also covers internal and external hard disk interfaces.

Examples include:
- IDE.
- SATA.
- SCSI.
- USB.

## 2. Redundant Array of Independent Disks (RAID)

RAID combines multiple physical disks into a logical storage arrangement.

The lecture introduces RAID as part of understanding how data is stored across multiple drives.

Different RAID configurations provide different characteristics relating to performance, capacity, and redundancy.

## 3. Computer Boot Process

Understanding the boot process helps forensic examiners interpret the structures used to initialise a storage device and load an operating system.

The lecture examines the relationship between the BIOS, Master Boot Record, partitions, and operating system startup.

## 4. Master Boot Record

The Master Boot Record (MBR) is located in the first sector of a traditional partitioned disk.

A generic MBR contains:

| Structure | Size |
|---|---:|
| Bootstrap code area | 446 bytes |
| Partition entry 1 | 16 bytes |
| Partition entry 2 | 16 bytes |
| Partition entry 3 | 16 bytes |
| Partition entry 4 | 16 bytes |
| Boot signature | 2 bytes |

The boot signature is represented by `0x55AA`.

## 5. Partition Table

Each MBR partition entry contains information such as:
- Active or inactive status.
- Partition type.
- Starting sector.
- Number of sectors in the partition.

The lecture introduces the use of partition information to identify the structure and location of partitions on a disk.

## Key Takeaway

Understanding physical storage and disk structures helps forensic examiners interpret the layout of storage media and identify where file systems and data are located.
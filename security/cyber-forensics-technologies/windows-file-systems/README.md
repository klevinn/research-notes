# 03 – Windows File Systems

## Overview

This topic examines Windows file systems, particularly FAT and NTFS, and how their structures organise information on storage devices.

## 1. File Systems

A file system organises and stores data in designated areas of a storage medium.

It provides:
- Organisation of files and directories.
- Logical locations of stored data.
- Information about file creation, modification, and access.
- Methods for locating and retrieving stored information.

## 2. Windows File Systems

The lecture introduces several Windows file systems:

- FAT.
- NTFS.
- exFAT.
- ReFS.

The main focus of the lecture is FAT and NTFS.

## 3. File Allocation Table (FAT)

FAT is a file system that uses a File Allocation Table to track the allocation of clusters.

The lecture covers:
- FAT12.
- FAT16.
- FAT32.

The FAT file system uses information in its allocation table to identify which clusters belong to a file.

## 4. FAT Structures

The lecture examines structures such as:
- Volume Boot Record (VBR).
- File Allocation Table.
- Root directory.
- Data area.

These structures help explain how files and directories are organised within a FAT volume.

## 5. New Technology File System (NTFS)

NTFS is a Windows file system that uses the Master File Table (MFT) to organise file and directory information.

The lecture examines the NTFS volume structure and its metadata.

## 6. NTFS Structures

The lecture introduces important NTFS components, including:
- NTFS boot sector.
- Master File Table.
- File records.
- Data runs.
- Alternate Data Streams (ADS).

These structures provide information that can be useful during forensic examination.

## Key Takeaway

Understanding FAT and NTFS structures helps forensic examiners interpret file locations, metadata, and storage allocation when examining Windows storage devices.
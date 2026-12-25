# Data Extraction and Acquisition

## 1. Overview

Data extraction and acquisition involve obtaining digital information for forensic examination.

The objective is to acquire relevant data while preserving the integrity of the original evidence.

The lecture covers:
- Volatile data collection.
- Live response tools.
- Physical and logical acquisition.
- Disk-to-disk duplication.
- Disk-to-file imaging.
- Write-blocking.
- Verification testing and hashing.
- Network and mobile device acquisition.
- Social media data acquisition.

## 2. Volatile Data Collection

### 2.1 What Is Volatile Data?

Volatile data refers to information that may be lost when a system is powered off or its current state changes.

The lecture focuses on data held in system memory (RAM).

Examples of information that may be found include:
- Cached passwords in clear text or hash values.
- Decrypted file fragments.
- Pictures or images related to a case.
- Information identifying hacker backdoors.
- Passwords used to unlock password-protected malware.
- Memory-resident malware.

### 2.2 When Is Volatile Data Collection Needed?

Volatile data collection may be necessary when a computer is running applications or processes relevant to an investigation.

Investigators may not be able to shut down the system immediately, particularly when it is operating as a:
- Web server.
- Application server.
- Database server.
- Authentication server.

An improper shutdown may destroy important information or cause operational and financial consequences.

### 2.3 Physical and Logical Acquisition of Volatile Data

The lecture distinguishes between two approaches.

**Physical acquisition**

- Duplicating or capturing an image of running memory.
- Capturing the pagefile.

**Logical acquisition**

Collecting information about the current state and activity of the system, including:
- Running processes and their status.
- Network connection status.
- Files opened by individual processes.
- Remotely shared files that are open.

### 2.4 Live Response Tools

Live response tools may be used to collect information from a running system.

The lecture introduces the use of Live Response CDs and toolkits as part of volatile data collection.

## 3. Physical Acquisition of Computer Hard Disks

After shutting down the computer, investigators may remove the hard disk and use appropriate acquisition methods.

The lecture identifies several methods:

### 3.1 Disk-to-Disk Duplication

A disk-to-disk duplicator creates a copy of one storage device onto another storage device.

This is a hardware-based approach to duplication.

### 3.2 Disk-to-File Imaging

A disk-to-file imager creates an image file containing the acquired data from a storage device.

The image can subsequently be examined using forensic software.

### 3.3 Forensic Workstation

A forensic workstation may be used with a write-blocker and imaging software to acquire a forensic image.

### 3.4 Hardware and Software Write-Blockers

Write-blockers are used to prevent writes to the original evidence media during acquisition.

The lecture discusses:
- Hard disk duplicators with hardware write-blockers.
- Disk imagers with software write-blockers.

The purpose is to protect the original evidence from unintended modification during the acquisition process.

## 4. Verification Testing and Hashing

Acquisition should be followed by verification to establish whether the acquired data corresponds to the original evidence.

Hashing produces a value based on the contents of data.

Comparing hash values before and after acquisition can help verify that the acquired image has not changed relative to the source data.

The lecture introduces hashing as part of verification testing.

## 5. Additional Acquisition Methods

The lecture also introduces acquisition beyond conventional hard disks.

### 5.1 HPA and DCO

Host Protected Area (HPA) and Device Configuration Overlay (DCO) are topics covered in the context of hard disk acquisition.

They are relevant when considering whether all areas of a storage device have been accounted for during acquisition.

### 5.2 Network Acquisition of Disk Images

Network acquisition involves acquiring disk images through a network connection.

### 5.3 Network Data Acquisition

Network data acquisition involves collecting relevant data from network-based sources.

### 5.4 Mobile Device Data Acquisition

Mobile device acquisition concerns obtaining digital evidence from mobile devices.

### 5.5 Social Media Data Acquisition

Social media acquisition concerns obtaining relevant information from social media sources.

The acquisition approach depends on the source of evidence and the information required.

## 6. Key Takeaways

- Volatile data may disappear when a system is powered off.
- Investigators must consider whether live acquisition is necessary.
- Disk-to-disk duplication and disk-to-file imaging are different acquisition methods.
- Write-blockers help prevent unintended writes to original evidence.
- Hashing supports verification of acquired data.
- Acquisition methods vary depending on whether evidence comes from storage media, networks, mobile devices or social media.
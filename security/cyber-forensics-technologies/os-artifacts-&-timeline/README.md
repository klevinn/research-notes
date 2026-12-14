# 08 – Operating System Artifacts and Timeline Analysis

## Overview

This topic examines operating system artifacts that may provide information about user activity, system events, and the history of digital files.

The lecture sequence covers Windows, Linux, and macOS artifacts.

## Part A – Windows Artifacts

### 1. Windows Registry

The Windows Registry stores configuration information relating to the operating system, applications, users, and hardware.

Registry examination can help identify information about:
- User activity.
- System configuration.
- Application usage.
- Connected devices.
- Recent file activity.

### 2. Browser Forensics

Browser artifacts may provide information about a user's browsing activity.

The lecture focuses on Internet Explorer and Edge browser forensics.

Relevant information may include:
- Visited websites.
- Browsing history.
- Cached information.
- Other browser-related records.

### 3. Windows Event Logs

Windows Event Logs record system, security, and application events.

The lecture introduces event log analysis and the use of Splunk to examine relevant event information.

The practical material includes analysis of:
- Security events.
- Application events.
- System events.

## Part B – Linux and macOS Artifacts

### 4. Linux User and System Activities

The lecture introduces artifacts associated with user and system activity on Linux.

Examples include command history and other operating system records.

### 5. Browser Forensics – Firefox

Firefox stores browser-related information that can be examined during an investigation.

The lecture introduces the analysis of Firefox artifacts.

## Part C – Timeline Analysis

### 6. Computer Timestamps

File system timestamps provide information about when files were created, modified, and accessed.

The lecture introduces MAC times:

- **Modified:** When the file's content was modified.
- **Accessed:** When the file was accessed.
- **Changed:** When the file's metadata or file system status changed.

These timestamps can help reconstruct sequences of events.

## 7. Evidence Analysis and Reporting

Operating system artifacts and timestamps can be used together to develop an understanding of user and system activity.

Findings should be interpreted in context and documented as part of the forensic examination.

## Key Takeaway

Operating system artifacts provide evidence of system and user activity. Combining these artifacts with timestamp analysis can help establish an event timeline.
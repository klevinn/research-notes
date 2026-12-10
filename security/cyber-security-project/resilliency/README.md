# 04 – Resiliency and Incident Response

## Overview

This topic covers how organisations maintain the availability of their security solutions and respond to security incidents.

It introduces system resiliency, redundancy, load balancing, backup and restoration, and incident response processes.

## Part A – System Resiliency

### 1. Why Resiliency Is Important

Attackers may target the availability of security solutions, potentially leaving an organisation more vulnerable.

System resiliency is the ability of organisational, hardware, and software systems to mitigate the severity and likelihood of failures or losses.

The objective is to help an organisation recover promptly from disruptive events.

### 2. Redundancy

Redundancy involves duplicating critical components or functions to improve system reliability.

If one component fails, a redundant component can take over.

The lecture discusses disk redundancy through Redundant Array of Independent Disks (RAID).

### 3. Load Balancing

Load balancing distributes network traffic across multiple servers.

The lecture covers:
- **Server/service load balancing:** Distributing services across multiple servers, including active and standby arrangements.
- **Network device load balancing:** Deploying multiple network devices in parallel.

Load balancing can also help prevent network bottlenecks.

### 4. Backup and Restoration

Backup involves creating copies of production data on reliable media so that the data can be recovered when needed.

Restoration involves recovering production data when it has been lost or corrupted.

#### Types of Backup

- **Full backup:** Copies all selected data. It can be time-consuming and requires more storage for unchanged data.
- **Incremental backup:** Copies changes since the previous backup. It is efficient in storage and backup time, but restoration may require multiple backup sets.
- **Differential backup:** Copies changes since the last full backup. Restoration requires the last full backup and the latest differential backup.

#### Backup Media

- **Offline backup:** Uses external storage, such as an external hard disk. It is relatively inexpensive but requires manual connection.
- **Online backup:** Transfers backup data electronically to a remote location. Recovery depends partly on network bandwidth and may involve higher costs.

#### Backup Integrity

The lecture highlights several considerations:
- Verify backup data to identify errors.
- Restore backups to an alternate server to validate recoverability.
- Encrypt backups to reduce the risk of data exposure if backup media is lost or stolen.
- Protect encryption keys through appropriate key management.

## Part B – Incident Response

The lecture introduces the incident response process and its major stages:

1. **Incident Preparation**
2. **Incident Detection and Analysis**
3. **Containment, Eradication, and Recovery**
4. **Post-Incident Investigation**

It also introduces logging and event management systems as part of incident response.

## Related Project Work

The group project expects teams to consider resiliency and incident response when enhancing their security tools and integrating their solutions.
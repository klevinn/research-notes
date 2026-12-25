# 05 - Object Storage Service (OSS)

**Original material:** `05_81002_OSS.pdf`

## Overview

Object Storage Service (OSS) is a cloud storage service designed to store, process and access large amounts of data. The lecture covers its storage model, architecture, security features and common applications.

## Key Areas

### 1. OSS Concepts

The slides introduce the advantages of object storage, including scalability, simplicity, security and availability.

Core concepts include:

- **Buckets:** Containers in which objects are stored.
- **Objects:** The data stored in OSS.
- **Keys:** Identifiers used to locate objects within a bucket.
- **Regions:** Physical locations associated with OSS resources.

### 2. Storage Classes

The lecture compares different storage classes:

- Standard.
- Infrequent Access.
- Archive.

The slides discuss differences in availability, durability and storage characteristics.

### 3. Data Management

The deck introduces several data management features:

- Lifecycle management.
- Cross-region replication.
- Back-to-origin mirroring.
- Back-to-origin redirection.
- Access logging and real-time logging.

### 4. OSS Architecture

This section introduces the architecture behind OSS and its namespace structure.

It explains how bucket names and object keys are used to identify stored objects.

### 5. Security Features

The lecture discusses:

- Bucket and object access control lists (ACLs).
- Bucket policies.
- HTTPS for data in transit.
- Server-side encryption.
- Identity authentication.
- Resource Access Management (RAM).
- Security Token Service (STS).
- Time-limited access to objects.

### 6. Website Hosting and Monitoring

OSS can be used to host static websites.

The slides also introduce monitoring through CloudMonitor and the metrics available for tracking bucket activity.

### 7. Image Processing

The deck introduces image processing capabilities, including:

- Format conversion.
- Scaling and cropping.
- Rotation.
- Watermarking.
- Image effects.
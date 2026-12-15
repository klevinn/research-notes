# 04 – Server Load Balancer (SLB)

**Original material:** `04_81002_SLB.pdf`

## Overview

Server Load Balancer (SLB) distributes incoming traffic across multiple backend ECS instances. It helps improve application availability and supports traffic distribution across cloud resources.

## Key Areas

### 1. SLB Concepts

The lecture introduces load balancing and explains how incoming user requests can be distributed across multiple ECS instances.

It also discusses the use of regions when deploying SLB resources.

### 2. SLB Architecture

The slides introduce two types of load balancing:

- **Layer 4:** Supports TCP and UDP traffic.
- **Layer 7:** Supports HTTP and HTTPS traffic.

The lecture compares how these approaches handle client connections and application-level information.

### 3. SLB Components

The main components include:

- **SLB instances:** Receive and distribute incoming traffic.
- **Listeners:** Define the protocols and ports used to accept incoming connections.
- **Forwarding rules:** Determine how requests are distributed.
- **Backend servers:** ECS instances that process incoming requests.

### 4. Forwarding and Scheduling

The slides introduce different scheduling algorithms, including:

- Round robin.
- Weighted round robin.
- Other scheduling options presented in the lecture.

### 5. Health Checks

Health checks allow SLB to identify impaired or unavailable backend instances and shift traffic away from them.

The deck discusses health checks for different listener types.

### 6. High Availability and Disaster Tolerance

The lecture introduces:

- Multi-zone disaster tolerance.
- Cross-region disaster tolerance using DNS.
- Integration with Auto Scaling.
- Backend instance availability.

### 7. Security

The slides discuss SLB security features and its relationship with Alibaba Cloud Anti-DDoS protection.
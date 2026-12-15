# 03 – Virtual Private Cloud (VPC)

**Original material:** `03_81002_VPC.pdf`

## Overview

Virtual Private Cloud (VPC) provides a logically isolated network environment in Alibaba Cloud. It allows users to plan IP address ranges, create subnets and manage connectivity between cloud resources.

## Key Areas

### 1. VPC Concepts

The lecture introduces VPC as a private network environment in which users can control network addressing and configuration.

It also introduces the underlying network concepts used to provide isolated virtual networks.

### 2. Planning and Designing a VPC

This section covers:

- Selecting an IP address range using CIDR.
- Understanding private IP address ranges.
- Planning network subnets.
- VPC routers (VRouter).
- Virtual switches (VSwitch).

The slides explain how a VRouter connects subnets and how VSwitches provide subnet-level network segmentation.

### 3. Creating a VPC and VSwitch

The deck walks through creating a VPC and configuring VSwitches through the Alibaba Cloud console.

The example uses Singapore as the selected region.

### 4. Access Control

The lecture explains that VPC access control relies on the access control capabilities of individual cloud products.

It gives examples involving ECS security groups and other product-level controls.

### 5. VPC Connectivity

The slides introduce ways to connect a VPC to:

- The Internet.
- Other VPC networks.
- Local data centres.

Services mentioned include NAT Gateway, Elastic IP, Server Load Balancer, VPN Gateway and Cloud Enterprise Network (CEN).
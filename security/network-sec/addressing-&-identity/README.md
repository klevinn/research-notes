# 04 – Addressing and Identity Management

## Overview

This topic combines address security and identity management, covering how network devices obtain addressing information and how users are identified and authorised.

## Part A – Address Security

### 1. DHCP

Dynamic Host Configuration Protocol (DHCP) automatically provides network configuration information to client devices.

This can include:
- IP address.
- Subnet mask.
- Default gateway.
- DNS server information.

### 2. DHCP Snooping

DHCP snooping is a switch security feature that helps prevent unauthorised DHCP servers from providing configuration information to clients.

It distinguishes between:
- **Trusted interfaces:** Interfaces permitted to receive DHCP server messages.
- **Untrusted interfaces:** Interfaces where DHCP server messages are restricted.

This helps reduce the risk of rogue DHCP servers affecting network clients.

### 3. DHCP-Related Threats

A rogue DHCP server may provide incorrect network configuration information to clients.

DHCP starvation is another threat involving the exhaustion of available DHCP addresses.

## Part B – Identity Management

### 4. Identity Management

Identity management involves managing the identities and access rights of users and other entities within an organisation.

It includes:
- Identification.
- Identity proofing.
- Authentication.
- Authorization.
- Accounting.

### 5. Authentication and Authorization

Authentication verifies that a user is who they claim to be.

Authorization determines what an authenticated user is allowed to access or perform.

### 6. Identity Management Tools

The lecture introduces tools and technologies used to manage identities and access within an organisation.

## Key Takeaway

Address security protects how devices obtain network configuration, while identity management controls who can access network resources.
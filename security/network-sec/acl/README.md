# 06 – Access Control Lists

## Overview

Access Control Lists (ACLs) are used to control network traffic by permitting or denying packets based on specified conditions.

## 1. What Are ACLs?

An ACL is a sequential list of statements or filters applied to a router interface.

The router examines packets and determines whether to forward or drop them based on the configured rules.

Conditions may include:
- Source IP address.
- Destination IP address.
- Protocol.
- TCP or UDP port numbers.

## 2. How ACLs Work

ACL statements are evaluated in sequential order, from top to bottom.

When a packet matches a statement, the corresponding permit or deny action is applied.

If no statement matches, the packet is subject to an implicit deny at the end of the ACL.

## 3. ACL Application

ACLs are configured based on:
- Protocol.
- Interface.
- Direction of traffic.

An ACL can be applied inbound or outbound on an interface.

## 4. Types of ACLs

### Standard ACLs
Standard ACLs filter traffic primarily based on source IP addresses.

### Extended ACLs
Extended ACLs provide more granular filtering using conditions such as:
- Source IP address.
- Destination IP address.
- Protocol.
- TCP and UDP port numbers.

## 5. ACL Design Considerations

ACLs should be designed according to the organisation's security requirements.

Their placement, direction, order, and matching conditions affect which traffic is permitted or denied.

## Key Takeaway

ACLs provide a way to enforce network access policies by controlling which packets are permitted to pass through network interfaces.
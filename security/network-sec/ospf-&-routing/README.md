# 05 – OSPF and Routing Security

## Overview

This topic covers Open Shortest Path First (OSPF) routing and security mechanisms used to protect routing communication.

## 1. Introduction to OSPF

OSPF is an open-standard, classless link-state routing protocol.

It allows routers to exchange routing information and independently calculate the best paths to destinations.

OSPF is commonly used in enterprise networks because of its scalability and support for multi-vendor environments.

## 2. OSPF Packet Types

OSPF uses five packet types:

- **Hello:** Establishes and maintains neighbour relationships.
- **Database Description (DBD):** Provides a summary of the link-state database.
- **Link-State Request (LSR):** Requests additional link-state information.
- **Link-State Update (LSU):** Carries link-state information.
- **Link-State Acknowledgment (LSAck):** Acknowledges receipt of link-state updates.

## 3. Neighbour Establishment

OSPF routers use Hello packets to discover neighbours and establish adjacencies.

Neighbour relationships depend on matching parameters, including:
- Hello interval.
- Dead interval.
- Network type.

After adjacency is established, routers exchange database information and link-state updates.

## 4. OSPF Security

Routing protocols must be protected against unauthorised or misleading routing updates.

The lecture introduces OSPF authentication methods:
- Null authentication.
- Simple password authentication.
- MD5 authentication.

Authentication helps ensure that routing updates are accepted only from appropriately configured neighbouring routers.

## 5. OSPF Security Configuration

The lecture covers implementing OSPF authentication and securing routing communication between routers.

## Key Takeaway

OSPF enables dynamic routing, while authentication helps protect the integrity of routing information exchanged between routers.
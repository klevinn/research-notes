# 11 – Virtual Private Networks

## Overview

A Virtual Private Network (VPN) creates a private network connection through an existing public or shared network, commonly the internet.

VPNs provide secure communication between locations or remote users without requiring a dedicated private physical network.

## Part A – VPN Fundamentals

### 1. Conventional Private Networks

Traditional private networks can provide secure connectivity between organisational locations.

However, they may involve higher costs, less flexibility, and more complex network topologies.

### 2. Virtual Private Networks

VPNs provide an alternative by using tunnelling over public networks.

Common benefits include:
- Compatibility with different broadband technologies.
- Cost savings.
- Security.
- Scalability.

VPN services can provide:
- Authentication.
- Data integrity.
- Confidentiality.

### 3. VPN Classifications

VPNs can be classified according to their architecture.

- **Intranet VPN:** Connects locations belonging to the same organisation.
- **Extranet VPN:** Connects an organisation with external partners.
- **Remote VPN:** Connects remote users to an organisation's network.

VPNs can also be classified according to tunnelling methods and the OSI layers at which they operate.

## Part B – IPsec

### 4. IPsec

Internet Protocol Security (IPsec) is a collection of protocols used to secure IP communications.

It provides security services for network traffic, including authentication, integrity, and confidentiality.

### 5. Internet Key Exchange (IKE)

IKE helps IPsec peers securely exchange cryptographic keys and negotiate security parameters.

The lecture describes two phases:

**Phase 1**
- Authenticates the IPsec peers.
- Negotiates an IKE Security Association.
- Establishes a protected channel for negotiating further parameters.

**Phase 2**
- Negotiates IPsec Security Association parameters.
- Establishes the IPsec SAs used to protect data traffic.
- Can periodically renegotiate the SAs.

### 6. Security Associations (SAs)

A Security Association describes the security parameters used by communicating peers to protect traffic.

The lecture identifies three parameters used to identify an SA:
- Security Parameter Index (SPI).
- IP destination address.
- Security protocol identifier.

### 7. IPsec Modes

The course covers IPsec transport mode and tunnel mode.

These modes differ in how IP packets are protected and encapsulated.

## Key Takeaway

VPNs provide secure connectivity across shared networks. IPsec protects IP traffic through negotiated security associations and cryptographic mechanisms.
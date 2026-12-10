# 07 – Network Address Translation

## Overview

Network Address Translation (NAT) allows private IPv4 addresses to be translated into public addresses so that internal devices can communicate with external networks.

## 1. Why NAT Is Used

Private IPv4 addresses, as defined in RFC 1918, are used within internal networks and are not directly routable over the public internet.

NAT allows organisations to use private addresses internally while translating them when communicating with external networks.

One of its primary purposes is conserving public IPv4 addresses.

## 2. How NAT Works

A NAT-enabled router typically operates at the boundary of a network.

When an internal device communicates with an external destination:
1. The packet reaches the NAT router.
2. The router checks whether the source address requires translation.
3. The router creates or references a NAT mapping.
4. The packet is forwarded using the translated address.
5. Return traffic is translated back using the NAT table.

## 3. NAT Terminology

The lecture introduces NAT terminology used to describe addresses before and after translation, including:
- Inside local address.
- Inside global address.
- Outside local address.
- Outside global address.

## 4. NAT Types

The lecture covers static NAT and dynamic NAT.

- **Static NAT:** Establishes a fixed mapping between an internal address and an external address.
- **Dynamic NAT:** Uses a pool of public addresses to translate internal addresses when required.

## Key Takeaway

NAT allows private networks to communicate with external networks by translating IP addresses. It is primarily an addressing mechanism and should not be treated as a replacement for a firewall or access control policy.
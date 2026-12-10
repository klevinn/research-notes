# 03 – Protocol and Layer 2 Security

## Overview

This topic examines network attacks targeting Layer 2 infrastructure and methods of protecting switches and network devices.

## 1. Layer 2 Security

Switches use MAC address tables to associate MAC addresses with their corresponding interfaces.

This allows Ethernet frames to be forwarded to the appropriate destination.

Weaknesses in Layer 2 behaviour can be exploited to disrupt network communication or expose traffic.

## 2. MAC Address Table Overflow

A MAC address table overflow attack involves flooding a switch with frames containing many different source MAC addresses.

This can cause the switch's MAC address table to become full.

When the switch cannot find a destination MAC address in its table, it may flood the frame to multiple ports within the relevant VLAN.

This can increase the risk of traffic exposure.

## 3. MAC Spoofing

MAC spoofing involves changing or impersonating a device's MAC address.

It can be used to bypass certain network controls or impersonate another device.

## 4. Switch Port Security

Port security helps restrict which MAC addresses are permitted to use a switch interface.

It can be configured to:
- Limit the number of MAC addresses learned on an interface.
- Define permitted MAC addresses.
- Specify the action taken when a violation occurs.

The lecture discusses different port security violation behaviours and their implications.

## Key Takeaway

Layer 2 security is important because switches form a fundamental part of the network infrastructure. Port security helps reduce the risk of unauthorised devices connecting to the network.
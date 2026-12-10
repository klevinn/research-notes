# 09 – Intrusion Detection and Prevention

## Overview

Intrusion Detection Systems (IDS) and Intrusion Prevention Systems (IPS) monitor network activity to identify and respond to suspicious or malicious traffic.

## 1. Intrusion Detection System (IDS)

An IDS monitors network traffic and generates alerts when suspicious activity is detected.

It is generally considered a passive security mechanism because it analyses copies of network traffic rather than sitting directly in the forwarding path.

An IDS can detect activity associated with:
- Reconnaissance attacks.
- Access attacks.
- Denial-of-Service attacks.

It generates alerts but does not directly block the traffic.

## 2. Intrusion Prevention System (IPS)

An IPS builds on IDS detection capabilities and can take action to address detected threats.

It operates inline, meaning network traffic passes through the IPS for inspection.

This allows it to block malicious traffic before it reaches its intended destination.

## 3. IDS vs IPS

| Feature | IDS | IPS |
|---|---|---|
| Operation | Passive monitoring | Inline monitoring |
| Traffic handling | Analyses copies of traffic | Inspects traffic in the forwarding path |
| Response | Generates alerts | Can take preventive action |
| Traffic blocking | Does not directly block traffic | Can block detected threats |

## 4. IPS Signatures

Signatures are sets of rules used to identify known malicious activity.

They can identify patterns associated with:
- Worms and viruses.
- Protocol anomalies.
- Denial-of-Service activity.
- Other suspicious traffic.

The lecture introduces signature attributes, types, triggers, and actions.

## 5. IPS Implementation

The course includes configuring Cisco IOS IPS and integrating logging to monitor detected events.

## Key Takeaway

IDS provides visibility through detection and alerting, while IPS adds the ability to actively prevent detected threats.
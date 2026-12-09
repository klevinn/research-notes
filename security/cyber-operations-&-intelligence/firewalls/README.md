# Firewalls

## 1. Overview

A firewall is a system or group of systems used to control access between networks with different levels of trust.

A common example is controlling traffic between an organisation's internal private network and the public Internet.

Firewalls enforce network security policies by allowing or blocking traffic according to defined rules.

## 2. Role of Firewalls in Perimeter Security

A firewall acts as a control point between networks.

### 2.1 What a Firewall Can Do

The lecture identifies several functions:

- Intercept and control traffic between networks.
- Enforce network security policies.
- Log inter-network activity.
- Limit an organisation's exposure to external networks.

### 2.2 What a Firewall Cannot Do

A traditional firewall has limitations.

It may not be able to:
- Identify the intent of every packet.
- Prevent insider attacks.
- Protect connections that do not pass through it.
- Reliably detect previously unknown attacks, particularly certain forms of malware.

A firewall should therefore be part of a broader security architecture rather than the only security control.

## 3. Types and Architectures of Firewalls

The lecture introduces different firewall architectures.

### 3.1 Packet-Filtering Firewall

Packet filtering makes decisions based on packet header information.

It is generally stateless, meaning it does not maintain information about the state of network connections.

### 3.2 Stateful Packet Filtering

Stateful packet filtering maintains information about established connections.

It can:
- Track connection states.
- Check whether packets belong to valid sessions.
- Maintain connection information.
- Examine certain protocol behaviours.
- Reject packets that do not correspond to valid connections.

The lecture also notes that stateful filtering alone may not prevent malware or unwanted software communicating through connections established from inside a network.

### 3.3 Other Firewall Architectures

The lecture introduces additional firewall architectures and their roles within network security.

These include approaches that inspect traffic at different layers and provide different levels of application awareness.

## 4. Next-Generation Firewalls (NGFW)

Next-Generation Firewalls extend traditional firewall capabilities with additional security features.

The lecture introduces NGFW as a way to provide more advanced inspection and security controls than conventional packet filtering.

Its discussion covers:
- Application awareness.
- Deeper traffic inspection.
- Intrusion prevention capabilities.
- Integration of multiple security functions.
- Security policies that consider more than basic network addresses and ports.

## 5. Firewall Rules and Configuration

Firewall rules define how traffic should be handled.

Rules may consider information such as:
- Source address.
- Destination address.
- Protocol.
- Port.
- Direction of traffic.
- Action to take.

The lecture's practical exercises introduce Access Control Lists (ACLs) and the relationship between network design and firewall rule behaviour.

### 5.1 Rule Design

Rules should reflect the intended security policy.

A rule that is too broad may allow unnecessary traffic, while an overly restrictive rule may prevent legitimate communication.

### 5.2 Network Segmentation Considerations

The ACL practical demonstrates a limitation involving servers placed within the same subnet.

The exercise discusses why a firewall rule may not provide the intended separation in that arrangement and introduces host-based firewalls as an alternative control.

This illustrates why firewall policy must be considered alongside network architecture.

## 6. Intelligence from Firewall Logs and Rules

Firewall logs provide information about network activity and policy decisions.

They can help security teams:
- Identify unusual connections.
- Investigate blocked or permitted traffic.
- Understand communication patterns.
- Support incident investigation.
- Review whether firewall rules are behaving as intended.

Log information becomes more useful when correlated with other security data.

## 7. Key Takeaways

- Firewalls control traffic between networks with different trust levels.
- Packet-filtering and stateful firewalls operate differently.
- Firewalls have limitations and cannot prevent every type of attack.
- NGFWs provide additional inspection and security capabilities.
- Firewall rules should reflect the organisation's network security policy.
- Network architecture affects how firewall rules behave.
- Firewall logs provide useful information for security monitoring and investigation.
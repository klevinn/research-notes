# Information Gathering

## 1. Overview

Information gathering, also known as reconnaissance, involves uncovering and collecting information about a target.

The purpose is to understand the target's organisation, systems, network infrastructure and potential entry points.

Information gathered during this phase helps guide later stages of a security assessment.

## 2. Types of Information Gathering

The lectures distinguish between passive and active information gathering.

### 2.1 Passive Information Gathering

Passive information gathering collects information from publicly accessible sources without directly interacting with the target's systems in an intrusive manner.

Examples of information that may be collected include:
- Organisation and employee information.
- Physical locations.
- Business relationships.
- Network and domain information.
- Publicly exposed technical information.

The lecture introduces several passive reconnaissance techniques.

**Footprinting**

Footprinting involves identifying and collecting information about a target organisation, its network and systems.

It can help identify:
- Target systems and applications.
- Network infrastructure.
- Physical locations.
- Potential entry points.

**Whois**

Whois databases provide information about domain registration.

Information may include:
- Technical contacts.
- Administrative contacts.
- Billing contacts.
- Domain name servers.
- Registration information.

**Search engines and public websites**

Public websites and search engines may reveal information about an organisation, its employees, business relationships and technical infrastructure.

**DNS information**

Public DNS information can provide details about domain names and associated network infrastructure.

### 2.2 Active Information Gathering

Active information gathering uses more direct interaction with the target.

The lecture describes methods such as:
- Direct system interaction.
- On-site visits.
- Interviews and questionnaires.
- Social engineering.

Active reconnaissance is more intrusive and may be detected by the target.

## 3. Social Engineering and Low-Technology Reconnaissance

The lecture includes social engineering as part of information gathering.

It also discusses low-technology reconnaissance, including:
- Social engineering.
- Physical break-ins.
- Dumpster diving.

These examples demonstrate that information gathering is not limited to technical tools. Human behaviour and physical security can also expose information about an organisation.

## 4. Enumeration

Enumeration is the process of gathering and compiling relevant information from target systems through specific services.

It is an active information gathering technique.

The lecture discusses several types of enumeration, including DNS enumeration and service-related information gathering.

### 4.1 DNS Enumeration

DNS enumeration involves locating DNS servers associated with a target organisation and retrieving relevant DNS records.

Potential information includes:
- IP addresses.
- Hostnames.
- Domain information.
- Mail servers.
- Name servers.

The lecture introduces several DNS enumeration concepts.

**DNS Forward Lookup**

Forward lookup resolves a domain name or hostname to an IP address.

**DNS Forward Lookup Brute Force**

This refers to testing possible hostnames to identify valid names that resolve through DNS.

**DNS Reverse Lookup**

Reverse lookup uses an IP address to identify an associated hostname, commonly through PTR records.

**DNS Reverse Lookup Brute Force**

This involves examining possible IP addresses and associated reverse DNS information.

**DNS Zone Transfer**

A DNS zone transfer is a mechanism used to replicate DNS zone information between DNS servers.

If improperly configured, it may reveal more DNS information than intended.

## 5. Reconnaissance Tools

The lectures introduce tools and resources used during information gathering.

Examples include:
- Whois.
- Search engines.
- Domain lookup services.
- NSlookup.
- Sam Spade.
- DNS-related utilities.

The practical materials also introduce information gathering and enumeration exercises.

## 6. Why Information Gathering Matters

Information gathering helps build an understanding of the target before further assessment takes place.

The quality of information collected can influence:
- Which systems require further assessment.
- Which services need to be reviewed.
- Which potential weaknesses should be investigated.
- Which assessment techniques are appropriate.

However, information gathered during reconnaissance should be treated as leads rather than automatically assumed to be accurate or current.

## 7. Key Takeaways

- Reconnaissance is the process of collecting information about a target.
- Passive information gathering relies on publicly available information.
- Active information gathering involves direct interaction.
- Social engineering and physical reconnaissance are also information gathering techniques.
- Enumeration collects more specific information from target services.
- DNS records can reveal information about domains, hosts and network infrastructure.
- Reconnaissance provides context for subsequent vulnerability identification.
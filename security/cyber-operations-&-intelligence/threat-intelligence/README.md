# Cyber Threat Intelligence

## 1. Overview

Cyber Threat Intelligence (CTI) is evidence-based information about existing or emerging threats that helps organisations make informed security decisions.

The lecture describes CTI as contextual intelligence that may include:
- Threat motivations and intent.
- Targets.
- Attribution.
- Methods and tactics.
- Indicators.
- Implications.
- Actionable advice.

The objective is to understand threats and their potential impact so that organisations can make better decisions.

## 2. Capability and Resources

A credible cyber intelligence programme requires an understanding of the organisation and its intelligence requirements.

The lecture introduces three important areas.

### 2.1 Organisational Threat Profile

An organisational threat profile is a periodically updated baseline of the threats, vulnerabilities and risks facing an organisation.

It should account for:
- Environmental factors.
- Business requirements.
- Operational information.
- Threats and vulnerabilities.
- Organisational risks.

Understanding the threat profile helps focus security operations and intelligence capabilities.

### 2.2 Stakeholder Analysis

Stakeholder analysis identifies how CTI products and services will be consumed.

The objective is to ensure that intelligence is relevant and actionable for the people using it.

The process should be reviewed regularly and include feedback to ensure that stakeholder needs are addressed.

### 2.3 Intelligence Requirements

Intelligence requirements should be connected to specific business or operational needs.

They should clearly identify the threat, impact or issue that the intelligence programme is intended to address.

## 3. Threat Intelligence Use Cases

The lecture identifies several use cases:

- Phishing detection.
- Vulnerability prioritisation.
- Social media monitoring.
- Surface, Deep and Dark Web monitoring.
- Brand monitoring.
- Threat indicator investigations and response.
- Fraud detection.
- Threat intelligence sharing.
- Threat actor tracking.
- Rogue or fake mobile application detection.

These use cases demonstrate how CTI can support different security and business functions.

## 4. Indicators of Compromise (IOCs)

An Indicator of Compromise is an artefact observed on a network or operating system that, with high confidence, indicates a computer intrusion.

IOCs help identify potentially malicious activity.

### 4.1 Typical IOCs

**Virus signatures**

A virus signature is a sequence of bytes associated with known malware.

Signature-based detection can become less effective when malware modifies its code or uses encryption.

**Hashes of malware files**

Hashing produces a value that can be used to identify a file.

The lecture discusses MD5 and SHA-1 as examples of hash functions used in malware analysis.

**Malicious URLs and domains**

URLs or domain names associated with botnet command-and-control servers, malware hosting or exploit delivery may serve as indicators.

### 4.2 Other IOCs

The lecture identifies several other indicators:

- Unusual outbound network traffic.
- Anomalies in privileged user account activity.
- Geographical irregularities.
- Login red flags.
- Unusual database read volume.
- Unexpected HTML response sizes.
- Large numbers of requests for the same file.
- Mismatched port-application traffic.
- Suspicious registry or system file changes.
- DNS request anomalies.
- Web traffic with non-human behaviour.

### 4.3 Uses of IOCs

IOCs may be identified during incident response and computer forensics.

Once identified, they can support early detection of future attacks through security technologies such as IDS and antivirus software.

## 5. Commercial Cyber Intelligence Sources

Commercial sources provide products and services containing information about attackers, including:
- Identities.
- Motivations.
- Methods of operation.
- Tactics, techniques and procedures (TTPs).

The lecture distinguishes between technical and human sources.

**Technical sources**
- Network traffic.
- Log information.
- Malware archives.

**Human sources**
- Hacker and fraud groups.
- Law enforcement.
- Industry groups.

Commercial intelligence can help answer questions such as:
- Is a connection to a particular IP address suspicious?
- Who owns an IP address or domain?
- What threats have been associated with a website?
- Which organisations are being targeted?
- Who are the organisation's likely adversaries?

## 6. Open-Source Cyber Intelligence

Open-source intelligence involves collecting information from publicly accessible sources.

The lecture introduces several sources.

### 6.1 Dark Web

The Dark Web consists of content hosted on overlay networks that use the public Internet but require specific software, configurations or authorisation to access.

The lecture notes that communications may be highly encrypted and that these networks may be used for illegal activities.

### 6.2 Deep Web

The Deep Web refers to information that is not publicly indexed or readily accessible through ordinary search engines.

The lecture distinguishes it from the Dark Web and discusses the role of restricted or protected information.

### 6.3 Social Networking Sites

Social networking platforms may provide information about individuals, organisations and their relationships.

Examples in the lecture include Facebook, Instagram, Twitter, LinkedIn and YouTube.

### 6.4 Search Engines and Maps

Search engines can retrieve publicly accessible information, including webpages, images, videos, maps and other files.

Examples include Google, Yahoo, Bing and Baidu.

### 6.5 Mailing Lists

Mailing lists and discussion forums can provide information shared among communities and industry groups.

## 7. Intelligence Feeds

An intelligence feed is a continuously updated stream of indicators provided by a third party.

The objective is to use information gathered from other organisations and sources to improve threat awareness and response.

Characteristics include:
- Free and paid options.
- Focus on particular areas of interest.
- Frequently updated information.
- Potential integration with SIEM platforms.

### 7.1 Advantages

- Combines intelligence into a single source.
- Provides information that can be easier to consume.
- Supports security operations.

### 7.2 Challenges

- May lack context.
- Can consume significant analyst time.
- Requires an appropriate platform to use efficiently.

## 8. Common Vulnerabilities and Exposures (CVE)

CVE provides common identifiers and descriptions for publicly known information security vulnerabilities.

The lecture describes CVE as a dictionary rather than a database.

It helps different security products and databases use consistent identifiers when referring to vulnerabilities.

The lecture outlines the following process:
1. A potential security vulnerability is discovered.
2. A CVE Numbering Authority (CNA) issues a CVE identifier.
3. The CVE is published in the CVE List with a description and relevant references.

## 9. Common Weakness Enumeration (CWE)

CWE is a community project that provides a catalogue of software weaknesses.

Its purpose is to improve the understanding, identification, mitigation and prevention of software weaknesses.

The lecture describes CWE as:
- A common language for software weaknesses.
- A reference for evaluating software security tools.
- A baseline for weakness identification and mitigation.

## 10. Industry Collaboration and Sharing

Organisations increasingly share threat and incident information to support collective defence.

The lecture introduces Information Sharing and Analysis Centers (ISACs).

ISACs provide industry-specific information-sharing forums. The lecture describes them as having membership criteria and controlled sharing arrangements.

The lecture also introduces standardised sharing models, formats and content as part of industry collaboration.

## 11. Key Takeaways

- CTI provides contextual and actionable information about threats.
- Intelligence requirements should align with organisational needs.
- IOCs help identify potentially malicious activity.
- Commercial and open sources provide different types of intelligence.
- Intelligence feeds help organisations consume continuously updated threat information.
- CVE provides common identifiers for known vulnerabilities.
- CWE provides a common reference for software weaknesses.
- Industry collaboration supports collective cyber defence.
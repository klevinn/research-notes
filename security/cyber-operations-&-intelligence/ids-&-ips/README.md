# Intrusion Detection and Prevention Systems (IDS/IPS)

## 1. Overview

Intrusion Detection Systems (IDS) and Intrusion Prevention Systems (IPS) monitor network or system activity to identify malicious or unwanted behaviour.

They support security operations by detecting potential breaches and, in the case of IPS, taking preventive action.

The lecture covers:
- IDS and IPS roles.
- Types of security breaches.
- IDS/IPS rules and configuration.
- Preventive actions.
- Intelligence from logs.

## 2. Intrusion Detection Systems (IDS)

An IDS is a device or software application that detects and reports potential computer or network breaches.

It provides information that administrators can use to analyse activity during and after an incident.

### 2.1 Types of Breaches

The lecture identifies several types of activity an IDS may detect.

**Security policy violations**

Systems or users running applications that violate organisational policies.

**Infections**

Malware such as viruses or Trojans that may take partial or full control of internal systems.

**Information leakage**

Activity involving spyware, keyloggers or accidental disclosure of information by legitimate users.

**Configuration errors**

Incorrect security settings, network misconfigurations or firewall rules that do not match the intended policy.

**Unauthorised clients and servers**

Unauthorised network services or applications that may introduce security risks.

## 3. Intrusion Prevention Systems (IPS)

An IPS monitors network or system activity for malicious or unwanted behaviour and can react in real time.

Unlike a traditional IDS, an IPS can take action to prevent detected threats from succeeding.

The lecture describes IPS as a proactive mechanism that can detect and prevent attacks.

### 3.1 Preventive Actions

The lecture introduces several preventive actions:

- Dropping malicious packets.
- Blocking traffic from known malicious sources.
- Using signature-based detection.
- Applying statistical anomaly detection.

An IPS may also be integrated with other security technologies.

## 4. IDS vs IPS

| Feature | IDS | IPS |
|---|---|---|
| Primary function | Detects suspicious activity | Detects and prevents suspicious activity |
| Typical behaviour | Monitors and alerts | Monitors and takes preventive action |
| Traffic handling | May analyse copies of traffic | Can be placed inline to influence traffic |
| Main purpose | Visibility and investigation | Detection and prevention |

An IDS is generally focused on identifying suspicious behaviour, while an IPS adds the ability to block or otherwise prevent activity.

## 5. IDS/IPS Detection Approaches

The lecture introduces signature-based and anomaly-based detection concepts.

### 5.1 Signature-Based Detection

Signature-based detection identifies activity that matches known patterns or indicators.

It can be effective against known threats but may not identify previously unseen activity.

### 5.2 Statistical Anomaly Detection

Anomaly detection compares observed activity against an established baseline.

When activity falls outside expected parameters, the system may identify it as suspicious.

The accuracy of anomaly detection depends on the quality of the baseline and the characteristics of the environment.

## 6. IDS/IPS Rules and Configuration

Rules determine what activity should be identified or acted upon.

The lecture and practical materials introduce Snort as an example of an open-source IDS/IPS technology.

The Snort workshops cover:
- Interface configuration.
- Monitoring status.
- Blocking status.
- Detection engine features.
- Snort rules and signatures.

The practical distinction between monitoring and blocking is important: an interface may monitor traffic even when its blocking functionality is not enabled.

## 7. Intelligence from Logs

IDS/IPS logs provide information about detected activity.

They can help analysts:
- Identify potential attacks.
- Understand suspicious traffic.
- Review rule matches.
- Investigate incidents.
- Improve detection rules.

The information should be interpreted in context because an alert does not automatically prove that a successful compromise occurred.

## 8. Key Takeaways

- IDS detects and reports suspicious activity.
- IPS can take action to prevent detected threats.
- Security breaches may involve policy violations, infections, information leakage and configuration errors.
- Signature-based detection identifies known patterns.
- Anomaly detection identifies deviations from expected behaviour.
- Rules and configuration determine how IDS/IPS technologies respond.
- Logs provide information that supports incident investigation.
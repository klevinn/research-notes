# Maintaining Access and Covering Tracks

## 1. Overview

After gaining access to a system, an attacker may attempt to retain access and avoid detection.

The lectures introduce two related stages:

- Maintaining Access.
- Covering Tracks.

Understanding these concepts helps security professionals recognise signs of compromise and improve monitoring and detection.

## 2. Maintaining Access

Maintaining access concerns techniques and malware concepts associated with retaining access to a compromised system.

The lecture covers:
- Trojans.
- Backdoors.
- Viruses and worms.
- Rootkits.
- Covert channels.

## 3. Trojans

A Trojan is malware disguised as a benign program.

It may appear to perform a desirable function while carrying out malicious activities in the background.

The lecture highlights that Trojans are not self-replicating in the same way as viruses and worms.

Potential consequences include:
- Unauthorised remote access.
- Unauthorised use of system resources.
- Access to information.
- Use of the compromised system as part of a botnet.

The lecture also discusses how Trojans may be distributed, including through software downloads and websites containing executable content.

## 4. Backdoors

A backdoor is a mechanism that allows access to a system outside its normal authentication or access procedures.

The lecture explains that a backdoor may be embedded within a Trojan or installed separately.

From a defensive perspective, unexpected access mechanisms and unexplained remote access activity may indicate compromise.

## 5. Viruses and Worms

Viruses and worms are forms of malicious software.

### 5.1 Viruses

A virus infects another executable or file and uses it as a carrier to spread.

The lecture discusses possible infection targets, including:
- System sectors.
- Files.
- Macros.
- Companion files.

### 5.2 Worms

Worms are malware that can replicate and spread without relying on the same host-file infection mechanism associated with viruses.

The distinction is important when understanding how different types of malware spread.

## 6. Rootkits

A rootkit is a collection of tools or programs designed to conceal an intrusion.

The lecture describes how rootkits may hide:
- Files.
- Processes.
- Network connections.
- Memory contents.

It introduces different levels at which rootkits may operate, including:
- Hardware or firmware level.
- Hypervisor level.
- Kernel level.
- Library level.

Rootkits are particularly relevant to defensive investigations because they may interfere with the normal visibility of system activity.

## 7. Covert Channels

The lecture introduces covert channels in the context of maintaining access.

A covert channel is a method of communicating information through a channel that is not intended for that purpose or is not easily recognised as a normal communication path.

The defensive concern is that unusual communication patterns may be used to conceal activity.

## 8. Covering Tracks

Covering tracks refers to attempts to conceal evidence of activity on a compromised system.

The lecture notes that this is generally not a step performed in professional penetration testing engagements. Understanding the concept helps testers identify defensive obstacles and evaluate the security posture of a target.

The lecture discusses two main areas:
- Manipulating log data.
- Hiding files.

## 9. Log Files and Detection

System administrators use log files to monitor activity and investigate potential malicious behaviour.

The lecture distinguishes between:
- System-generated logs.
- Application-generated logs.

Logs are important because they provide records of system and application activity.

The lecture discusses how attackers may attempt to interfere with these records to make investigation more difficult.

### Defensive Implications

Organisations should consider:
- Centralised log collection.
- Protection against unauthorised log modification.
- Monitoring for missing or unusual log entries.
- Retention of logs for investigation.
- Correlation of events from multiple sources.

These controls help reduce the risk of relying on a single potentially compromised system for evidence.

## 10. Hiding Files

The lecture discusses methods of concealing files in Windows and Unix environments.

It introduces Windows concepts such as:
- File attributes.
- NTFS Alternate Data Streams (ADS).

It also discusses hidden files and directories in Unix environments.

From a defensive perspective, these concepts demonstrate why relying only on ordinary directory listings may not provide a complete picture of a system's contents.

## 11. Key Takeaways

- Trojans disguise malicious functionality as legitimate software.
- Backdoors provide access outside normal access mechanisms.
- Viruses and worms differ in how they spread.
- Rootkits attempt to conceal system activity.
- Covert channels may hide communication.
- Covering tracks involves attempts to conceal activity and evidence.
- Logs are important sources of information for monitoring and investigations.
- File visibility and normal directory listings may not reveal all stored information.
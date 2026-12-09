# Endpoints, Servers and Sandboxes

## 1. Overview

Endpoints and servers are important sources of information within an organisation's network.

Monitoring these systems helps security teams identify suspicious activity, investigate incidents and detect malware.

The lecture covers:
- Endpoint definitions and uses.
- Servers.
- Operating system and server logs.
- Sandbox solutions.
- Advanced sandboxes.

## 2. Endpoints

An endpoint is a remote computing device that communicates with a network to which it is connected.

Examples include:
- Desktop computers.
- Laptops.
- Smartphones.
- Tablets.
- Servers.
- Internet of Things (IoT) devices.

### 2.1 Uses and Security Risks

Endpoints provide access to organisational assets and information.

The lecture highlights that compromised endpoints may be used to:
- Access valuable organisational information.
- Exfiltrate or hold data hostage.
- Disrupt operations.
- Participate in botnets and distributed denial-of-service attacks.

Endpoints therefore require appropriate security monitoring and protection.

## 3. Endpoint Detection Platforms

Endpoint detection platforms help organisations monitor endpoint activity and identify potential threats.

They provide visibility into activity occurring on individual devices and can support investigation and response.

The lecture introduces endpoint detection platforms as an important part of a broader CSOC architecture.

## 4. Servers

A server is a computer designed to process requests and deliver data to other computers over a local network or the Internet.

The lecture introduces several types.

| Server type | Purpose |
|---|---|
| Web Server | Hosts webpages and web applications |
| Email Server | Facilitates the sending and receiving of messages |
| FTP Server | Supports file transfers using File Transfer Protocol |
| Identity Server | Supports authentication and security roles for authorised users |

Examples mentioned in the lecture include Apache Tomcat, Microsoft IIS, SMTP services, FileZilla and Microsoft Active Directory.

## 5. Operating System Logs

Operating system logs record events occurring within a system.

These logs can provide useful information during security monitoring and incident investigation.

### 5.1 Windows Logs

The lecture introduces Windows Event Viewer.

It provides records of application and system messages, including:
- Errors.
- Information messages.
- Warnings.

Events are organised into categories.

For example:
- Application logs contain application-related events.
- System logs contain Windows system events.

### 5.2 Server Logs

Server logs provide information about activity involving server applications and services.

They can help administrators investigate system behaviour, user activity and potential security incidents.

The practical and tutorial materials also introduce the analysis of server and database logs.

## 6. Sandboxes

A sandbox is an isolated environment used to execute or examine potentially malicious files and content.

The lecture presents sandboxing as an additional security layer.

### 6.1 Typical Sandbox Application

The lecture describes a malicious email scenario:

1. An attacker sends an email containing a file or link.
2. The email passes through existing email security controls.
3. A user interacts with the content.
4. Malicious code may execute.
5. A sandbox can provide an isolated environment in which the behaviour of the content can be examined.

The purpose is to expose suspicious behaviour without allowing it to affect the target environment directly.

### 6.2 Advanced Sandboxes

The lecture also introduces advanced sandbox solutions.

These provide additional analysis capabilities for identifying suspicious files and behaviour.

The lecture discusses the limitations of conventional sandbox environments, including malware that attempts to evade sandbox-based analysis.

## 7. Key Takeaways

- Endpoints include computers, mobile devices, servers and IoT devices.
- Compromised endpoints may be used to access or disrupt organisational resources.
- Servers provide services and information to other systems.
- Operating system and server logs provide useful evidence for investigations.
- Sandboxes provide isolated environments for examining suspicious content.
- Advanced sandbox solutions aim to improve malware analysis capabilities.
- Endpoint monitoring and sandboxing complement other CSOC technologies.
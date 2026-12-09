# CSOC Design and Operations

## 1. Overview

A Cyber Security Operations Centre requires an appropriate design and operating structure to monitor, analyse and respond to security incidents.

The lecture covers:
- CSOC design.
- CSOC operations.
- Incident management.
- Escalation and reporting.
- CSOC operating models.
- Human elements of CSOC.

## 2. CSOC Design

Each CSOC has its own design and implementation.

The lecture notes that there is no single universally accepted framework for every organisation.

Processes are tailored according to:
- Available funding.
- Staffing.
- Organisational requirements.
- Expertise and competencies.
- Operational needs.

A CSOC should therefore be designed around the organisation it serves.

## 3. CSOC Operations

The lecture identifies several operational activities.

### 3.1 Real-Time Monitoring and Intelligence

The CSOC collects and analyses security data.

This includes triage, which involves:
- Sorting information.
- Categorising events.
- Prioritising alerts.

The objective is to identify which events require further investigation or response.

### 3.2 Case Response and Escalation

When an event requires further attention, it is managed through an incident response process.

Cases may be escalated to personnel with the appropriate expertise and responsibilities.

### 3.3 Incident Analysis

Incident analysis involves examining the available information to understand what occurred.

This may involve reviewing logs, security alerts and other evidence.

### 3.4 Reporting

The CSOC communicates relevant findings and incident information to appropriate stakeholders.

Reporting supports organisational awareness, decision-making and follow-up actions.

## 4. Incident Management

The lecture defines an incident as a violation or imminent threat of violation of:
- Computer security policies.
- Acceptable use policies.
- Standard security practices.

Examples include:
- Denial-of-service attacks.
- Malicious code.
- Malware infections.

## 5. Incident Response Metrics

The lecture highlights time-based measurements as important indicators of incident response performance.

These include:

| Metric | Description |
|---|---|
| Time to Detection | Time taken to identify an incident |
| Time to Containment | Time taken to contain the incident after detection |
| Time to Eradication | Time taken to remove the threat after detection |

The lecture also emphasises the importance of tracking all opened incident tickets.

These metrics help organisations evaluate the efficiency of their incident response processes.

## 6. SOC Orchestration and Escalation

A well-functioning CSOC coordinates different security functions to enable faster responses and better collaboration.

The lecture introduces a three-tier incident handling model.

### 6.1 Tier 1 – Monitoring and Triage

Tier 1 responsibilities include:
- Real-time alert triage.
- Initial investigation.
- Answering user calls.
- Escalating alerts when they reach the appropriate threshold.

### 6.2 Tier 2 – Containment and Remediation

Tier 2 handles incidents requiring further investigation and response.

Its responsibilities include:
- Containment.
- Remediation.
- Further analysis of escalated incidents.

### 6.3 Tier 3 – Forensics and Investigation

Tier 3 performs in-depth analysis to determine what actually happened.

The lecture highlights:
- Digital forensic investigation.
- Detailed incident analysis.
- Understanding attack behaviour.
- Developing signatures for IDS/IPS when appropriate.

Human analysis remains important, especially for major incidents and sophisticated threats.

## 7. Reporting and Stakeholder Interaction

A CSOC does not operate independently.

The lecture identifies several groups with which it interacts.

### 7.1 Incident Responders

Incident responders address security incidents and threats within an organisation.

The lecture also refers to roles such as CSIRT engineers and intrusion analysts.

### 7.2 Network Operations Centre (NOC)

The NOC is responsible for supervising, monitoring and maintaining telecommunications networks.

Coordination between the CSOC and NOC can help address incidents affecting network operations.

### 7.3 Stakeholders

Relevant stakeholders may include:
- Chief Information Security Officers (CISOs).
- Chief Executive Officers (CEOs).
- Chief Information Officers (CIOs).
- Board members.
- Investors.
- Customers.

Reporting should provide relevant information to the appropriate audience.

## 8. CSOC Models

The lecture introduces four CSOC models.

### 8.1 Integral

The integral model combines secure service development with infrastructure support and operations.

Personnel involved in operational support may also have knowledge of the systems developed earlier.

This can improve knowledge transfer.

### 8.2 Technology-Driven

The technology-driven model focuses on infrastructure support and operations.

It uses existing operational expertise but may be less involved in securing newly developed services.

### 8.3 Partly Outsourced (Hybrid)

The hybrid model distributes responsibilities between an external service provider and the organisation.

For example:
- Continuous monitoring may be outsourced.
- Analysis and penetration testing may remain in-house.

This model requires coordination and effective knowledge sharing.

### 8.4 Specialised

A specialised CSOC focuses on protecting particular environments or critical infrastructure.

The lecture gives Industrial Control Systems (ICS) and Supervisory Control and Data Acquisition (SCADA) systems as examples.

## 9. Human Elements of CSOC

The lecture identifies several factors that contribute to effective CSOC operations.

### 9.1 Stable Governance

A strong governance foundation supports operational excellence and continuous improvement.

### 9.2 Capable and Competent Specialists

Security specialists need the skills to conduct complex investigations and analyse collected information.

### 9.3 Education

User education helps reduce security risks associated with behaviour such as interacting with phishing links.

### 9.4 Policy Enforcement

Organisational policies must be enforced to address weaknesses such as weak passwords.

### 9.5 Outsourcing Considerations

Outsourcing does not automatically guarantee that a provider will always prioritise the customer's interests.

Organisations should consider the responsibilities and limitations of outsourced services.

### 9.6 Continuous Training and Certification

Security specialists require continuous training to maintain and improve their skills as threats and technologies change.

## 10. Key Takeaways

- CSOC design should reflect the organisation's needs and resources.
- CSOC operations involve monitoring, triage, response, analysis and reporting.
- Incident response performance can be measured through time-based metrics.
- Tier 1, Tier 2 and Tier 3 have different responsibilities.
- CSOCs must coordinate with incident responders, NOCs and stakeholders.
- Different CSOC models distribute responsibilities in different ways.
- Governance, expertise, education and continuous training are important to successful operations.
# Forensic Investigation and Analysis

## 1. Overview

Forensic investigation and analysis involve examining acquired digital evidence to identify information relevant to an investigation.

The process should be systematic and guided by the questions being investigated.

The lecture introduces the following broad stages:
1. Preparation.
2. Extraction.
3. Analysis of extracted data.
4. Conclusion.

## 2. Categories of Digital Evidence

The lecture discusses several categories of evidence.

### 2.1 Witness Evidence

Evidence provided by witnesses who have knowledge of relevant events.

### 2.2 Hearsay Evidence

Hearsay generally concerns a statement made outside the current court proceedings that is offered to prove the truth of the matter asserted.

The lecture distinguishes computer records into three categories:

1. Records that contain assertions made by people.
2. Records generated through a process that does not involve a human assertion.
3. Records combining both categories.

Examples of records containing human assertions include personal letters, memos and bookkeeping records entered by people.

### 2.3 Non-Hearsay Digital Evidence

Non-hearsay digital evidence includes records generated through processes that do not involve human assertions.

Examples discussed in the lecture include:
- Login event logs.
- Telephone toll records.
- Cell tower information.
- Email header information.

The classification of evidence is relevant to how it may be treated in legal proceedings.

### 2.4 Opinions and Expert Testimony

Expert testimony involves opinions provided by individuals with relevant expertise.

The lecture also discusses the court's ability to exclude evidence where its prejudicial effect outweighs its probative value.

## 3. Forensic Investigation Methodologies

### 3.1 Crime Scene Process Model

The lecture introduces a crime scene process model consisting of:

**Preserve**
- Preserve and isolate the digital crime scene.

**Survey**
- Survey the crime scene for obvious evidence.

**Document**
- Document the crime scene.

**Search**
- Search for remaining evidence.

**Reconstruct**
- Reconstruct events to determine how evidence came to be present.

These stages provide a structured approach to investigating a digital crime scene.

### 3.2 USA Department of Justice Digital Forensic Analysis Methodology

The lecture introduces the USA Department of Justice Digital Forensic Analysis Methodology as another investigation framework.

It is presented alongside the broader preparation, extraction, identification and analysis activities.

## 4. Challenges in Digital Forensics

The lecture identifies three broad categories of challenges.

### 4.1 Technical Challenges

Examples include:
- Different media formats.
- Encryption.
- Steganography.
- Anti-forensics.
- Live acquisition and analysis.
- Correlating activity across multiple machines and devices.

### 4.2 Legal Challenges

Examples include:
- Data stored in different geographical locations.
- Data ownership and accessibility.
- Jurisdictional issues.
- Privacy issues.
- Lack of standardised international legislation.
- Social media and cloud forensics.

The lecture also highlights the importance of better auditing of investigative processes.

### 4.3 Resource Challenges

Examples include:
- Large volumes of data.
- Time required to acquire and analyse forensic media.
- The need to triage large quantities of information.
- The need for faster examination processes.

## 5. Process Deliverables

The lecture identifies several possible deliverables from the forensic investigation process.

| Deliverable | Description |
|---|---|
| Search Leads | Information that helps direct further investigation |
| Extracted Data | Data obtained and processed from a source |
| Relevant Data | Information identified as potentially relevant to the investigation |
| New Data Source Leads | Additional sources discovered during examination |
| Analysis Results | Results obtained by examining and correlating relevant information |

For example, an investigation involving stolen credit card information may identify relevant files, discover additional email addresses or transaction logs, and compare extracted information with data provided by the requester.

## 6. Guiding Investigation with Questions

The lecture emphasises using questions to identify data sources and forensic resources.

Examples include:

1. What are the potential sources of data?
2. Which sources are most likely to contain useful information, and why?
3. Which source should be examined first?
4. Which forensic tools and techniques are appropriate?
5. Which internal groups or individuals should be involved?
6. What communications with external parties may be required?
7. Would the investigation differ depending on the time of the incident?
8. Would the investigation differ depending on the physical location?

These questions help investigators establish a reasoned approach rather than examining data without a clear objective.

## 7. Examination of Processed Evidence

The supplementary EnCase v7 materials introduce several concepts involved in examining processed evidence.

### 7.1 File Types and File Signatures

File extensions indicate the expected type of a file, but extensions alone may not accurately represent the file's actual contents.

File signatures are identifying patterns associated with particular file types.

Signature analysis compares file information with expected signatures to help identify:
- Matching file types.
- Aliased or incorrectly identified types.
- Bad signatures.
- Unknown file types.

This can help identify files whose extensions have been changed.

### 7.2 Compound Files

Compound or compressed archive files may contain multiple files within a single container.

These files may need to be examined to identify relevant contents.

### 7.3 Internet Artefacts

The EnCase materials discuss internet artefacts associated with several browsers, including Internet Explorer, Firefox, Safari, Opera and Chrome.

Examples of browser artefacts include:
- Bookmarks.
- Cookies.
- Downloads.
- Browsing history.
- Cache.
- Keyword searches.
- Form data.
- Visited links.

These artefacts may provide information about browser activity and user interactions.

### 7.4 Thumbnails

Thumbnail artefacts are smaller representations of images that may be retained by a system or application.

They can be relevant when examining image-related activity.

### 7.5 Evidence Processor Modules

The supplementary materials introduce evidence processing modules, including:
- Windows artefact parsing.
- Link parsing.

These modules assist in extracting and presenting information from particular types of digital artefacts.

### 7.6 Hash Libraries

Hash libraries can be used to organise known file hash values.

They can assist investigators in identifying files that match previously known entries.

### 7.7 Email Examination

The EnCase training materials also introduce email examination concepts, including:
- Email attachments.
- Displaying email threads.
- Conversations.
- Related messages.
- Deduplication of messages.

These functions can assist in organising and examining email-related evidence.

## 8. Analysis and Interpretation

The presence of a file or artefact does not automatically establish who created it, who accessed it or why it exists.

Investigators should distinguish between:
- What the evidence directly shows.
- What can reasonably be inferred.
- What remains uncertain.
- What requires additional corroboration.

Conclusions should be based on evidence rather than assumptions about a person's intentions or involvement.

## 9. Key Takeaways

- Investigations should follow a structured methodology.
- Digital evidence may be categorised differently depending on how it was generated.
- Technical, legal and resource challenges affect forensic investigations.
- Investigation questions help identify useful evidence sources.
- File signatures can help identify files whose extensions are misleading.
- Browser and email artefacts may provide useful investigative information.
- Findings must be interpreted carefully and should not exceed what the evidence supports。
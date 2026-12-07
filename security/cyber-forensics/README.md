# Cyber Forensics Process

A summary of the digital forensics investigation process covered in **Nanyang Polytechnic's IT3563 – Cyber Forensics Process** module.

This section documents the investigation workflow, tools, evidence-handling practices, examination techniques, and lessons from a practical assignment completed in 2023. It is intended as both a personal learning reference and a demonstration of foundational digital forensics knowledge.

---

## 1. Investigation Overview

The practical assignment involved a simulated investigation into suspected digital evidence.

The objective was to examine the devices, identify potentially relevant digital artifacts, preserve evidence integrity, and document the findings in a forensic report.

## 2. Investigation Workflow

The assignment followed an end-to-end forensic investigation process.

### 2.1 Case Assessment and Planning

Before examining the evidence, the investigation was planned around the case objectives and available information.

Activities included:
- Reviewing the case background and investigation objectives.
- Identifying potential sources of digital evidence.
- Planning the required tools, equipment, and resources.
- Conducting interviews to gather contextual information.
- Establishing the scope of the examination.

### 2.2 Evidence Collection

Evidence collection focused on identifying, documenting, and securing potential digital evidence.

Activities included:
- Documenting and photographing the collection environment.
- Recording the original location and condition of evidence.
- Assigning unique identifiers to collected items.
- Packaging and transporting evidence appropriately.
- Maintaining examiner notes and chain-of-custody documentation.

**Key concept — Chain of Custody**

A chronological record of who handled the evidence, when it was handled, and what happened to it. This helps establish accountability and support the integrity of evidence throughout an investigation.

### 2.3 Data Acquisition

The collected USB devices were acquired for forensic examination.

The assignment used:
- Tableau TD3 Forensic Imager V2.
- MD5 hashing for acquisition and verification comparisons.

The acquisition and verification hashes were compared to check whether the resulting forensic images matched the recorded acquisition values.

**Key concept — Forensic Imaging**

A forensic image is a copy of digital storage media created for examination. Working from an acquired image helps avoid unnecessary interaction with the original evidence.

**Key concept — Hash Verification**

A hash function generates a fixed-length value from data. Matching hash values provide evidence that the compared data has not changed between the hashing operations. A matching hash is an integrity check, not proof that the original evidence was authentic or that the evidence proves a particular person's actions.

### 2.4 Data Examination

The acquired images were examined using EnCase.

The assignment covered the examination of:
- File systems and directory structures.
- User accounts and system information.
- Computer names.
- Documents and images of interest.
- Internet and browser artefacts.
- Duplicate and corrupted files.

Windows Registry information was also examined, including the `SYSTEM` hive and timezone configuration.

### 2.5 Data Analysis

The examination results were reviewed to identify artefacts relevant to the investigation objectives.

The report grouped findings into categories such as:
- User and system information.
- Documents and images relevant to the case.
- Internet artefacts and search history.
- Duplicate files.
- Corrupted files.

Findings were bookmarked and documented for inclusion in the final report.

### 2.6 Reporting

The final report documented the investigation process and its findings.

The assignment included:
- Examination report.
- Summary of findings.
- Examiner's notes.
- Evidence worksheets.
- Chain-of-custody records.
- Supporting appendices.
- Conclusion and potential questions and answers.

---

## 3. Tools Used

| Tool | Purpose in the assignment |
|---|---|
| Tableau TD3 Forensic Imager V2 | Digital evidence acquisition |
| EnCase V7.12.01.18 | Forensic examination and analysis |

The assignment also included test cases covering areas such as file carving, image verification, corrupted-image detection, file-signature analysis, keyword searching, and bookmarking.

These are the tools and versions recorded in the 2023 coursework. They should not be taken as a recommendation of current industry tooling.

---

## 4. Key Concepts to Revisit

This section will be expanded as I refresh my understanding of the module.

| Concept | What to understand |
|---|---|
| Chain of Custody | Evidence handling and accountability |
| Forensic Imaging | Creating forensic copies of storage media |
| Hashing | Integrity verification and its limitations |
| File Systems | How files and directories are organised |
| File Carving | Recovering files from raw storage data |
| File Signatures | Identifying file types from their content |
| Windows Registry | System and user configuration artefacts |
| Internet Artefacts | Browser history and other traces of activity |
| Metadata | Information associated with digital files |
| Evidence Correlation | Connecting separate artefacts while accounting for alternative explanations |

---

## 6. Lessons Learned

The practical assignment highlighted several important principles:

1. **Preserve evidence integrity.** Evidence must be handled and documented carefully throughout the investigation.
2. **Document every stage.** Examiner notes and chain-of-custody records provide an audit trail.
3. **Verify acquired data.** Hash comparisons help assess whether forensic images match the data used during acquisition.
4. **Interpret artefacts in context.** Individual files or system artefacts rarely tell the entire story.
5. **Distinguish findings from conclusions.** Evidence can support an investigative hypothesis without conclusively proving attribution.
6. **Communicate clearly.** A forensic investigation is only useful when its methods, findings, and limitations can be understood by others.

---

## 7. Further Learning

Topics to revisit and develop beyond the original coursework:

- Modern forensic acquisition and verification practices.
- Windows forensic artefacts and Registry analysis.
- File-system structures and deleted-file recovery.
- Browser and internet artefact examination.
- Timeline analysis and event correlation.
- Forensic reporting and evidence interpretation.

---

## References and Source

- Nanyang Polytechnic — IT3563 Cyber Forensics Process.
- Original coursework tools: Tableau TD3 Forensic Imager V2 and EnCase V7.12.01.18.

*This README summarises the practical assignment and should be read as a record of coursework and learning. Further research is needed before treating any procedure as current professional best practice.*
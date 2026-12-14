# **Software Requirements Specification for MedGraphRAG**

**Medvedev Mikhail 25214**

**Shipilov Artyom 25214**

**Morev Villi 25213**

## **1\. Introduction**

### **1.1. Purpose**

MedGraphRAG helps users check whether the clinical guidelines of the Ministry of Health of the Russian Federation describe an interaction between two drugs or a contraindication for a drug in a specified disease. For each finding, the system displays the source document, the verbatim quote, its location, and any applicable conditions from the source. The response is for reference purposes only.

### **1.2. Project Scope**

The project covers the preparation of clinical guidelines and reference data, the extraction and validation of clinical statements, and their loading into Neo4j for lookup. Users can run drug interaction and contraindication checks in a browser using Streamlit or from the command line.

### **1.3. How to Read This Document**

This document is intended for project participants and instructors. UC denotes a use case, FR denotes a functional requirement, and NFR denotes a non-functional requirement. Section 6 describes how to verify the requirements.

## **2\. General Description**

### **2.1. System Architecture**

Page text is extracted from PDF clinical guidelines. A language model identifies statements regarding interactions and contraindications within the text. Extraction results are saved in JSON. The State Register of Medicines (GRLS) reference data is stored as a Parquet table. The ICD-10 reference data is stored separately in JSON.

Neo4j represents drugs by their International Nonproprietary Names (INNs) and diseases by ICD-10 codes. It stores confirmed relationships and automatically checked statements with their source information. The checker resolves drug names using GRLS data and searches Neo4j for the specified pair. The Streamlit and command-line interfaces use the same checker.

### **2.2. Actors**

| Actor | Goal and Actions |
| :---- | :---- |
| Checker User | Enters drug names or a drug name and an ICD-10 code. Reviews matching findings, their validation status, and the supporting quotes from the clinical guidelines. |
| Project Contributor Updating Data | Triggers document preparation, reference data updates, extraction, validation, and loading. Makes confirmed relationships and eligible automatically checked statements available for lookup. |

### **2.3. Operating Environment and Dependencies**

MedGraphRAG runs locally on Python 3.11+ and Neo4j 5.x. Data updates require access to clinical guidelines and reference data. Extraction requires a language model, for example through a local Ollama instance.

Both interfaces use Neo4j for verification. The Streamlit interface runs locally and is accessed through a web browser. It uses the local GRLS Parquet file for trade name suggestions when the file is available. The command-line interface uses GRLS data in Neo4j by default and supports a local Parquet dictionary. Command options are available via \--help.

## **3\. System Functions**

All three use cases have high priority. They cover data preparation and the two types of pair verification.

### **3.1. UC-01. Check Drug-Drug Interaction**

**Actor.** Checker User.

**Goal.** Determine whether the guidelines describe an interaction between two drugs and obtain the supporting quote and any applicable conditions.

**Precondition.** Neo4j is available with the reference data and clinical records needed for the check. If the command-line interface is configured to use a local GRLS dictionary, that file is also available.

**Trigger.** The user starts a check with two drug names.

**Main Scenario**

1. The user enters or selects the trade names or INNs of two drugs.  
2. The checker resolves both drug names to INNs and searches Neo4j for interactions between them.  
3. The checker returns confirmed\_match when it finds at least one confirmed relationship. If the lookup includes automatically checked statements and those are the only matches, the checker returns auto\_checked\_match. For each finding, the checker returns the interaction description, source, verbatim quote, and any applicable conditions.

**Alternatives.** The checker returns ambiguous with candidate names when a drug name has multiple matches. It returns insufficient\_data when the available data is insufficient or no eligible finding matches the input.

**FR-01.** Searching by two INNs must return the same set of interactions regardless of the order of input.

### **3.2. UC-02. Check Contraindication by ICD-10 Code**

**Actor.** Checker User.

**Goal.** Determine whether the guidelines describe a contraindication for the specified drug and disease and obtain the source.

**Precondition.** Neo4j is available with the reference data and clinical records needed for the check. If the command-line interface is configured to use a local GRLS dictionary, that file is also available.

**Trigger.** The user starts a check with a drug name and an ICD-10 code.

**Main Scenario**

1. The user enters or selects a trade name or INN and an ICD-10 code.  
2. The checker resolves the drug name to an INN and searches Neo4j for contraindications matching that INN and the exact ICD-10 code.  
3. The checker returns confirmed\_match when it finds at least one confirmed relationship. If the lookup includes automatically checked statements and those are the only matches, the checker returns auto\_checked\_match. For each finding, the checker returns the source, verbatim quote, and any applicable conditions.

**Alternatives.** The checker returns ambiguous with candidate names when the drug name has multiple matches. It returns insufficient\_data when the available data is insufficient or no eligible finding matches the exact code.

**FR-02.** The checker must search for contraindications by INN and exact ICD-10 code. A relationship with a parent or child code does not constitute a match on its own.

### **3.3. UC-03. Update Data for Checker**

**Actor.** Project Contributor Updating Data.

**Goal.** Prepare new documents and reference data and make confirmed relationships and eligible automatically checked statements searchable.

**Precondition.** Selected versions of the guidelines and the necessary reference data are available. A language model is available for extraction, and Neo4j is available for loading.

**Trigger.** The contributor initiates processing of a new document set or updates the source data.

**Main Scenario**

1. The contributor selects a document set. The system downloads the PDFs, extracts page text, and prepares the reference data.  
2. The contributor initiates extraction for a single page, selected documents, or the entire set. The system saves extracted statements by page in JSON and generates a report.  
3. The system verifies quotes against the page text and maps drug names to GRLS entries. The contributor reviews the meaning, participants, and conditions against the guidelines and clarifies drug names or disease codes when needed.  
4. The contributor starts the data load. The system loads reference data and approved confirmed relationships. A separate import makes eligible automatically checked statements available with their original status.

**Alternatives.** The system uses cached files for previously processed PDFs and records processing and loading errors in the report. Unresolved or disputed records remain pending clarification. Re-importing the same dataset preserves the record count.

| ID | Functional Requirement |
| :---- | :---- |
| FR-03 | Save the document version, PDF page number starting from 1, and section if present. For GRLS, retain the original dump and prepare reference data with unique combinations of trade name, INN, and ATC code sets. Preserve compound INNs in full. Specify in reports which registration statuses were checked for dump completeness. The current checks cover D (“Active”) and P (“Active, pending state registration”). IZM (“Modified”) entries are accounted for separately. |
| FR-04 | For each extracted statement, preserve participants, relationship type, conditions, description, exact quote, and source. Explicitly record whether the source affirms the relationship, denies it, or leaves it unresolved. |
| FR-05 | Verify that the quote can be uniquely located on the original page and includes the specified entities and conditions. Store the quote verbatim. Account for grammatical cases, letter casing, line wraps within words, and footnotes during verification. Mark disputed statements and unresolved names for review. |
| FR-06 | To load a confirmed relationship, require status confirmed, a source with a quote, and identified participants. A confirmed contraindication requires an exact ICD-10 code and a source that states the contraindication applies. Eligible automatically checked statements may be imported separately and retrieved with their original auto\_checked status. Use class\_level for statements about drug groups and verify applicability to individual drugs separately. |
| FR-07 | Load GRLS, ICD-10 reference data, and eligible clinical records into Neo4j. Retain separate records when different sources or conditions describe the same pair. Re-importing the same dataset must preserve the record count. |

**Stage Status.** Local extraction reports account for 13,300 pages. Of these, 12,261 were successfully processed, 1,032 were marked as empty, and 7 recorded errors. The results are saved in JSON. The repository supports loading reference data and importing automatically checked statements into Neo4j. The checker queries Neo4j for clinical findings. Loading confirmed clinical relationships from JSON is specified as a project requirement.

### **3.4. General Verification Rules**

**FR-08.** Identify a drug by its trade name or full INN. Treat a request as ambiguous if it matches multiple distinct trade name and INN pairs. For each candidate, show the trade name and INN when available. The command-line JSON response also includes ATC codes. Differing ATC codes within a single pair do not require clarification.

**FR-09.** Return the participants, conditions, source document identifier, quote location, and quote text for each finding. For interactions, also return the description. A shared ATC code alone does not establish a clinical relationship.

**FR-10.** The command-line interface must exit with code 0 when a check completes. It must report connection, reference data, or validation errors and exit with a non-zero code. The Streamlit interface must display an error message if the check cannot be completed.

## **4\. External Interface Requirements**

### **4.1. User Interfaces**

#### **4.1.1. Streamlit Web Interface**

Users can select or enter drug trade names, INNs, and ICD-10 codes. On submission, the application checks each pair of selected drugs for interactions and each drug–code pair for contraindications.

For each finding, the application displays its validation label, the document identifier, the location of the quote, the verbatim quote, and any applicable conditions. It also displays a description for drug interactions. The application labels a finding with status confirmed as a confirmed relationship and a finding with status auto\_checked as an automatically checked statement.

If a drug name is ambiguous, the application asks the user to clarify it and lists the matching options. If the check returns no findings, the application reports that no relationship was found in the available sources.

#### **4.1.2. Command Line Interface**

Both commands are executed via python \-m src.graph.prescription\_cli.

| Command | Input |
| :---- | :---- |
| drug-drug | Two drug names via \--first and \--second. |
| drug-disease | A drug name via \--drug and an ICD-10 code via \--icd10. |

The JSON response includes the overall status, confirmed relationships in matches, and name resolution details. For a single drug lookup, name resolution details are returned in drug\_search. For a drug pair, they are returned in first\_drug\_search and second\_drug\_search.

The optional \--include-auto-checked flag, placed before the subcommand, includes eligible automatically checked statements in auto\_checked\_matches. When these are the only matches, the response status is auto\_checked\_match.

The checker returns insufficient\_data when the available data is insufficient or no eligible finding matches the input under the selected options. This outcome leaves the safety of the combination undetermined.

### **4.2. Other Systems and Files**

| Source or Component | Data Exchange |
| :---- | :---- |
| Ministry of Health Guidelines System | Provides a list of document versions and raw PDFs. Text and tables extracted from the PDFs are saved separately in Parquet. |
| GRLS and ICD-10 | Provide raw reference data. The prepared GRLS data is stored in Parquet, and the prepared ICD-10 data is stored in JSON. |
| Language Model | Receives page text via API. Extracted statements are saved in JSON. |
| Neo4j | Stores reference data, confirmed relationships, and automatically checked statements queried by the checker. |

## **5\. Non-Functional Requirements**

| ID | Area | Requirement |
| :---- | :---- | :---- |
| NFR-01 | Performance | Measure document processing time and checker response time separately. Define acceptable thresholds, benchmark datasets, and hardware specifications before benchmark testing. |
| NFR-02 | Reliability | Save results after each completed page. Support resumption of interrupted processing and retries for failed pages. Track successful, empty, failed, and pending pages separately. |
| NFR-03 | Verifiability and Quality | Verify entities, negations, quote accuracy, and condition completeness against the source PDFs on a sample dataset. Define the sample size and quality thresholds before evaluation. Use temperature 0 during extraction to reduce variability. |
| NFR-04 | Privacy | Operate without patient personal data. Store Neo4j passwords and external LLM API keys in local configurations. Keep these credentials out of the repository, reports, and error logs. |
| NFR-05 | Extensibility | Allow changes to the language model and API URL through configuration. Support alternative name resolution modules that conform to the output specification. |

## **6\. Verification of Requirements**

| Scenario | Verification and Expected Result |
| :---- | :---- |
| UC-01 | Query a pair with a confirmed interaction in both input orders. Both queries must return the same relationships, quotes, and conditions. |
| UC-02 | Query an exact code with a confirmed contraindication, then query a related code with no eligible finding of its own. The first query must return confirmed\_match, and the second must return insufficient\_data. |
| UC-03 | Prepare a benchmark set, cross-check statements against the PDFs, and re-import the dataset. Completed pages must persist after an interruption. Only records with status confirmed may appear in the confirmed results. Automatically checked statements must retain their auto\_checked status when displayed. Re-importing must preserve the record count. |
| General Rules | Test an ambiguous drug name, an unknown drug, a pair with no matching finding, and an unavailable Neo4j connection. Verify the return statuses, candidate options, and CLI exit codes. Check that error messages keep database credentials confidential. |
| Streamlit Interface | Run two checks using synthetic data. For a known match, verify that the interface displays the correct validation label, document identifier, quote location, verbatim quote, and any applicable conditions. For an ambiguous name or a case with no matching data, verify that the interface lists the candidate options or displays the corresponding no-match message. |
| Speed and Quality | Measure processing and response times on a benchmark dataset, cross-check retrieved findings against the PDFs, and compare the results with the defined thresholds. |

## **Glossary**

| Term | Definition |
| :---- | :---- |
| Clinical Guidelines (КР) | Source documents for clinical statements about contraindications and drug interactions. |
| GRLS | State Register of Medicines. Used to resolve drug names. |
| INN | International Nonproprietary Name of an active substance or combination of substances. |
| ATC | Anatomical Therapeutic Chemical Classification System. A drug may correspond to multiple ATC codes. |
| ICD-10 | International Classification of Diseases, 10th Revision. Used to identify diseases by code. |
| Neo4j | Graph database that stores reference data and clinical records. |
| Checker | Module that resolves drug names and searches the graph for findings matching a pair. |
| Parquet | File format for storing tabular data. |


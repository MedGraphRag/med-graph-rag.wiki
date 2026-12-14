# PROJECT VISION & ROADMAP: MedGraphRAG

## 1. Problem Statement

| | Description |
|---|---|
| **Problem** | Patients with multiple medical conditions cannot safely verify the compatibility of medications prescribed by different physicians. General-purpose LLMs produce potentially life-threatening hallucinations, while pharmaceutical reference databases (Vidal, RLS) require users to read dozens of pages of unstructured drug instructions. |
| **Target Audience** | Patients with comorbidities who take multiple medications simultaneously. |
| **Consequences** | Adverse drug effects and mutual neutralization of medications. |
| **Solution** | A GraphRAG-based service that automatically checks medication lists against a knowledge graph built from official clinical guidelines of the Russian Ministry of Health (ICD-10 + State Register of Medicines in Neo4j), explicitly identifying risks without hallucinations. |

---

## 2. Project Scope

### In Scope
- Parsing official clinical guidelines of the Russian Ministry of Health (`cr.minzdrav.gov.ru`) for selected therapeutic areas (cardiology and endocrinology).
- Ontological mapping of diagnoses to ICD-10 codes and drug trade names to International Nonproprietary Names (INNs) using the State Register of Medicines (GRLS).
- Automated inference of transitive contraindications through the ICD-10 hierarchy in Neo4j.
- Multi-agent analysis of medical history using LangGraph, including factual accuracy evaluation (Faithfulness).
- Comparative benchmarking (GraphRAG vs. traditional RAG vs. standalone LLM) on 50 clinical cases.

### Out of Scope (Non-Goals)
- **Direct medical diagnosis:** the system only verifies the compatibility of previously selected medications with specified diagnoses.
- **Handwritten prescription recognition (OCR):** normalized textual data is provided as input.
- **Use as a certified medical device:** the project is a research prototype.

---

## 3. Development Areas

### 1. Data Engineering and Ontological NLP Pipeline (Python / NLP)

- **Parsing unstructured clinical guidelines:** extracting tables, dosage regimens, and lists of restrictions from 50+ official documents published by the Russian Ministry of Health.
- **Terminology normalization (Entity Resolution):** mapping drug trade names to INNs from GRLS and linking disease descriptions to ICD-10 codes using a combination of heuristics and vector embeddings (`sentence-transformers`).
- **Extraction quality evaluation:** annotating a test dataset and calculating precision, recall, and F1-score for medical named entity recognition (NER).

### 2. Graph Modeling and Logical Inference (Neo4j / Ontologies)

- **Ontology design:** defining the `Disease` (ICD-10 hierarchy), `Drug` (active pharmaceutical ingredient / INN), `Interaction` (drug-drug interaction), and `Symptom` classes.
- **Ontological inference:** implementing transitive propagation of restrictions (if a drug is contraindicated for a parent ICD-10 class, it is automatically considered contraindicated for all its child disease categories).
- **GraphRAG Query Engine:** implementing optimized Cypher queries to identify k-hop incompatibility paths across $N$ diagnoses and $M$ medications.

### 3. Multi-Agent Architecture, Benchmarking, and UI (LangGraph / Evaluation)

**LangGraph state machine:**

1. *Medical History Parsing Agent:* extracts a list of comorbid conditions and current medications.
2. *Graph Verification Agent:* retrieves a risk-related subgraph from Neo4j.
3. *Clinical Arbitration Agent:* evaluates dosages and the severity of drug interactions.
4. *Report Generation Agent:* generates explanations with references to relevant sections of clinical guidelines.

- **Testing:** building a dataset of 50 complex clinical cases involving comorbidities in which general-purpose LLMs generate potentially dangerous prescriptions.
- **Benchmarking:** automated evaluation using Ragas metrics (Faithfulness, Context Recall) and development of a Streamlit-based user interface.

---

## 4. Roadmap

### SEMESTER 1: Database, Ontology, and First Vertical Slice

**1. Data Collection and Ontology Design**

- Collecting clinical guidelines for cardiology and endocrinology from the Ministry of Health website and parsing INN data from GRLS.
- Deploying Neo4j in Docker, importing the ICD-10 hierarchical tree, and designing relationship schemas: `[:CONTRAINDICATED_WITH]` and `[:INTERACTS_WITH]`.
- Developing a basic Streamlit interface (a form for entering diagnoses and medication lists) and configuring access to LLM APIs (Groq/DeepSeek).

**2. Relation Extraction and Logical Inference**

- Extracting triples `(Drug) -> [:CONTRAINDICATED_WITH] -> (Disease)` using LLMs with Pydantic schemas (`Instructor`).
- Implementing Cypher-based logic for transitive inheritance of contraindications through the ICD-10 class hierarchy.
- Prompt engineering for the basic verification agent and eliminating hallucinations by providing an isolated subgraph retrieved from Neo4j.

**3. End-to-End MVP and Relation Validation**

- Normalizing and consolidating drug names using vector embeddings.
- Importing an initial set of verified relationships into Neo4j and optimizing database indexes.
- Building the MVP: `Input: 2 diagnoses + a medication -> Neo4j identifies a contraindication path -> LLM generates an explanation -> Results displayed in the UI`.
- Interim project defense.

---

### SEMESTER 2: Multi-Agent Systems, Polypharmacy, and Scientific Experimentation

**4. Multi-Agent Architecture (LangGraph)**

- Expanding the document corpus by including sections on drug-drug interactions (DDIs).
- Implementing polypharmacy analysis (graph-based analysis of the simultaneous use of three or more medications and their cumulative toxic effects).
- Implementing a LangGraph state machine with responsibilities distributed among the medical history extraction agent, graph verification agent, and report generation agent.

**5. Benchmarking**

- Cleaning the knowledge graph and calculating entity extraction quality metrics (Precision and Recall).
- Exporting the ontology to OWL/RDF format and validating its logical consistency using an external reasoner.
- Building a dataset of 50 complex clinical test cases and conducting evaluation using the Ragas framework to measure factual accuracy.

---

## 5. Future Development Opportunities

### 1. Laboratory Test Results Integration (Numerical Constraints)

- **Current functionality:** rule-based verification of whether a medication is contraindicated for a specific disease.
- **Future development:** incorporating numerical values from laboratory test reports (e.g., INVITRO, Gemotest).

The user enters a blood test result (e.g., creatinine or bilirubin levels), and the system adjusts the dosage or warns about potential kidney or liver overload.

### 2. Medication Packaging and Barcode Recognition

- Instead of manually entering complex medication names, users can point their camera at a **medication package or barcode**.
- Printed text or barcodes are recognized using standard libraries with 100% accuracy and immediately mapped to the corresponding INN.

### 3. Automated Identification of Safe Alternatives

If the system identifies that a prescribed medication is incompatible with a diagnosis, it not only issues a warning but also **searches the knowledge graph for an alternative**.

The system identifies a medication from the same clinical and pharmacological group that does not have the identified contraindication.

### 4. Medication Timing and Administration Intervals

For medications that interfere with each other's absorption in the gastrointestinal tract (e.g., antibiotics and antacids or iron supplements), the system suggests a safe administration schedule (*“Take these medications at least three hours apart”*).

### 5. Mobile Application

### 6. Multi-Agent Debate

# Software Requirements Specification (SRS)

**AAIE – Data Curation and Generation**
**Version:** 1.0
**Date:** September 17, 2025

---

## 1. Introduction

### 1.1 Purpose

This document defines the requirements for the Data Curation Pillar of the AAIE project. The system enables contributors to curate, validate, and manage a unified dataset of student-like submissions that blend human and AI writing. The curated dataset underpins the LLM and Product pillars by providing high-quality, structured, and balanced training and evaluation data.

Version 1.0 reflects major updates since v0.1, including:

* A refined JSON schema with rubric weights and submission labels (`ai`, `human`, `hybrid`).
* A suite of automation scripts for validation, data generation, bias auditing, and dataset rebalancing.
* Improved contributor workflows with stronger CI enforcement.

### 1.2 Scope

The Data Curation Pillar provides workflows and tools that allow contributors to:

* Create rubric-based prompts and store them in a unified JSON schema.
* Record LLM interactions and final submissions across five quality levels (Excellent → Poor).
* Label submissions as **AI** (entirely AI-generated), **Human** (at least one paragraph is fully human-written), or **Hybrid** (at least one paragraph edited/expanded by a human).
* Assign weights to rubric criteria to reflect their relative importance.
* Run validation pipelines locally and in CI to guarantee compliance.
* Automate synthetic submission generation at scale.
* Detect and address dataset imbalance or bias.
* Manage contributions and reviews through GitHub.


### 1.3 Definitions, Acronyms, and Abbreviations  
* **AAIE**: Artificial Assessment Intelligence for Educators  
* **JSON**: JavaScript Object Notation  
* **CI**: Continuous Integration  
* **LLM**: Large Language Model  
* **PR**: Pull Request  
* **HD**: High Distinction (university grading band)  
* **GLO**: Graduate Learning Outcome  
* **API**: Application Programming Interface  
* **QA**: Quality Assurance  
* **CSV**: Comma-Separated Values  
* **Schema**: A defined structure that dataset entries must conform to  
* **Synthetic Submission**: A fictional student response generated via LLM prompts  

---

## 2. Overall Description

### 2.1 Product Perspective

The Data Curation Pillar acts as the foundation of AAIE. It ensures data quality, balance, and reliability before the dataset is consumed by the LLM pillar for training and the Product pillar for educator-facing tools.

It is tightly integrated with GitHub Actions for CI validation, and its modular scripts (validation, generation, auditing, rebalancing) allow the dataset to scale efficiently while maintaining integrity.

### 2.2 User Needs

* **Contributors** need clear schema rules, validation tools, and automation to reduce manual errors.
* **Reviewers** need reliable validation + audit reports to make confident merge decisions.
* **Downstream teams (LLM/Product)** need consistent, bias-audited, and balanced datasets for reliable experimentation and feature building.

### 2.3 Constraints

* All contributions must conform to the updated schema (with weights + labels).
* Each rubric requires 5 quality-band submissions.
* Dataset must maintain representation across AI, Human, and Hybrid categories.
* Scripts require Python 3.x and GitHub Actions for CI.

---

## 3. System Features

### 3.1 JSON Schema with Weights and Labels

**Description:** Defines structure for all curated data.
**Acceptance Criteria:**

* Each rubric criterion includes a `weight` (sum = 100).
* Each submission includes a `label` field (`ai`, `human`, `hybrid`).
* Schema enforces quality bands and field completeness.

### 3.2 Validation CI Script

**Description:** Automated validation of schema compliance.
**Acceptance Criteria:**

* Runs on every PR via GitHub Actions.
* Detects missing fields, invalid weights, or incorrect file name, domain name, labels, etc.
* Rejects non-compliant files.
* [Validation CI Guide and Documentation](scripts/validation_workflow.md)

### 3.3 Data Generation Pipeline Script

**Description:** Automates creation of synthetic submissions.
**Acceptance Criteria:**

* Generates submissions across 5 quality bands.
* Supports selection of rubric/domain.
* Outputs schema-compliant JSON with correct labels.
* [Data Generation Guide](#)

### 3.4 Bias Auditing Script
 
**Description:**
A Python script that analyzes datasets containing assignment rubrics and student submissions (e.g., prompts, questions, answers) to detect potential bias (e.g. genders, cultures, ethnicities, loaded languages) and generates actionable mitigation guidelines.
 
**Acceptance Criteria:**
- Accept semi-structured text data (JSON) of rubric files
-  Output md reports of:
  - Flagged bias entries and guidelines for each audited file.
  - Combined summaries of bias detecting across domains and files.
* [Bias Auditing Guide](scripts/bias_audit_design.md)

### 3.5 Data Rebalancing Script

**Description:** Automates fixes for imbalance.
**Acceptance Criteria:**

* Identifies missing bands/labels.
* Generates additional submissions to close gaps.
* Ensures balanced dataset distribution.
* [Data Rebalancing Guide](#)

### 3.6 Peer and Senior Review Workflow

**Description:** Structured GitHub-based reviews.
**Acceptance Criteria:**

* PR template enforces rubric ID + domain.
* Requires 2 peer + 1 senior approvals.
* Review checklist integrated.

### 3.7 Schema Documentation Access  
**Description:** Provides human-readable schema.  
**Acceptance Criteria:**  
- schema_reference.md in repo  
- Example JSON in samples/  
- Linked in README  

### 3.8 Domain and Quality Coverage Reporting  
**Description:** Tracks domain coverage.  
**Acceptance Criteria:**  
- Counts rubrics + submissions per domain  
- Highlights missing quality bands  
- Export as CSV/JSON  


---

## 4. Non-Functional Requirements

* **Performance:** Validation <5s per file, CI <2m per PR.
* **Usability:** Clear error messages, contributor docs.
* **Reliability:** Invalid merges prevented by CI + structured review.
* **Scalability:** Dataset grows from 100 → 1000+ JSON entries without refactor.
* **Maintainability:** Scripts are modular and versioned.
* **Data Integrity:** GitHub version control and schema enforcement guarantee traceability.

---


## 5. Next Steps – Project Direction

1. **Increase Human and Hybrid Coverage**

   * Current dataset is \~90% AI submissions, with only \~10% Human/Hybrid.
   * Goal: rebalance so Human + Hybrid submissions reach parity with AI in both number and quality bands.
     **How:**
   * Recruit contributors to write human paragraphs and edits following rubric weights.
   * Prioritize Hybrid submissions by editing AI drafts with transitions, inserted sentences, and rewrites.
   * Validate balance weekly using the Bias Auditing Script, with reports tracked in CI.

2. **Multi-Turn Revision Chains**

   * Simulate realistic student–AI interactions with iterative feedback loops.
     **How:** Extend schema to support multiple rounds of `llm_question`/`llm_answer` and update generation pipeline.

3. **Bias + Quality Benchmarking**

   * Define target distribution benchmarks for domains, quality bands, and labels.
   * Automate weekly audit reports shared to all pillars.
     **How:** Extend bias auditing script to include benchmark thresholds and CI alerts.

4. **Dashboard for Reporting**

   * Provide visual insights on dataset growth, coverage, and imbalance.
     **How:** Build a lightweight dashboard (e.g., Streamlit/Plotly) fed by audit/rebalancing scripts.

5. **Cross-Pillar Integration**

   * Deliver labeled and balanced datasets to LLM team for training trials.
   * Provide curated samples for Product team’s educator-facing demos.
     **How:** Define export formats (CSV/JSON subsets) and schedule sync with other pillars.

---

## 6. References

* [Python Documentation](https://docs.python.org/3/)
* [JSON Schema](https://json-schema.org/)
* [jsonschema Library](https://python-jsonschema.readthedocs.io/)
* [GitHub Actions](https://docs.github.com/en/actions)
* [OpenAI API Reference](https://platform.openai.com/docs/api-reference)
* [Prompt Engineering Guide](https://github.com/dair-ai/Prompt-Engineering-Guide)
* [Creative Commons License Directory](https://creativecommons.org/about/cclicenses/)
# Assignment #2:
**Course:** 
**Student:** Tarun Sarikopula
**Student ID:** 9036541
**Date:** October 10, 2025  

---

## 1. Introduction

The client is an AI developer who gathers public web data through web scraping to train AI models. During discussions, two key challenges were identified:

1. The scraped training data mixes questions and answers, making it difficult for developers to categorize and use for self-assessment.  
2. The AI models may be trained on unbalanced or biased data, reducing their performance and reliability.

This document defines clear, testable **functional and system requirements**, outlines **assumptions and validation steps**, and provides a structured list of **implementation tasks**.  
All requirements have been refined using best practices to ensure they are **specific, measurable, achievable, relevant, and testable (SMART)**.

---

## 2. Problem Analysis

| Problem | Description | Impact |
|----------|--------------|---------|
| Data Mixing | Questions and answers are not separated in the scraped dataset. | Hard to categorize data and evaluate developer understanding. |
| Bias in Data | Datasets may overrepresent certain topics or viewpoints. | Produces biased and inaccurate AI models. |
| Lack of Validation | Developers cannot easily verify dataset quality. | Reduces trust and slows down AI development. |

**Desired Outcome:**  
A structured, balanced, and validated dataset system that allows developers to manage, assess, and improve their AI training data.

---

## 3. User Requirements

| ID | User Requirement | Rationale |
|----|------------------|------------|
| UR1 | Developers need training questions categorized separately from answers. | Supports self-affirmation and easier data organization. |
| UR2 | Developers need confirmation that the dataset is balanced and unbiased. | Ensures fair and accurate AI model training. |
| UR3 | Developers want to visualize data balance across categories. | Increases transparency and understanding of dataset composition. |
| UR4 | Developers want to easily update or correct mislabeled data. | Improves ongoing dataset quality. |
| UR5 | Developers want to import and export data efficiently. | Simplifies the integration with AI training workflows. |

---

## 4. Functional Requirements

| ID | Functional Requirement | Linked User Requirement |
|----|------------------------|--------------------------|
| FR1 | The system shall store questions and answers in separate database tables or collections. | UR1 |
| FR2 | The system shall allow tagging and categorizing of questions by topic or difficulty. | UR1 |
| FR3 | The system shall generate bias and balance reports showing the proportion of data across categories. | UR2 |
| FR4 | The system shall display visual summaries (charts, graphs) representing data balance. | UR3 |
| FR5 | The system shall allow users to modify, delete, or correct mislabeled data entries. | UR4 |
| FR6 | The system shall allow importing and exporting of datasets in standard formats (CSV, JSON). | UR5 |
| FR7 | The system shall provide an API endpoint to retrieve balanced datasets for AI model training. | UR2 |

---

## 5. System (Non-Functional) Requirements

| ID | System Requirement | Category |
|----|--------------------|-----------|
| SR1 | The system shall process dataset balance checks within 5 seconds for up to 100,000 entries. | Performance |
| SR2 | The system shall follow ethical and legal data usage policies for web-scraped data. | Compliance |
| SR3 | The user interface shall allow drag-and-drop data upload and real-time progress display. | Usability |
| SR4 | The system shall support concurrent access by at least 10 users. | Reliability |
| SR5 | The system shall maintain 99% uptime and automatic daily backups. | Availability |
| SR6 | All data edits and deletions shall be logged with user details and timestamps. | Auditability |

---

## ## 6. Assumptions & Validation Plan

| Assumption ID | Assumption | Validation Plan |
|----------------|-------------|-----------------|
| A1 | Developers will have access to publicly available and legally usable web data sources. | Verify compliance with data collection policies and confirm permitted scraping sources with the client. |
| A2 | The client’s AI training models require separate and categorized question-answer data. | Review the client’s existing AI pipeline and confirm data structure and storage format requirements. |
| A3 | The client can provide representative sample datasets for testing bias detection functionality. | Obtain at least one sample dataset during the requirements validation phase for initial analysis. |
| A4 | Bias detection can be achieved through category frequency and statistical distribution analysis. | Validate bias detection logic and approach with the client’s data science team during prototype review. |
| A5 | The expected dataset size will not exceed approximately 500,000 records per dataset. | Confirm data scale and storage limitations with the client during sprint planning and system design review. |

---

## 7. Refinement of Existing Requirements

### Original Requirement 1  
> Developers want to have categorized training questions that are separate from the answers because developers care about self-affirmation.

**Refined Requirement:**  
> The system shall separate questions and answers into distinct, categorized collections, allowing developers to review and test their knowledge without accessing answers prematurely.

**Validation:**  
- Review user flow with client to confirm categorization structure.  
- Conduct walkthrough using sample dataset.

---

### Original Requirement 2  
> Developers want to know that the training data they are using is “balanced” (does not contain biases) because this will give them better AI models.

**Refined Requirement:**  
> The system shall analyze datasets and generate a bias report that highlights any category imbalance greater than 5% across all topics.

**Validation:**  
- Test report accuracy using simulated biased datasets.  
- Client review to confirm bias threshold (5%) meets expectations.

---

## 8. Implementation Tasks

| Task ID | Task Description | Outcome | Dependencies |
|----------|-----------------|----------|---------------|
| T1 | Design database schema for storing questions and answers separately. | Supports FR1 | None |
| T2 | Implement data import module (CSV/JSON). | Supports FR6 | T1 |
| T3 | Develop categorization and tagging interface. | Supports FR2 | T1 |
| T4 | Build dataset balance analysis module. | Supports FR3 | T1, T2 |
| T5 | Create data visualization dashboard for bias reports. | Supports FR4 | T4 |
| T6 | Add data editing and correction functionality. | Supports FR5 | T1 |
| T7 | Implement data export and API endpoints. | Supports FR7 | T6 |
| T8 | Conduct client validation and feedback session. | Confirms A1–A5 | All above |

---

## 9. Git Best Practices

**Repository Name:** `AIDataRequirementsProject`  
**Branching Strategy:**  
- `main` — stable version  
- `dev` — ongoing development  
- `feature/*` — for individual features (e.g., `feature/data-analysis`)

**Recommended Commit Pattern:**
| Commit Example | Purpose |
|----------------|----------|
| `feat: add functional and system requirements` | Initial version of requirements. |
| `docs: refine assumptions and validation section` | Improved documentation clarity. |
| `chore: update README and repo link` | Maintenance update. |
| `refactor: improved task structure for clarity` | Updated task section based on feedback. |

**Best Practice Summary:**
- Each commit should represent one logical change.  
- Use clear, lowercase prefixes (`feat`, `fix`, `docs`, `chore`, `refactor`).  
- Push commits regularly with meaningful messages.

---

## 10. Conclusion

This document provides a comprehensive and validated set of requirements for the AI developer’s dataset management system.  
It includes well-structured **user, functional, and system requirements**, explicitly stated **assumptions with validation plans**, and a clear **implementation task breakdown**.  
By following this plan, the development team can deliver a reliable, unbiased, and well-organized AI data management solution.

---

## 11. GitHub Repository

**Link:** [https://github.com/TarunSarikopula/AIDataRequirementsProject](https://github.com/TarunSarikopula/AIDataRequirementsProject)

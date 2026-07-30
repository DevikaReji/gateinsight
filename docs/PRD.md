# Product Requirements Document (PRD)

# GATE Performance Evaluation and Analytics Platform

**Version:** 1.0
**Project Type:** Web-Based Analytics Platform
**Target Users:** GATE Aspirants

---

# 1. Project Overview

The GATE Performance Evaluation and Analytics Platform is a web application designed to automatically evaluate a candidate's GATE examination performance using official examination documents.

The platform accepts three user-provided inputs:

* Master Question Paper (PDF)
* Official Answer Key (PDF)
* Candidate Response Sheet (HTML file or response page URL)

Using these inputs, the system reconstructs the examination, calculates the candidate's score according to the official GATE marking scheme, and generates detailed visual analytics showing subject-wise performance, topic-wise performance, question type analysis, strengths, and weak areas.

Unlike simple score calculators, the platform automatically resolves the mismatch between the master question paper and the randomized question order found in individual response sheets.

To improve efficiency, the platform maintains a cache of previously processed GATE papers, allowing subsequent evaluations of the same paper to bypass extraction and preprocessing.

---

# 2. Problem Statement

The official GATE portal provides candidates with:

* A master question paper
* An answer key
* A personalized response sheet

However:

* Questions appear in different orders in every candidate's response sheet.
* The master paper does not contain question types.
* The answer key does not contain question marks.
* Students must manually compare three different documents to calculate their scores.
* No official tool provides subject-wise or topic-wise performance analysis.

This project automates the complete evaluation process while preserving the official GATE marking scheme.

---

# 3. Objectives

## Primary Objectives

* Automatically evaluate GATE response sheets.
* Calculate official examination scores.
* Generate comprehensive performance analytics.
* Identify strengths and weak subjects.
* Visualize examination performance.

## Secondary Objectives

* Minimize repeated processing using cached paper datasets.
* Support multiple GATE disciplines and examination years.
* Provide a scalable architecture for future GATE papers.

---

# 4. Scope

## Included

* PDF processing
* HTML response parsing
* Automatic question mapping
* Official score calculation
* Subject-wise analysis
* Topic-wise analysis
* Question type analysis
* Performance visualization
* Automatic paper caching

## Excluded

* User login
* User accounts
* Ranking prediction
* Mock examinations
* AI tutoring
* Chatbot
* Study planner
* Social features

---

# 5. System Inputs

Every evaluation requires three official GATE resources.

### Master Question Paper (PDF)

Contains

* Question statements
* Question options
* Question numbering
* Mark allocation sections

Example

```
Q.1 – Q.5 Carry ONE mark Each

Q.6 – Q.30 Carry TWO marks Each
```

---

### Official Answer Key (PDF)

Contains

* Question number
* Question type
* Correct answer

Question types include

* MCQ
* MSQ
* NAT

---

### Candidate Response Sheet

Contains

* Question ID
* Question text
* Candidate response
* Attempt status

The ordering of questions differs from the master paper.

---

# 6. Functional Requirements

## Module 1 — Input Processing

The application shall allow users to upload:

* Master Question Paper
* Official Answer Key
* Response Sheet

The system shall validate:

* File format
* File integrity
* Supported examination paper

---

## Module 2 — Paper Identification

The system shall identify:

* Examination year
* GATE discipline
* Shift (where applicable)

Each paper shall be assigned a unique identifier.

Example

```
GATE_2026_CS_SHIFT1
```

---

## Module 3 — Paper Cache

Since official GATE papers remain unchanged after publication, the platform shall maintain a permanent cache.

When a paper is uploaded:

**If cached**

* Load processed dataset

**Otherwise**

* Parse documents
* Construct dataset
* Store in cache

The cache shall contain:

* Extracted questions
* Mark allocation
* Question types
* Correct answers
* Subject mapping
* Topic mapping

---

## Module 4 — Question Paper Extraction

The parser shall extract:

* Question number
* Question text
* Options
* Section
* Marks

Mark values shall be assigned using section headers.

Example

```
Q.1 – Q.5 Carry ONE mark Each
```

Results in

```
Question 1 → 1 mark

Question 2 → 1 mark

...

Question 5 → 1 mark
```

---

## Module 5 — Answer Key Extraction

The parser shall extract

* Question number
* Question type
* Correct answer

Example

```
Question 7

MCQ

Answer = 2
```

or

```
Question 18

MSQ

Answers = 1,3
```

---

## Module 6 — Unified Paper Dataset

The extracted information from both documents shall be merged.

Each question record shall contain:

* Paper ID
* Question Number
* Question Text
* Options
* Marks
* Question Type
* Correct Answer
* Subject
* Topic

---

## Module 7 — Response Sheet Parsing

The response parser shall extract

* Question ID
* Displayed question
* Selected response
* Attempt status

Because response sheets use randomized ordering, question numbers cannot be directly matched.

---

## Module 8 — Question Mapping

The platform shall map response sheet questions to the master paper.

Matching priority:

1. Exact text match
2. Normalized text comparison
3. Semantic similarity (sentence embeddings)

Each mapping shall receive a confidence score.

---

## Module 9 — Score Calculation

The platform shall calculate marks using information from both extracted datasets.

* Marks are obtained from the Master Question Paper.
* Question type is obtained from the Official Answer Key.

### Official Marking Scheme

| Question Type | Marks | Correct | Incorrect | Unattempted |
| ------------- | ----- | ------- | --------- | ----------- |
| MCQ           | 1     | +1      | -1/3      | 0           |
| MCQ           | 2     | +2      | -2/3      | 0           |
| MSQ           | 1     | +1      | 0         | 0           |
| MSQ           | 2     | +2      | 0         | 0           |
| NAT           | 1     | +1      | 0         | 0           |
| NAT           | 2     | +2      | 0         | 0           |

The system shall calculate:

* Total marks
* Correct answers
* Incorrect answers
* Skipped questions
* Negative marks

---

# 7. Subject and Topic Mapping

Each GATE discipline shall maintain a predefined mapping between question numbers and academic subjects.

The mapping is generated once for each official paper during preprocessing and reused for future evaluations.

## Example — GATE Computer Science

| Subject                                | Example Topics                           |
| -------------------------------------- | ---------------------------------------- |
| Engineering Mathematics                | Linear Algebra, Probability, Calculus    |
| Digital Logic                          | Boolean Algebra, Combinational Circuits  |
| Computer Organization and Architecture | Pipelining, Cache Memory                 |
| Programming and Data Structures        | Arrays, Trees, Graphs                    |
| Algorithms                             | Sorting, Dynamic Programming             |
| Theory of Computation                  | DFA, PDA, Turing Machines                |
| Compiler Design                        | Parsing, Lexical Analysis                |
| Operating Systems                      | Scheduling, Deadlocks, Memory Management |
| Databases                              | SQL, Normalization, Transactions         |
| Computer Networks                      | Routing, TCP/IP, Congestion Control      |
| General Aptitude                       | Quantitative, Verbal Reasoning           |

---

## Example — GATE Electronics and Communication

| Subject                 |
| ----------------------- |
| Engineering Mathematics |
| Networks                |
| Signals and Systems     |
| Electronic Devices      |
| Analog Circuits         |
| Digital Circuits        |
| Control Systems         |
| Communications          |
| Electromagnetics        |
| General Aptitude        |

---

## Example — GATE Electrical Engineering

| Subject                 |
| ----------------------- |
| Engineering Mathematics |
| Electric Circuits       |
| Signals and Systems     |
| Electrical Machines     |
| Power Systems           |
| Control Systems         |
| Electrical Measurements |
| Analog Electronics      |
| Digital Electronics     |
| Power Electronics       |
| General Aptitude        |

---

## Example — GATE Mechanical Engineering

| Subject                 |
| ----------------------- |
| Engineering Mathematics |
| Applied Mechanics       |
| Strength of Materials   |
| Fluid Mechanics         |
| Thermodynamics          |
| Heat Transfer           |
| Manufacturing           |
| Industrial Engineering  |
| Machine Design          |
| Theory of Machines      |
| General Aptitude        |

The platform shall be designed so that additional GATE disciplines can be added without modifying the scoring engine.

---

# 8. Analytics Module

The system shall generate the following analytics.

## Overall Performance

* Total Score
* Percentage
* Correct Answers
* Incorrect Answers
* Unattempted Questions
* Negative Marks

---

## Subject-wise Analysis

For every subject:

* Questions Attempted
* Questions Correct
* Questions Incorrect
* Subject Marks
* Subject Accuracy

---

## Topic-wise Analysis

For every topic:

* Questions Attempted
* Accuracy
* Marks Obtained

---

## Question Type Analysis

Performance across:

* MCQ
* MSQ
* NAT

---

## Strength Analysis

Subjects having the highest:

* Accuracy
* Score

---

## Weak Area Analysis

Subjects having

* Lowest accuracy
* Highest negative marking
* Maximum skipped questions

---

## Performance Visualizations

The dashboard shall include

* Subject-wise bar chart
* Correct vs Incorrect vs Skipped pie chart
* Question type distribution
* Subject accuracy heatmap
* Marks distribution graph

---

# 9. Data Storage

## Cached Papers

Stores

* Paper metadata
* Parsed questions
* Mark allocation
* Question types
* Correct answers
* Subject mappings

---

## Evaluation Session

Stores

* Uploaded files (temporarily)
* Score
* Analytics
* Question mapping results

Persistent user profiles shall not be maintained.

---

# 10. Technology Stack

## Frontend

* React.js
* TypeScript
* Tailwind CSS
* Chart.js or Recharts

## Backend

* FastAPI (Python)

## Database

* PostgreSQL (paper metadata and cache index)
* Redis (processing cache)
* File storage for cached paper datasets (JSON)

## Parsing

* pdfplumber
* PyMuPDF
* BeautifulSoup4
* lxml

## NLP

* Sentence Transformers (`all-MiniLM-L6-v2`) for semantic question matching when exact matching is insufficient.

---

# 11. Non-Functional Requirements

* Score calculation accuracy ≥ 99.5%
* Automatic question mapping accuracy ≥ 98%
* Cached paper loading time < 1 second
* End-to-end evaluation time < 5 seconds for cached papers
* Modular architecture supporting additional GATE disciplines
* Responsive web interface
* Robust handling of varying PDF layouts

---

# 12. Edge Cases

* Multiple one-mark/two-mark sections in a paper.
* Different layouts across GATE years.
* Scanned PDFs requiring OCR.
* Missing or corrupted uploads.
* Response sheet questions with formatting differences.
* Duplicate uploads of the same paper.
* Low-confidence semantic matches.
* MSQ questions with partially correct responses (treated as incorrect).
* NAT questions with acceptable value ranges specified in the answer key.
* Future GATE papers introducing new sections or reordered subjects.

---

# 13. Success Criteria

The platform will be considered successful if it:

* Correctly extracts and merges question paper and answer key information for supported GATE papers.
* Produces scores identical to manual evaluation using the official marking scheme.
* Automatically maps randomized response sheet questions with high accuracy.
* Generates clear and accurate subject-wise and topic-wise analytics.
* Reuses cached paper datasets to significantly reduce processing time for subsequent evaluations.
* Supports multiple GATE disciplines through configurable subject mappings without changes to the evaluation engine.

---

## Recommended Enhancement for Subject Mapping

Instead of hardcoding subject ranges in code, maintain a **configuration file for each GATE paper**, for example:

```json
{
  "paper_id": "GATE_2026_CS_SHIFT1",
  "subject_mapping": [
    { "questions": [1, 8], "subject": "Engineering Mathematics" },
    { "questions": [9, 13], "subject": "Digital Logic" },
    { "questions": [14, 18], "subject": "Computer Organization and Architecture" },
    { "questions": [19, 24], "subject": "Operating Systems" },
    { "questions": [25, 30], "subject": "Databases" }
  ]
}
```

Different GATE disciplines and even different years sometimes vary slightly in question distribution. Keeping the mapping in configuration rather than code makes the platform extensible and allows new papers to be supported simply by adding a new mapping file instead of modifying the application logic.

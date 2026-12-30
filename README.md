# DocuMind AI: Intelligent Document Retrieval and Question Answering System

<div align="center">

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat-square&logo=python&logoColor=white)
![Architecture](https://img.shields.io/badge/Architecture-RAG-7B42BC?style=flat-square)
![LlamaIndex](https://img.shields.io/badge/Framework-LlamaIndex-6C5CE7?style=flat-square)
![ChromaDB](https://img.shields.io/badge/Vector_DB-ChromaDB-2E8B57?style=flat-square)
![Streamlit](https://img.shields.io/badge/UI-Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![Status](https://img.shields.io/badge/Status-Proposed-orange?style=flat-square)

*A comparative study of document chunking strategies in Retrieval-Augmented Generation*

</div>

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Problem Statement](#2-problem-statement)
3. [Objectives](#3-objectives)
4. [System Architecture](#4-system-architecture)
5. [Process Flow](#5-process-flow)
6. [Chunking Strategies](#6-chunking-strategies)
7. [Evaluation Framework](#7-evaluation-framework)
8. [Technology Stack](#8-technology-stack)
9. [Expected Outcomes](#9-expected-outcomes)
10. [Student Information](#10-student-information)

---

## 1. Project Overview

**DocuMind AI** is a document retrieval and question-answering system that simplifies access to information in large PDF documents using **Retrieval-Augmented Generation (RAG)**.

Users upload a document, ask a question and receive an answer based on its content. The project also compares five chunking strategies to measure how each affects retrieval performance and answer quality.

## 2. Problem Statement

Textbooks, research papers, university circulars, reports and legal documents hold extensive information, and finding a specific detail manually is slow. Keyword search often misses the meaning of a question. The way a document is divided into **chunks** also affects which information is retrieved.

> **Research question:** Which chunking strategy gives the best retrieval performance and answer quality for different document types?

## 3. Objectives

- Build an interactive system for question answering over PDF documents.
- Implement five chunking strategies within one common pipeline.
- Keep the embedding model, retriever and answer generator fixed for a controlled comparison.
- Evaluate and visualise the results for each document type.

## 4. System Architecture

```mermaid
flowchart TB
    U([User])
    subgraph UI["Presentation Layer"]
        S[Streamlit Interface]
    end
    subgraph APP["Application Layer"]
        E[PyMuPDF Text Extraction]
        C[Chunking Module]
        M[Sentence Transformers Embedding]
        R[Retriever]
        G[Answer Generator]
    end
    subgraph DATA["Data Layer"]
        V[(ChromaDB Vector Store)]
    end

    U <--> S
    S -->|PDF| E --> C --> M --> V
    S -->|Question| M
    V --> R --> G --> S
```

## 5. Process Flow

### Flowchart Symbols

```mermaid
flowchart LR
    A([Start or End]) ~~~ B[/Input or Output/] ~~~ C[Process] ~~~ D{Decision} ~~~ F[(Data Store)]
```

### 5.1 Document Ingestion

```mermaid
flowchart TD
    A([Start]) --> B[/Upload PDF/]
    B --> C[Extract text with PyMuPDF]
    C --> D{Text found?}
    D -->|No| X[/Show error message/]
    X --> Z([End])
    D -->|Yes| E[/Select chunking strategy/]
    E --> F[Split text into chunks]
    F --> G[Generate embeddings]
    G --> H[(Store in ChromaDB)]
    H --> Z
```

### 5.2 Question Answering

```mermaid
flowchart TD
    A([Start]) --> B[/Enter question/]
    B --> C[Embed the question]
    C --> D[Search for similar chunks]
    V[(ChromaDB)] --> D
    D --> E{Relevant context found?}
    E -->|No| F[/Report that no answer was found/]
    E -->|Yes| G[Generate answer from context]
    G --> H[/Display answer and sources/]
    F --> Z([End])
    H --> Z
```

## 6. Chunking Strategies

| No. | Strategy | Method | Expected Strength |
|:---:|:---|:---|:---|
| 1 | **Fixed-Size** | Splits by a set number of tokens or characters | Simple baseline |
| 2 | **Sentence-Based** | Splits at sentence boundaries | Keeps sentences complete |
| 3 | **Recursive** | Applies hierarchical splitting rules | Preserves logical structure |
| 4 | **Semantic** | Groups neighbouring text with similar meaning | Keeps topics together |
| 5 | **Layout-Aware** | Uses headings, tables and clauses | Suits structured documents |

## 7. Evaluation Framework

```mermaid
flowchart LR
    A[/Documents and test questions/] --> B[Apply each chunking strategy]
    B --> C[Run the same retriever and generator]
    C --> D[Calculate metrics]
    D --> E[(Results)]
    E --> F[/Plotly comparison charts/]
```

| Category | Metric | What It Measures |
|:---|:---|:---|
| Retrieval | Hit Rate@k | Whether a correct passage appears in the top *k* results |
| Retrieval | Mean Reciprocal Rank | How high the first correct passage is ranked |
| Answer quality | Faithfulness (RAGAS) | Whether the answer is supported by the retrieved text |
| Answer quality | Answer Relevancy (RAGAS) | Whether the answer addresses the question |
| Efficiency | Processing time | Time taken to index and to answer |

## 8. Technology Stack

| Layer | Technology | Purpose |
|:---|:---|:---|
| Language | Python 3.10+ | Core development |
| Interface | Streamlit | User interaction |
| Pipeline | LlamaIndex | RAG pipeline and document processing |
| Extraction | PyMuPDF | PDF text extraction |
| Embeddings | Sentence Transformers | Semantic embeddings |
| Storage | ChromaDB | Vector storage and similarity search |
| Evaluation | RAGAS | RAG evaluation |
| Visualisation | Plotly | Result charts |

## 9. Expected Outcomes

- Question answering over uploaded PDF documents, with sources shown.
- A controlled comparison of five chunking strategies.
- Visual reports of retrieval performance and answer quality.
- Recommendations on suitable strategies for different document types.

## 10. Student Information

| Field | Details |
|:---|:---|
| **Student Name** | Ritesh Jadhav |
| **PRN** | 2124UDSM1022 |
| **Department** | Artificial Intelligence and Data Science |
| **Project Category** | Mini Project |
| **University** | Sanjivani University |

---

<div align="center">

**DocuMind AI: From Documents to Knowledge**

</div>

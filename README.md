# 🧠 DocuMind AI
### 🚀 Intelligent Document Retrieval & Context-Aware Question Answering System

<p align="center">
  <img src="https://img.shields.io/badge/PROJECT-AI%20%26%20DATA%20SCIENCE-6C5CE7?style=for-the-badge" />
  <img src="https://img.shields.io/badge/DOMAIN-GENERATIVE%20AI-009688?style=for-the-badge" />
  <img src="https://img.shields.io/badge/ARCHITECTURE-RAG-8E44AD?style=for-the-badge" />
</p>

<p align="center">
  <i>Transforming complex documents into accessible knowledge through intelligent information retrieval and AI-powered question answering.</i>
</p>

---

## 📌 01. PROJECT OVERVIEW

**DocuMind AI** is an intelligent document retrieval and question-answering system designed to simplify the way users interact with large PDF documents.

The system leverages **Retrieval-Augmented Generation (RAG)** to retrieve relevant information from uploaded documents and generate context-aware answers.

A key focus of this project is to investigate and compare different document chunking strategies to understand how document segmentation influences retrieval performance and answer quality.

---

## ⚠️ 02. PROBLEM STATEMENT

Large documents such as academic textbooks, research papers, university circulars, reports, and legal documents contain extensive information. Finding specific details manually can be time-consuming and inefficient.

Traditional keyword-based search methods often struggle to understand the context and meaning behind user queries. Furthermore, dividing documents into inappropriate sections, known as *chunks*, can result in incomplete information retrieval and inaccurate AI-generated responses.

**The primary challenge** is to identify an effective document segmentation strategy that improves information retrieval and maintains the accuracy and relevance of generated answers across different document types.

---

## 🛠️ 03. TECHNICAL STACK

| Technology | Application / Purpose |
|:---|:---|
| 🐍 **Python** | Core development and processing |
| 🎨 **Streamlit** | Interactive application interface |
| 🧩 **LlamaIndex** | RAG pipeline and document indexing |
| 📄 **PyMuPDF** | PDF text extraction |
| 🔢 **Sentence Transformers** | Semantic embedding generation |
| 🗄️ **ChromaDB** | Vector storage and similarity search |
| 📊 **RAGAS** | RAG evaluation and quality assessment |
| 📈 **Plotly** | Performance visualisation |

---

## 💡 04. PROPOSED SOLUTION

To address the identified problem, we propose **DocuMind AI**, a RAG-based document intelligence system that enables users to upload PDF documents and retrieve relevant answers through natural-language questions.

The proposed system will implement and evaluate multiple document chunking strategies while keeping the embedding model, retriever, and answer-generation components consistent for a controlled comparison.

### ⚙️ Implementation Workflow

**① Document Ingestion**
- Upload PDF documents.
- Extract text and document structure using PyMuPDF.

**② Document Segmentation**
- Apply different chunking strategies to the extracted content.

**③ Embedding Generation**
- Convert document chunks into numerical vector representations using Sentence Transformers.

**④ Vector Indexing**
- Store and organise embeddings using ChromaDB.

**⑤ Intelligent Retrieval**
- Retrieve relevant document chunks based on the semantic meaning of user queries.

**⑥ AI-Powered Answer Generation**
- Generate context-aware responses using the RAG pipeline.

**⑦ Performance Evaluation**
- Compare retrieval quality and answer accuracy across different chunking strategies using RAGAS and visual analytics.

### 🔬 Chunking Strategies Under Evaluation

| No. | Technique | Description |
|:---:|:---|:---|
| 01 | Fixed-Size Chunking | Divides text into predefined sizes |
| 02 | Sentence-Based Chunking | Splits content according to sentence boundaries |
| 03 | Recursive Chunking | Uses hierarchical splitting rules |
| 04 | Semantic Chunking | Groups text according to semantic similarity |
| 05 | Layout-Aware Chunking | Preserves headings, tables, and document structure |

---

## 🎯 05. EXPECTED OUTCOMES

- 📄 Intelligent question answering from uploaded PDF documents.
- 🔍 Context-aware information retrieval.
- 🧪 Controlled comparison of multiple chunking strategies.
- 📊 Quantitative evaluation of retrieval and answer quality.
- 📈 Visual representation of experimental results.
- 🏆 Identification of effective chunking strategies for different document types.

---

## 👨‍🎓 06. STUDENT DETAILS

| Academic Information | Details |
|:---|:---|
| 👤 **Student Name** | Ritesh Jadhav |
| 🆔 **PRN Number** | 2124UDSM1022 |
| 🎓 **Department** | Artificial Intelligence & Data Science |
| 📚 **Project Category** | Mini Project |
| 🏛️ **University** | Sanjivani University |

---

<p align="center">
  <b>🧠 DocuMind AI</b><br/>
  <i>From Documents to Knowledge — Powered by Artificial Intelligence.</i>
</p>*

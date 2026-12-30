# 🧠 DocuMind AI

<div align="center">

### Intelligent Document Retrieval & Question Answering System

<img src="https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white" />
<img src="https://img.shields.io/badge/RAG-Architecture-7B42BC?style=for-the-badge" />
<img src="https://img.shields.io/badge/LlamaIndex-Document_Processing-6C5CE7?style=for-the-badge" />
<img src="https://img.shields.io/badge/ChromaDB-Vector_Database-2E8B57?style=for-the-badge" />
<br/>
<img src="https://img.shields.io/badge/NLP-Semantic_Search-009688?style=for-the-badge" />
<img src="https://img.shields.io/badge/Streamlit-User_Interface-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" />

<br/>

*Transforming complex documents into accessible knowledge through intelligent retrieval, semantic understanding, and AI-powered question answering.*

</div>

---

## 📖 01. Project Overview

**DocuMind AI** is an intelligent document retrieval and question-answering system designed to simplify information access from large PDF documents using **Retrieval-Augmented Generation (RAG)**.

The project focuses on implementing and comparing different document chunking strategies to analyse their impact on information retrieval performance and AI-generated answer quality.

The system aims to provide users with an interactive way to upload documents, ask questions, and obtain relevant answers based on document content.

---

## ⚠️ 02. Problem Statement

Large documents such as academic textbooks, research papers, university circulars, reports, and legal documents contain extensive information. Finding specific details manually is time-consuming and inefficient.

Traditional keyword-based search methods often struggle to understand the context and meaning of user queries. Furthermore, the way a document is divided into smaller sections, known as **chunks**, can directly influence the relevance and accuracy of retrieved information.

The main challenge is to identify an effective document segmentation strategy that improves retrieval performance and answer quality across different document types.

---

## 🛠️ 03. Technology Stack

| Technology | Purpose |
|:---|:---|
| 🐍 **Python** | Core programming language |
| 🎨 **Streamlit** | Interactive user interface |
| 🧩 **LlamaIndex** | RAG pipeline and document processing |
| 📄 **PyMuPDF** | PDF text extraction |
| 🔢 **Sentence Transformers** | Semantic embedding generation |
| 🗄️ **ChromaDB** | Vector storage and similarity search |
| 📊 **RAGAS** | RAG performance evaluation |
| 📈 **Plotly** | Data visualisation |

---

## 💡 04. Proposed Solution

We propose to develop **DocuMind AI**, a RAG-based document intelligence system that enables users to upload PDF documents and ask questions about their content.

The system will extract document text, apply different chunking techniques, generate semantic embeddings, and retrieve relevant information to produce context-aware answers.

Different chunking methods will be tested while keeping the embedding model, retriever, and answer-generation components fixed to ensure a controlled comparison.

### ⚙️ Working Methodology

| Step | Process | Description |
|:---:|:---|:---|
| 01 | 📂 Document Upload | Upload PDF documents into the system. |
| 02 | 📄 Text Extraction | Extract text using PyMuPDF. |
| 03 | ✂️ Document Chunking | Divide text using different segmentation strategies. |
| 04 | 🔢 Embedding Generation | Convert text chunks into numerical embeddings. |
| 05 | 🗄️ Vector Storage | Store embeddings using ChromaDB. |
| 06 | 🔍 Information Retrieval | Retrieve relevant chunks based on user queries. |
| 07 | 🤖 Answer Generation | Generate context-based answers through RAG. |
| 08 | 📊 Performance Evaluation | Compare retrieval and answer quality. |

### 🔬 Chunking Techniques

The following five document segmentation techniques will be implemented and evaluated:

**① Fixed-Size Chunking**

Divides document text into predefined sections based on a fixed number of tokens or characters.

**② Sentence-Based Chunking**

Divides document content according to sentence boundaries to preserve sentence-level meaning.

**③ Recursive Chunking**

Uses hierarchical splitting rules to divide documents into smaller sections while maintaining logical structure.

**④ Semantic Chunking**

Groups text according to semantic meaning and similarity between neighbouring content.

**⑤ Layout-Aware Chunking**

Considers document structure, including headings, tables, and clauses, while creating chunks.

---

## 🎯 05. Expected Outcomes

- 📄 Intelligent question answering from uploaded PDF documents.
- 🔍 Context-aware information retrieval.
- 🧪 Comparative analysis of different chunking techniques.
- 📊 Evaluation of retrieval performance and answer quality.
- 📈 Visual comparison of experimental results.
- 🏆 Identification of effective chunking strategies for different document types.

---

## 👨‍🎓 06. Student Information

<div align="center">

| Academic Details | Information |
|:---|:---|
| 👤 **Student Name** | Ritesh Jadhav |
| 🆔 **PRN Number** | 2124UDSM1022 |
| 🎓 **Department** | Artificial Intelligence & Data Science |
| 📚 **Project Category** | Mini Project |
| 🏛️ **University** | Sanjivani University |

</div>

---

<div align="center">

### 🧠 DocuMind AI

**From Documents to Knowledge — Powered by Artificial Intelligence.**

*Mini Project | Artificial Intelligence & Data Science*

</div>




## Project Title
**DocuMind AI – Intelligent Document Retrieval and Question Answering System**

## 1. Problem Statement

Large documents such as textbooks, university circulars, reports and legal documents contain a lot of information, making it difficult for users to find specific details quickly. Traditional document searching methods are time-consuming and may not provide accurate answers.

The way a document is divided into smaller sections, known as chunks, can affect the quality of information retrieval and AI-generated answers.

This project aims to develop an AI-powered document question-answering system and compare different document chunking techniques to identify which method provides better retrieval performance and answer quality.

## 2. Technical Stack

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Streamlit | User interface development |
| LlamaIndex | RAG pipeline and document processing |
| PyMuPDF | PDF text extraction |
| Sentence Transformers | Text embeddings |
| ChromaDB | Vector database and information retrieval |
| RAGAS | Performance evaluation |
| Plotly | Data visualisation |

## 3. Proposed Solution

We propose to develop **DocuMind AI**, an intelligent document question-answering system using Retrieval-Augmented Generation (RAG).

Users will be able to upload PDF documents and ask questions related to their content. The system will extract the document text and divide it into smaller chunks using different techniques, such as fixed-size, sentence-based, recursive, semantic and layout-aware chunking.

These chunks will be converted into numerical embeddings using Sentence Transformers and stored in ChromaDB. When a user asks a question, the system will retrieve the most relevant information and generate an answer based on the document content.

Finally, different chunking techniques will be evaluated and compared to identify which method provides better retrieval quality and answer accuracy.

---

## STUDENT DETAILS

**Name:** Ritesh Jadhav

**PRN:** 2124UDSM1022

**Department:** Artificial Intelligence and Data Science

**Project Type:** Mini Project

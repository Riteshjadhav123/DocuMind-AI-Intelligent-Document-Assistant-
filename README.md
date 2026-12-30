# 🚀 MINI PROJECT PROPOSAL

# 🧠 DocuMind AI
### Intelligent Document Retrieval & Question Answering System

---

## 📌 1. Problem Statement

Large documents such as textbooks, university circulars, research papers, reports, and legal documents contain a huge amount of information. Finding specific information from these documents manually is time-consuming and difficult.

Traditional search methods often fail to understand the context of a user's question. Additionally, the way documents are divided into smaller sections, known as **chunks**, can affect the accuracy of information retrieval and AI-generated answers.

🎯 **Objective:** To develop an AI-powered document question-answering system that compares different document chunking techniques and identifies which technique provides better retrieval performance and answer quality.

---

## 🛠️ 2. Technical Stack

| 🔧 Technology | 💡 Purpose |
|---|---|
| 🐍 Python | Core programming language |
| 🎨 Streamlit | Interactive user interface |
| 🧩 LlamaIndex | RAG pipeline and document processing |
| 📄 PyMuPDF | PDF text extraction |
| 🔢 Sentence Transformers | Text embedding generation |
| 🗄️ ChromaDB | Vector storage and information retrieval |
| 📊 RAGAS | RAG performance evaluation |
| 📈 Plotly | Graphs and data visualisation |

---

## 💡 3. Proposed Solution

We propose to develop **DocuMind AI**, an intelligent document question-answering system using **Retrieval-Augmented Generation (RAG)**.

⚙️ **Working Process:**

1. 📂 **Document Upload:** Users upload PDF documents such as textbooks, reports, and university circulars.
2. 📄 **Text Extraction:** Extract document content using PyMuPDF.
3. ✂️ **Document Chunking:** Divide the extracted text using different chunking techniques:
   - Fixed-Size Chunking
   - Sentence-Based Chunking
   - Recursive Chunking
   - Semantic Chunking
   - Layout-Aware Chunking
4. 🔢 **Embedding Generation:** Convert text chunks into numerical vectors using Sentence Transformers.
5. 🗄️ **Vector Storage:** Store the generated embeddings in ChromaDB.
6. 🔍 **Information Retrieval:** Retrieve the most relevant document chunks based on the user's question.
7. 🤖 **Answer Generation:** Generate context-based answers using the RAG pipeline.
8. 📊 **Performance Comparison:** Compare different chunking techniques based on retrieval quality and answer accuracy.

🎯 **Expected Outcome:**

- Faster information retrieval from PDF documents.
- Intelligent question answering based on document content.
- Performance comparison of different chunking techniques.
- Identification of the most effective chunking strategy for different document types.

---

## 👨‍🎓 STUDENT DETAILS

| 📌 Field | Details |
|---|---|
| 👤 **Student Name** | Ritesh Jadhav |
| 🆔 **PRN Number** | 2124UDSM1022 |
| 🎓 **Department** | Artificial Intelligence and Data Science |
| 📚 **Project Category** | Mini Project |

---

### ✨ DocuMind AI
*Making document understanding smarter with Artificial Intelligence.*

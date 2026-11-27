# RAG PROJECT

## 1. Project Overview

This project is based on Retrieval-Augmented Generation (RAG), a technique that combines document retrieval with Large Language Models (LLMs) to generate accurate and context-aware responses.

The system allows users to upload PDF documents, extract their content, retrieve relevant information, and generate answers based on the provided documents.

## 2. Project Objectives

- To develop a document-based question-answering system.
- To extract text from PDF documents.
- To retrieve relevant information from uploaded documents.
- To generate meaningful responses using AI.
- To reduce manual searching through large documents.

## 3. Technologies Used

- Python – Primary programming language.
- LangChain – Framework for building RAG applications.
- Vector Database – For storing and retrieving document embeddings.
- Embedding Models – For converting text into numerical vectors.
- Large Language Models (LLMs) – For generating responses.
- VS Code – Development environment.

## 4. Project Structure

```text
RAG Project/
│
├── .env
├── .venv/
├── main.py
├── requirement.txt
├── README.md
│
└── documents/
    └── PDF files
```

## 5. Installation and Setup

**Step 1: Install Python**

Install Python 3.12 or a compatible version.

**Step 2: Create Virtual Environment**

```bash
py -3.12 -m venv .venv
```

**Step 3: Activate Virtual Environment**

```powershell
.\.venv\Scripts\Activate.ps1
```

**Step 4: Install Dependencies**

```bash
python -m pip install --upgrade pip
python -m pip install -r requirement.txt
```

**Step

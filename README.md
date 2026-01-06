# 📚 Conversational Retrieval-Augmented Generation (RAG) System

## 🚀 Project Overview
This project builds a **Conversational Retrieval-Augmented Generation (RAG)** system on top of an **Employee Agreement PDF**.  
The system allows users to ask natural language questions about the agreement (policies, clauses, benefits, restrictions, etc.) and receive **accurate, context-aware answers** grounded in the document.

The application combines **document retrieval**, **LLM-based generation**, and **conversation memory** to support **multi-turn, chat-like interactions**.

---

## 🧠 Problem Statement
Employee agreements are typically long and complex, making it difficult for employees to quickly find answers to specific questions.

### Challenges:
- Manual search is time-consuming
- Important clauses are easy to miss
- Follow-up questions lose context

### Solution:
A **Conversational RAG system** that retrieves relevant sections from the agreement and answers user queries with full conversational context.

---

## 🏗️ System Architecture
1. **Document Ingestion**
   - Load and preprocess documents
   - Split text into smaller chunks

2. **Embedding Generation**
   - Convert text chunks into vector embeddings

3. **Vector Store & Retrieval**
   - Store embeddings in a vector database
   - Retrieve top-k relevant chunks using semantic search

4. **Conversation Memory**
   - Stores user queries and LLM responses
   - Injects chat history into subsequent prompts

5. **Response Generation**
   - Combines retrieved context, memory, and user query
   - Generates grounded, context-aware answers

---

## 🧠 Memory Implementation
- Implemented using **LangChain Conversation Memory**
- Supports multi-turn dialogue
- Easily extendable to:
  - `ConversationBufferMemory`
  - `ConversationWindowMemory`
  - `ConversationSummaryMemory`

Example:
> User: What is RAG?  
> User: How does it reduce hallucinations?

The second question is answered with awareness of the first.

---

## 🛠️ Tech Stack
- **Language:** Python  
- **LLM:** Google Gemini/ Groq/ HuggingFace  
- **Framework:** LangChain  
- **Embeddings:** HuggingFaceEmbeddings (Sentence Transformers)  
- **Vector Database:** FAISS / Chroma  
- **Memory:** LangChain Conversation Memory  
- **Environment:** Google Colab / Jupyter Notebook  

---


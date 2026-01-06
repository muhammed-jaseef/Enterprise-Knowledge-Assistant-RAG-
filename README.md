# 📚 Conversational Retrieval-Augmented Generation (RAG) System

## 🚀 Project Overview
This project implements a **Conversational Retrieval-Augmented Generation (RAG)** system enhanced with **conversation memory**.  
The application retrieves relevant documents from a knowledge base and combines them with past conversation context to generate **accurate, coherent, and context-aware responses** using a Large Language Model (LLM).

---

## 🧠 Why RAG with Memory?
While traditional LLMs rely solely on their internal knowledge, **RAG grounds responses in external data**, and **memory enables multi-turn conversations**.

### Without Memory
- Each query is handled independently
- Follow-up questions lose context

### With Memory
- Maintains conversation history
- Enables contextual follow-up queries
- Provides a chat-like user experience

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
- **LLM:** OpenAI / HuggingFace  
- **Framework:** LangChain  
- **Embeddings:** OpenAI / Sentence Transformers  
- **Vector Database:** FAISS / Chroma  
- **Memory:** LangChain Conversation Memory  
- **Environment:** Google Colab / Jupyter Notebook  

---

## 📂 Project Structure

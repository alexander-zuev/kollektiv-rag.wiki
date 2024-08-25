# 📚 RAG over Docs V0.1 Project Goals & Setup

## 🎯 Project Overview

This project aims to create an accurate, cost-efficient Retrieval-Augmented Generation (RAG) system to improve the quality of responses when working with fresh or recent documentation of libraries. The goal is to significantly reduce hallucination and inaccurate responses from Large Language Models (LLMs) when dealing with up-to-date information.

## 🔍 Problem Statement

When working with LLMs, recent library documentation might not be part of the model's training data set. This can lead to:

- 🤖💭 LLM hallucinating answers
- ⏳ LLM providing inaccurate or outdated information

While this doesn't completely break the usefulness of LLMs, it can hinder the successful completion of a user's request.

## 💡 Solution Hypothesis

We propose setting up an LLM chatbot that can:

1. 🔗 Access and parse text data (documentation) per user's request
2. 🔢 Process the data and build a vector database
3. 🔎 Set up simple search & retrieval
4. 🧠 Augment LLM answers using retrieved documents

## 🛠 Scope

### ✅ In Scope

- 🔥 Use FireCrawl to extract documentation of libraries
- 🤖 LLM model: Claude 3 Sonnet (claude-3-sonnet-20240320)
- 🏗 Development of a RAG system:
  - 🧩 Chunking: Custom parser based on markdown structure
  - 🔡 Embedding: OpenAI's text-embedding-3-small
  - 🗄 Vector Database and Indexing: Chroma DB
  - 💾 Storage: Chroma DB
  - 🔍 Search: Chroma DB's built-in similarity search
- 🔄 Query processing using the tools above
- 💻 UI interface: terminal
- 🗨 Handling multi-turn conversations (basic implementation)
- 💰 Basic costs calculation

### ❌ Out of Scope

- 📄 Documentation: only text for now and only in English
- 🗃 RAG over multiple DBs (implementation will only allow chat with a single documentation)
- 🔄 Automatic update of the database
- 🔗 Ability for users to select or provide the URL of the library

## 🏛 Technical Architecture

1. 📥 Document Ingestion Layer
2. 🗄 Vector Database
3. 🔍 Query Processing Engine
4. 🧠 LLM Integration Layer
5. 💻 User Interface (Terminal)

### 🔑 Key Components

#### 📥 Document Ingestion Layer

- Purpose: Fetch, parse, and process library documentation
- Chunking strategy: Custom parser based on markdown structure
- Embedding: OpenAI's text-embedding-3-small

#### 🗄 Vector Database

- Purpose: Store and retrieve document chunks and their embeddings
- Technology: Chroma DB

#### 🧠 LLM Integration Layer

- Purpose: Integrate retrieved information with LLM to generate responses
- Model: Claude 3 Sonnet (claude-3-sonnet-20240320)

#### 💻 User Interface

- Simple terminal-based interface

## 🧪 Testing and Evaluation

- Develop a golden set of 15 questions & answers for each of the following libraries:
  - 🔧 Supabase documentation (recent features)
  - 🤖 Python telegram bot (recent features)
  - 🔥 FireCrawl documentation
- Evaluate based on relevance and accuracy metrics

## 🚀 Next Steps

- 🏗 Implement the core RAG system
- 🧪 Develop the testing framework
- 📊 Conduct initial evaluations and iterate on the system
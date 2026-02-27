# n8n RAG Agent Workflow

## Overview

This n8n workflow implements a **Retrieval-Augmented Generation (RAG) agent** that answers user questions via Telegram. It automatically ingests documents from Google Drive into a Pinecone vector database and uses that knowledge to respond intelligently to user queries.

---

## Architecture

The workflow consists of two parallel pipelines:

### 1. Document Ingestion Pipeline (Left side)
Automatically processes new documents uploaded to a Google Drive folder and stores them in a vector database.

### 2. Query & Response Pipeline (Right side)
Listens for incoming Telegram messages, retrieves relevant context from the vector store, and sends back AI-generated answers.

---

## Nodes & Components

### Document Ingestion Pipeline

| Node | Type | Purpose |
|------|------|---------|
| **Google Drive Trigger** | Trigger | Polls every minute for newly created files in the `RAG_Agent` folder |
| **Download File** | Action | Downloads the detected file as binary data |
| **Pinecone Vector Store** | Vector Store | Inserts document chunks into the `agentic-rag-n8n` Pinecone index, namespaced by timestamp (`company_documents_YYYYMMDD-HHmm`) |
| **Embeddings OpenAI** | Sub-node | Converts text chunks to embeddings using OpenAI |
| **Default Data Loader** | Sub-node | Loads binary file content for processing |
| **Character Text Splitter** | Sub-node | Splits documents into overlapping chunks (100-character overlap) |

### Query & Response Pipeline

| Node | Type | Purpose |
|------|------|---------|
| **Telegram Trigger** | Trigger | Listens for incoming Telegram messages |
| **AI Agent** | Agent | Orchestrates RAG retrieval and LLM response generation |
| **OpenAI Chat Model** | LLM | Powers the AI Agent (GPT-5-nano) |
| **Simple Memory** | Memory | Maintains per-chat conversation history (keyed by Telegram chat ID) |
| **Basic RAG** | Tool | Retrieves relevant context from Pinecone based on user query |
| **Pinecone Vector Store1** | Vector Store | Queries the `agentic-rag-n8n` index (namespace: `company_documents_20260226-1707`) |
| **Embeddings OpenAI1** | Sub-node | Converts user query to embeddings for similarity search |
| **OpenAI Chat Model1** | LLM | Powers the Basic RAG tool (GPT-5-nano) |
| **Send a text message** | Action | Sends the AI-generated response back to the Telegram chat |

---

## How It Works

### Document Ingestion
1. A file is uploaded to the monitored Google Drive folder (`RAG_Agent`)
2. The workflow detects the new file and downloads it
3. The file is split into overlapping text chunks and converted to vector embeddings via OpenAI
4. Embeddings are stored in Pinecone under a timestamped namespace

### Query Handling
1. A user sends a message to the Telegram bot
2. The AI Agent receives the message and calls the **Basic RAG** tool
3. The RAG tool queries Pinecone to find the most relevant document chunks
4. If relevant context is found, the agent answers using that data; otherwise, it falls back to the LLM's general knowledge
5. The response is sent back to the user via Telegram

---

## Configuration & Credentials

| Credential | Used By |
|-----------|---------|
| `Telegram_bot` | Telegram Trigger, Send a text message |
| `OpenAi account` | OpenAI Chat Model, Embeddings OpenAI (both instances) |
| `PineconeApi account` | Pinecone Vector Store (both instances) |
| `Google Drive account` | Google Drive Trigger, Download File |

---

## Setup Instructions

1. **Telegram Bot**: Create a bot via [@BotFather](https://t.me/BotFather) and add the API token to the `Telegram_bot` credential.
2. **OpenAI**: Add your OpenAI API key to the `OpenAi account` credential.
3. **Pinecone**: Create an index named `agentic-rag-n8n` in your Pinecone project and connect the `PineconeApi account` credential.
4. **Google Drive**: Authenticate the `Google Drive account` credential and create or point the trigger to your target folder.
5. **Update the RAG namespace**: In the **Pinecone Vector Store1** node (query side), update the `pineconeNamespace` option to match the namespace where your documents are stored, or make it dynamic to query across all namespaces.
6. **Activate the workflow** in n8n.

---

## Notes & Limitations

- **Namespace mismatch**: The ingestion pipeline creates a new namespace per upload (timestamped), but the query pipeline has a hardcoded namespace (`company_documents_20260226-1707`). You may want to make the query namespace dynamic or use a fixed shared namespace for ingestion.
- **Model**: Both LLM nodes use `gpt-5-nano`. Update these if you need a more capable or different model.
- **Workflow is currently inactive** (`"active": false`). Remember to activate it before use.
- The AI Agent falls back to general LLM knowledge if no relevant data is found in the vector store.

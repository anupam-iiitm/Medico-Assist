---
title: Medico Assist
emoji: 🩺
colorFrom: blue
colorTo: green
sdk: docker
app_port: 8000
pinned: false
---

<div align="center">
 
<h1 align="center"><strong>Madico Assist</strong></h1>
<h6 align="center">An Advanced Multi-Agent AI System for Medical Diagnostics and Support</h6>

![Python - Version](https://img.shields.io/badge/Python-3.11+-blue?style=flat-square&logo=python)
![FastAPI - Version](https://img.shields.io/badge/FastAPI-Framework-teal?style=flat-square&logo=fastapi)
![LangGraph - Version](https://img.shields.io/badge/LangGraph-Multi--Agent-green?style=flat-square)
![Qdrant - Version](https://img.shields.io/badge/Qdrant-Vector--DB-red?style=flat-square)
![Docling - Version](https://img.shields.io/badge/Docling-Parser-orange?style=flat-square)

</div>

----

## 📋 Table of Contents
- [About the Project](#about-the-project)
- [System Architecture](#system-architecture)
- [Core Capabilities](#core-capabilities)
- [Technology Stack](#technology-stack)
- [Getting Started](#getting-started)
  - [Docker Installation](#docker-installation)
  - [Local Installation](#local-installation)
- [Usage Guide](#usage-guide)
- [License](#license)

----

## 📌 About the Project

The **Madico Assist** is a cutting-edge chatbot engineered to provide comprehensive support for medical diagnostics, literature research, and patient interaction.

By leveraging a robust **multi-agent architecture**, this system seamlessly orchestrates:
- **Large Language Models (LLMs)** for complex clinical reasoning.
- **Computer Vision** algorithms for analyzing medical imagery.
- **Retrieval-Augmented Generation (RAG)** utilizing high-performance vector databases.
- **Real-Time Web Search** for the latest medical research and publications.
- **Expert Validation** loops ensuring human oversight of critical AI inferences.

This solution serves as a robust foundation for building scalable, production-ready AI applications in the healthcare domain, implementing advanced concepts such as hybrid retrieval, semantic chunking, and dynamic agent handoffs.

---

## 🛡️ System Architecture

*(A visual representation of the architecture can be placed here in the future)*

The system routes user queries through a specialized supervisor agent which delegates tasks to domain-specific sub-agents (e.g., Vision Agent, Research Agent, Medical Reasoning Agent) based on calculated confidence scores, ensuring accurate and hallucination-free responses.

---

## ✨ Core Capabilities

- **Orchestrated Agentic Workflow**: Specialized AI agents operating collaboratively to tackle diverse medical tasks.
- **State-of-the-Art RAG System**:
  - Deep PDF document parsing (extracting text, tables, and images).
  - Semantic chunking respecting document boundaries.
  - Hybrid search (BM25 sparse + dense vector embeddings) backed by Qdrant.
  - Cross-Encoder reranking for pinpoint accuracy.
  - Transparent sourcing with direct links to referenced documents.
- **Advanced Image Analysis**:
  - Brain Tumor Detection
  - Chest X-ray Classification
  - Skin Lesion Diagnostics
- **Dynamic Research Integration**: Autonomous retrieval of up-to-date clinical trials and medical papers from the web.
- **Voice-Enabled Interface**: Full support for Speech-to-Text and Text-to-Speech modalities.
- **Safety & Guardrails**: Built-in verification mechanisms to filter unsafe or biased medical advice.

---

## 🛠️ Technology Stack

| Domain | Tools & Frameworks |
|-----------|-------------|
| **Backend API** | FastAPI |
| **Agent Orchestration** | LangGraph, LangChain |
| **Data Parsing** | Docling |
| **Vector Storage** | Qdrant |
| **Vision Models** | PyTorch (Object Detection, Classification, Segmentation) |
| **Audio Processing**| External TTS/STT APIs |
| **Frontend UI** | HTML5, CSS3, Vanilla JavaScript |
| **Infrastructure** | Docker |

---

## 🚀 Getting Started

You can deploy the application using Docker (recommended) or directly on your local machine.

### Prerequisites:
- Python 3.11+ (if running locally)
- Docker (if using containerization)
- Relevant API Keys for LLM, Embeddings, Search, and Audio services.

### 1️⃣ Environment Configuration
Create a `.env` file in the root of the project with the following parameters:

```env
# LLM Settings
deployment_name= 
model_name=gpt-4o
azure_endpoint=
openai_api_key=
openai_api_version=

# Embeddings Settings
embedding_deployment_name=
embedding_model_name=text-embedding-ada-002
embedding_azure_endpoint=
embedding_openai_api_key=
embedding_openai_api_version=

# Additional APIs
ELEVEN_LABS_API_KEY=
TAVILY_API_KEY=
HUGGINGFACE_TOKEN=

# Vector Database (Optional if using local Qdrant)
QDRANT_URL=
QDRANT_API_KEY=
```

---

### 📌 Option A: Docker Installation

**1. Build the Image**
```bash
docker build -t madico-assist .
```

**2. Run the Container**
```bash
docker run -d --name madico-assist -p 8000:8000 --env-file .env madico-assist
```
The application will now be accessible at `http://localhost:8000`.

**3. Ingesting Documents (Vector DB)**
To populate the knowledge base from a PDF:
```bash
docker exec madico-assist python ingest_rag_data.py --file ./data/raw/sample_document.pdf
```

---

### 📌 Option B: Local Installation

**1. Set Up Virtual Environment**
```bash
python -m venv venv
source venv/bin/activate  # Linux/Mac
venv\Scripts\activate     # Windows
```

**2. Install Dependencies**
*Note: Ensure `ffmpeg` is installed on your system for audio processing.*
```bash
pip install -r requirements.txt
```

**3. Launch the Server**
```bash
python app.py
```
Access the UI via `http://localhost:8000`.

**4. Data Ingestion**
```bash
python ingest_rag_data.py --dir ./data/raw
```

---

## 🧠 Usage Guide

- **First Launch**: The initial run may take a few minutes as required machine learning models (e.g., Cross-Encoders, Vision models) are downloaded and cached locally.
- **Diagnostic Testing**: Upload sample scans from the `/sample_images` directory to test the computer vision capabilities.
- **Knowledge Retrieval**: Ask complex medical questions to test the RAG engine against your ingested documents.

---

## ⚖️ License
This software is provided under standard open-source licensing terms. See the `LICENSE` file for more details.

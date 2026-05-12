# Graph-RAG Knowledge Retrieval System

![Banner](./assets/KG_banner.png)

> A scalable Knowledge Graph–based Retrieval-Augmented Generation (Graph-RAG) framework for multi-hop reasoning, contextual retrieval, and hallucination-aware response generation using Large Language Models.

---

## Overview

This project implements a **Graph Retrieval-Augmented Generation (Graph-RAG)** pipeline that transforms unstructured text corpora into semantically connected knowledge graphs and leverages them for intelligent retrieval and grounded LLM responses.

Unlike traditional vector-only RAG systems, this framework integrates:

- Knowledge Graph Traversal
- Semantic Relationship Extraction
- Multi-Hop Context Retrieval
- LLM-Augmented Reasoning
- Hallucination & Faithfulness Evaluation

The system is designed for scalable local deployment using **Ollama**, **LangChain**, and open-source LLMs.

---

# Features

- Multi-hop graph-based retrieval
- Semantic concept extraction using LLMs
- Knowledge graph construction from raw text/PDFs
- Context-aware Retrieval-Augmented Generation
- Hallucination detection and faithfulness scoring
- Graph coverage and retrieval evaluation metrics
- Local inference using Ollama
- Interactive graph visualization
- Modular and extensible architecture

---

# System Architecture

```text
Raw Documents
      ↓
Text Chunking
      ↓
Concept & Relation Extraction
      ↓
Knowledge Graph Construction
      ↓
Graph Traversal + Retrieval
      ↓
Context Aggregation
      ↓
LLM Response Generation
      ↓
Evaluation Pipeline
```

---

# Knowledge Graph Generation Pipeline

The pipeline follows these stages:

1. Document preprocessing and chunking
2. Concept extraction using LLM prompting
3. Semantic relation extraction
4. Graph schema generation
5. Edge weighting and contextual proximity analysis
6. Multi-hop retrieval and response generation

---

# Knowledge Graph Visualization

> Add your graph visualization screenshot below

```md
![Knowledge Graph](./assets/graphedge.png)
```

---

# Sample Queries & Responses

## Example Query

```text
How does reinforcement learning improve process scheduling in Linux systems?
```

## Generated Response

> Add generated response screenshot below

```md
![Generated Response](./assets/query and response.png)
```

---

# Evaluation Framework

The project implements custom evaluation modules for measuring:

- Faithfulness
- Hallucination Rate
- Graph Coverage
- Retrieval Precision
- Context Relevance
- LLM-as-a-Judge Scoring

---

# Evaluation Results

> Add evaluation graphs/charts below

```md
![Evaluation Results](./assets/metrics.png)
```

---

# Core Technologies

| Technology | Purpose |
|------------|----------|
| LangChain | Retrieval orchestration |
| Ollama | Local LLM inference |
| Zephyr / Mistral | Semantic extraction & generation |
| NetworkX | Graph construction |
| PyVis | Graph visualization |
| Docker | Containerized deployment |
| Pandas | Graph schema processing |

---

# Project Structure

```bash
knowledge_graph/
│
├── data/
├── graph/
├── retriever/
├── evaluation/
├── embeddings/
├── models/
├── assets/
├── notebooks/
├── app/
│
├── extract_graph.ipynb
├── app.py
├── requirements.txt
├── Dockerfile
└── README.md
```

---

# Installation

## Clone Repository

```bash
git clone https://github.com/C0okiegranny221/knowledge_graph.git
cd knowledge_graph
```

---

## Install Dependencies

```bash
pip install -r requirements.txt
```

---

## Setup Ollama

Install Ollama from:

```text
https://ollama.ai
```

Run the model locally:

```bash
ollama run zephyr
```

---

## Run the Application

```bash
python app.py
```

---

# Methodology

The framework combines:

- Graph-based semantic retrieval
- Contextual proximity analysis
- Weighted edge relationships
- Multi-hop reasoning pipelines
- Retrieval-Augmented Generation (RAG)

Each graph node represents a concept extracted from text chunks, while edges represent semantic or contextual relationships between concepts.

---

# Future Improvements

- Hybrid Vector + Graph Retrieval
- Neo4j Integration
- Distributed Graph Databases
- Graph Embeddings
- Streaming LLM Responses
- Real-time Knowledge Updates
- Multi-Agent Reasoning Pipelines

---

# Results & Insights

The Graph-RAG pipeline demonstrated:

- Improved contextual grounding
- Reduced hallucination rates
- Better multi-hop reasoning
- Enhanced semantic retrieval quality
- Stronger response faithfulness compared to traditional vector-only retrieval

---

# Author

## Aryan Sahni

Computer Science Undergraduate — VIT Chennai

AI • LLM Engineering • Systems Programming • Knowledge Systems • Machine Learning

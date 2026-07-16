# Gen AI Developer — Interview & Skill Prep Notes

A structured, from-scratch study guide covering the core stack most companies expect for **Gen AI Developer** roles: LLM frameworks & orchestration, vector databases, model deployment & fine-tuning, programming & databases, and ML/DL fundamentals.

These notes were built with a deep-learning-first approach — not just "how to call an API," but *why* each tool/technique exists, what problem it solves, and how the pieces connect end-to-end in a real production system.

## Why this repo

Most GenAI tutorials teach syntax without the reasoning underneath it. This repo instead builds a **layered mental model**:

```
Python/SQL fundamentals
        ↓
ML/DL math (embeddings, attention, dot products)
        ↓
LLM orchestration (LangChain, LlamaIndex, agents)
        ↓
Vector databases & RAG at scale
        ↓
Fine-tuning & production deployment
```

Each module explicitly builds on the last — e.g., cosine similarity from Module 2 directly explains why vector databases exist in Module 4; the parameter-counting exercise in Module 2 directly explains why LoRA is a big deal in Module 5.

## Modules

| # | Module | Covers |
|---|--------|--------|
| 1 | [Programming & Databases](./Module1_Programming_and_Databases.md) | Python for GenAI (functions, dicts/JSON, async/streaming, error handling, classes, `.env`/venv), SQL fundamentals (SELECT, WHERE, JOIN) |
| 2 | [ML/DL Frameworks](./Module2_ML_DL_Frameworks.md) | NumPy, dot product → cosine similarity, embeddings, neural network basics, transformer/attention intuition, PyTorch & HuggingFace patterns |
| 3 | [LLM Frameworks & Orchestration](./Module3_LLM_Frameworks_and_Orchestration.md) | Raw API calls, LangChain prompt templates & LCEL chains, memory/session isolation, agents & tool use, LangChain vs. LlamaIndex |
| 4 | [Vector Databases](./Module4_Vector_Databases.md) | Naive vs. ANN search, HNSW, Pinecone/Weaviate/Qdrant/pgvector/Chroma/FAISS, full RAG pipelines, metadata filtering |
| 5 | [Model Deployment & Fine-tuning](./Module5_Model_Deployment_and_Fine_tuning.md) | Fine-tuning vs. RAG vs. prompting, LoRA/PEFT, quantization, serving with FastAPI/vLLM/TGI, deployment economics |

## How to use these notes

- Read modules in order — later modules assume concepts from earlier ones.
- Each file includes worked examples, code snippets, and the reasoning behind common interview questions (e.g., "LangChain vs. LlamaIndex, when would you use each?", "how would you debug a bad RAG result?").
- Use the summary checklists at the end of each module as a quick self-test before interviews.

## Topics at a glance

`Python` `SQL` `NumPy` `PyTorch` `HuggingFace Transformers` `LangChain` `LlamaIndex` `RAG` `Vector Databases` `Pinecone` `pgvector` `Chroma` `FAISS` `HNSW` `LoRA` `PEFT` `Quantization` `FastAPI` `vLLM` `Prompt Engineering` `Agents` `Embeddings`

---

*Notes compiled while preparing for Gen AI Developer roles. Feel free to fork, use, or suggest improvements via issues/PRs.*
# Qdrant Essentials - Example Codebase

This repository contains example code for learning Qdrant vector database essentials following the official [Qdrant Essentials Course](https://qdrant.tech/course/essentials).

## Course Overview

**Ship a production-ready docs search in 7 days**

Build the vector search skills that matter: hybrid retrieval, multivector reranking, quantization, distributed deployment, and multitenancy. Ship a complete documentation search engine as your final project.

### What You'll Learn

- **Qdrant data modeling:** points, payloads, and schemas
- **Embeddings, chunking,** and similarity metrics
- **Indexing and retrieval tuning** (HNSW, filters, recall/latency)
- **Hybrid search** with sparse + dense vectors and re-ranking
- **Performance optimization,** compression, and quantization
- **Scaling,** sharding/replication, and security

### Course Structure

| Day | Topics |
|-----|--------|
| **Day 0** | Qdrant Cloud Setup, Basic Vector Search |
| **Day 1** | Points, Vectors, Payloads, Distance Metrics, Text Chunking, Semantic Movie Search |
| **Day 2** | HNSW Indexing, Vector Search + Filtering, Performance Tuning |
| **Day 3** | Sparse Vectors, Inverted Indexes, Hybrid Search with Score Fusion |
| **Day 4** | Vector Quantization, Accuracy Recovery, High-Throughput Ingestion |
| **Day 5** | Multivectors (ColBERT), Universal Query API, Recommendations |
| **Day 6** | Project Architecture, Evaluation Framework (Recall@10, MRR, Latency) |
| **Day 7** (Bonus) | AI Frameworks, Data Pipelines, Ecosystem Integrations |

## Getting Started

### Prerequisites

- Intermediate Python knowledge
- Basic CLI/APIs familiarity
- Understanding of embeddings
- Qdrant Cloud account (or local Qdrant instance)

### Configuration

1. Create a `.env` file in the project root:
```bash
QDRANT_URL=https://your-cluster.qdrant.io
QDRANT_API_KEY=your-api-key-here
```

2. Get your credentials from [Qdrant Cloud](https://cloud.qdrant.io/)

### Installation

```bash
# Install dependencies using uv (recommended)
uv sync

# The project uses Python 3.13+
```

### Running the Notebooks

```bash
# Launch Jupyter Notebook
uv run jupyter notebook

# Or use Jupyter Lab for a richer interface
uv run jupyter lab
```

Then open `day0.ipynb` to begin learning.

## Project Structure

```
qdrant-essentials/
├── day0.ipynb           # Day 0: Qdrant Cloud Setup & Basic Vector Search
├── pyproject.toml       # Project dependencies with uv
├── .env                 # Qdrant credentials (not in git)
└── README.md            # This file
```

## Day 0: Qdrant Basics

The `day0.ipynb` notebook introduces the fundamentals of Qdrant vector database:

**Topics Covered:**
- Setting up Qdrant client with cloud credentials
- Understanding collections, points, vectors, and payloads
- Creating and managing collections
- Inserting vector data with metadata
- Performing similarity searches

**Key Concepts:**
- **Collection**: Named set of vectors with same dimensionality and distance metric
- **Point**: Single entry identified by unique ID, containing vector + optional payload
- **Vector**: Numerical embedding (e.g., from OpenAI, Cohere, or Sentence Transformers)
- **Payload**: JSON metadata attached to points for filtering and retrieval
- **Distance Metrics**: COSINE, EUCLID, or DOT for similarity calculation

## Current Progress

| Day | Notebook | Topic | Status |
|-----|----------|-------|--------|
| **Day 0** | `day0.ipynb` | Qdrant Cloud Setup, Basic Vector Search | ✅ Complete |
| Day 1 | — | Points, Vectors, Payloads, Distance Metrics, Text Chunking | 🚧 Planned |
| Day 2 | — | HNSW Indexing, Vector Search + Filtering, Performance Tuning | 🚧 Planned |
| Day 3 | — | Sparse Vectors, Inverted Indexes, Hybrid Search | 🚧 Planned |
| Day 4 | — | Vector Quantization, Accuracy Recovery, High-Throughput Ingestion | 🚧 Planned |
| Day 5 | — | Multivectors (ColBERT), Universal Query API, Recommendations | 🚧 Planned |
| Day 6 | — | Project Architecture, Evaluation Framework (Recall@10, MRR, Latency) | 🚧 Planned |
| Day 7 | — | AI Frameworks, Data Pipelines, Ecosystem Integrations | 🚧 Planned |

## Resources

- [Qdrant Documentation](https://qdrant.tech/documentation/)
- [Qdrant Essentials Course](https://qdrant.tech/course/essentials)
- [Qdrant GitHub](https://github.com/qdrant/qdrant)

## License

This is an educational codebase for learning purposes.

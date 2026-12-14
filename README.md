# Semantic Search and Vector Databases Pipeline

This repository demonstrates the step-by-step implementation of modern semantic search architectures. It covers everything from generating basic sentence embeddings to implementing vector search systems using FAISS and ChromaDB.

## 🚀 Project Overview

Traditional keyword-based search often fails to understand context and user intent. This project demonstrates how **Dense Vector Embeddings** enable semantic search through three different approaches:

1. **In-Memory Semantic Search:** Calculating cosine similarity matrices using `scikit-learn` and `sentence-transformers`.
2. **Fast Local Search with FAISS:** Using Facebook AI Similarity Search (FAISS) for efficient index-based L2 similarity queries.
3. **Vector Database with ChromaDB:** Implementing persistent vector storage with metadata filtering and priority-based retrieval.

---

## 🛠️ Tech Stack & Tools

| Technology | Purpose |
|---|---|
| Python 3 | Programming language |
| Sentence Transformers | Embedding generation |
| all-MiniLM-L6-v2 | Pre-trained embedding model (384 dimensions) |
| FAISS-cpu | Vector indexing and similarity search |
| ChromaDB | Persistent vector database |
| NumPy | Numerical computations |
| Scikit-learn | Cosine similarity calculations |

---

## 📂 Pipeline Structure

### 1. Generating Embeddings

Convert raw text into fixed-size dense vectors using the pre-trained Sentence Transformer model.

- Model: `all-MiniLM-L6-v2`
- Embedding dimension: 384
- Library: `sentence-transformers`

### 2. Semantic Similarity

Calculate cosine similarity between embedding vectors to identify semantically related sentences, even when they use different keywords.

**Concepts:**
- Cosine Similarity
- Vector Representation
- Embedding Comparison
- Similarity Matrix

### 3. Local Vector Search with FAISS

Use FAISS for efficient vector indexing and nearest-neighbour retrieval.

**Implementation:**
- `faiss.IndexFlatL2`
- Vector indexing
- Nearest-neighbour search
- Squared L2 distance calculation

### 4. Vector Database with ChromaDB

Build a persistent vector database for storing and retrieving documents.

**Key Features:**

- **Persistence:** Store embeddings and documents locally using `PersistentClient` in `./chroma_db`.
- **Metadata Management:** Associate documents with categories such as AI, Programming, Database, and Vector Search.
- **Similarity Search:** Retrieve relevant documents using cosine distance.
- **Priority-Based Retrieval:** Prioritize documents matching the selected category.
- **Threshold Filtering:** Apply a cosine-distance threshold of `0.75`.
- **Top-K Retrieval:** Return up to three prioritized documents.

---

## ⚙️ Setup & Installation

### Prerequisites

- Python 3
- Jupyter Notebook or Google Colab

### Install Dependencies

```bash
pip install sentence-transformers scikit-learn faiss-cpu chromadb numpy
```

### Run the Notebook

1. Open `embedding.ipynb` in Google Colab or Jupyter Notebook.
2. Install the required dependencies.
3. Execute the embedding generation cells.
4. Explore cosine similarity calculations.
5. Implement FAISS indexing and similarity search.
6. Initialize ChromaDB persistent storage.
7. Enter a category and search query to test priority-based retrieval.

---

## 🔍 Priority-Based Retrieval Workflow

```text
       Input Documents
              |
              v
     Sentence Transformer
              |
              v
      Embedding Generation
              |
              v
       ChromaDB Storage
              |
              v
       User Search Query
              |
              v
       Similarity Search
              |
              v
      Distance Threshold
              |
              v
     Category Prioritization
              |
              v
       Top 3 Results
```

---

## 📊 FAISS vs ChromaDB

| Feature | FAISS | ChromaDB |
|---|---|---|
| Vector Search | Yes | Yes |
| Indexing | Yes | Yes |
| Metadata Management | Managed separately | Built-in |
| Persistent Storage | Index save/load | Persistent Client |
| Main Purpose | Efficient vector search | Vector database |

---

## 🎯 Learning Outcomes

Through this practical implementation, I explored:

- Understanding vector embeddings and their dimensions.
- Generating embeddings using Sentence Transformers.
- Implementing cosine similarity.
- Performing semantic search.
- Creating FAISS indexes.
- Understanding squared L2 distance.
- Working with ChromaDB collections.
- Implementing persistent vector storage.
- Managing document metadata.
- Developing priority-based retrieval logic.

---

## 📁 Repository Structure

```text
Semantic-Search-Pipeline/
│
├── embedding.ipynb
├── README.md
│
└── chroma_db/
    └── Persistent database files
```

---

## 📝 Important Notes

- FAISS and ChromaDB are demonstrated as separate vector-search approaches.
- The priority-based retrieval implementation uses ChromaDB.
- The `0.75` distance threshold is an experimental value for the sample dataset.
- This project focuses on embedding generation, indexing, and retrieval rather than complete LLM-based answer generation.

---

## 👨‍💻 Practical Learning

**Domain:** Artificial Intelligence & Retrieval Systems

**Focus Areas:** Vector Embeddings | Semantic Search | FAISS | ChromaDB | Similarity Search | Indexing Strategies

*Learning by building, experimenting, and exploring modern AI technologies.*

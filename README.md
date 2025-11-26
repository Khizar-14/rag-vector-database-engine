# 📘 Intelligent Document Search with FAISS (Vector Database + RAG)

An end-to-end **Vector Search + Semantic Search + RAG** system using:

* **FAISS** for vector indexing
* **SentenceTransformers** for embeddings
* **Streamlit** UI
* **PDF/Text ingestion**
* **Chunking + Metadata storage**
* **Optional RAG with OpenAI / Llama / Mistral / Ollama**

This repo gives you a *production-level reference project* for learning and using Vector Databases in real-world scenarios.

---

## 🚀 Features

### ✔ Document Processing

* Extracts text from **PDF** or **TXT**
* Cleans and normalizes text
* Chunking with **recursive, fixed-size, overlap-based** strategies

### ✔ Vector Database (FAISS)

* Embeddings using `all-MiniLM-L6-v2`
* FAISS IndexFlatL2 (exact search)
* Metadata stored in JSON

### ✔ Semantic Search

* Convert queries → embeddings
* Retrieve top-k similar chunks
* Display text + score + metadata

### ✔ Streamlit Interface

* Upload documents
* Build vector index
* Query search
* Optional RAG answer generation

### ✔ Optional RAG (Retrieval-Augmented Generation)

Can use:

* OpenAI GPT
* Groq Llama 3
* Ollama (local LLM)
* HuggingFace Inference

---

## 🗂 Project Structure

```
vector-search-faiss/
├── README.md
├── requirements.txt
├── app.py
├── build_index.py
├── utils.py
├── data/           # PDF/TXT files
├── store/          # FAISS index + metadata
└── screenshots/    # UI images
```

---

## ⚙️ Installation

### 1️⃣ Clone repository

```
git clone https://github.com/your-username/vector-search-faiss.git
cd vector-search-faiss
```

### 2️⃣ Create virtual environment

```
python -m venv venv
source venv/bin/activate    # Mac/Linux
venv\Scripts\activate       # Windows
```

### 3️⃣ Install dependencies

```
pip install -r requirements.txt
```

---

## 📥 Add Your Documents

Place PDFs or text files inside:

```
./data/
```

Examples:

* product manuals
* notes
* books
* legal documents
* technical documentation

---

## 🏗 Build the FAISS Vector Index

Run:

```
python build_index.py --data_dir ./data --store_dir ./store
```

This will:

✓ Read PDF/TXT
✓ Perform chunking
✓ Generate embeddings
✓ Create FAISS index
✓ Save metadata

---

## 🖥 Launch Streamlit App

```
streamlit run app.py
```

Then open the local URL shown in the terminal.

You will see:

* Document upload
* Index build button
* Search box
* Results + scores
* RAG-based final answer option

---

# 🧠 Chunking (Detailed)

Chunking is **the most important step** in vector database projects.

### ✔ Fixed-Size Chunking

* Break text every X tokens
* Simple but may break meaning

### ✔ Overlapping Chunking (Default)

Chunk size = 500 tokens
Overlap = 100 tokens

Maintains continuity:

```
[chunk1: text 0–500]
[chunk2: text 400–900]
```

### ✔ Recursive Chunking (Advanced)

Steps:

1. Split by headings
2. Split by paragraphs
3. Split by sentences
4. Split by words

Best quality for RAG.

### ✔ Semantic Chunking (Latest Research)

Uses embedding similarity to split where topics change.

---

# 🔍 Vector Search Algorithms

### 👉 Cosine Similarity (Best for Text)

Captures semantic similarity.

### 👉 L2 Distance (FAISS default)

Measures geometric distance.

### 👉 Dot Product

Used for transformer attention.

---

# 🗄 Vector Index Types (FAISS)

### **IndexFlatL2**

Exact nearest neighbor.
Best for small & medium datasets (<=500k vectors).

### **HNSW**

Graph-based; very fast ANN.
Best for large production datasets.

### **IVF (Inverted Index)**

Clusters vectors into buckets.
Used for >5M embeddings.

### **PQ (Product Quantization)**

Memory compression.
Useful when RAM is limited.

This repo uses **IndexFlatL2** for simplicity.

---

# 🤖 RAG (Retrieval-Augmented Generation)

RAG Workflow:

```
User Query
    ↓
Embed Query
    ↓
Similarity Search (FAISS)
    ↓
Top-k chunks retrieved
    ↓
LLM (GPT/Llama/Mistral) generates final answer
```

Your data becomes the knowledge source.

---

# 🧪 Example Code (Vector Search)

```python
query = "What is semantic search?"
q_emb = model.encode([query])

D, I = index.search(q_emb, k=3)
results = [metadata[i]["text"] for i in I[0]]
```

---

# 🎯 Roadmap (Future Enhancements)

* Add ChromaDB support
* Add LlamaIndex pipeline
* Add Hybrid Search (BM25 + Vectors)
* Docker + FastAPI backend
* JWT authentication for API version

---

# ⭐ Support

If this project helps you, please **star the repository**.

---

# 👨‍💻 Author

**Khizar Hussain**
AI • Data Science • Generative AI • RAG Systems
GitHub: [https://github.com/Khizar-14](https://github.com/Khizar-14)

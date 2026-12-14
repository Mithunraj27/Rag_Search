# 🔍 RAG Search Techniques

A hands-on learning repository exploring different **Retrieval-Augmented Generation (RAG)** and information retrieval techniques using Python, LangChain, vector databases, embeddings, and Large Language Models (LLMs).

This repository contains practical implementations of different search approaches, helping me understand how AI systems retrieve relevant information from documents and generate context-aware responses.

## 🚀 Project Overview

The repository explores five different implementations:

### 1. Semantic Search
- Uses text embeddings to represent the meaning of text as numerical vectors.
- Retrieves documents based on semantic similarity rather than exact keyword matches.
- Helps find relevant information even when the query uses different words.

### 2. Hybrid Search
- Combines semantic vector search with traditional keyword-based search.
- Uses ChromaDB for vector retrieval and BM25 for keyword retrieval.
- Demonstrates how combining two retrieval approaches can improve search coverage.

### 3. Multi-Query Search
- Uses an LLM to generate multiple alternative queries from one user question.
- Retrieves relevant documents using different query variations.
- Helps improve retrieval when a single query does not capture all possible meanings.

### 4. Restaurant Menu Search using RAG
- Implements a restaurant menu search system.
- Loads and processes restaurant menu data.
- Uses semantic search and BM25 keyword search.
- Combines retrieved results, removes duplicates, and applies a Cross-Encoder reranker.
- Displays relevant menu details such as item name, category, price, description, and relevance score.

### 5. College Notes – Grounded Prompting
- Allows users to upload college notes in PDF format.
- Extracts text and page information from the uploaded PDF.
- Uses Ollama and Llama 3.2 to answer questions.
- Restricts answers to the uploaded document content.
- Includes source filename and page references to support answers.
- Returns a message when the requested information is not available in the document.

## 🛠️ Technologies Used

- **Programming Language:** Python
- **LLM Framework:** LangChain
- **Vector Database:** ChromaDB
- **Embedding Models:** Nomic Embed Text, Sentence Transformers
- **Keyword Retrieval:** BM25
- **Reranking:** Cross-Encoder
- **Local LLM:** Ollama – Llama 3.2
- **PDF Processing:** PyMuPDF
- **Environment:** Google Colab / Jupyter Notebook

## 📂 Repository Structure

```text
Rag_Search/
│
├── Semantic_Search.ipynb
├── Hybrid_Search.ipynb
├── MultiQuery_Search.ipynb
├── Resturant_Menu_Search_RAG (2).ipynb
├── college_notes_Ground_Prompt.ipynb
│
└── README.md
```

## ⚙️ How to Run

1. Open the repository.
2. Select the notebook you want to explore.
3. Open it using Google Colab.
4. Run the cells sequentially.
5. Follow the notebook instructions and enter your queries or upload the required documents.

**Note:** Some notebooks install and run Ollama and download the required language and embedding models. Initial execution may take some time.

## 🎯 Learning Outcomes

Through these implementations, I explored:

- Understanding how RAG works.
- Converting text into vector embeddings.
- Performing semantic similarity search.
- Understanding keyword-based retrieval using BM25.
- Combining semantic and keyword search through Hybrid Search.
- Generating alternative queries using Multi-Query Retrieval.
- Improving retrieval relevance through Cross-Encoder reranking.
- Extracting information from PDFs.
- Using grounded prompting to generate answers based on document context.
- Working with local LLMs through Ollama.

## 🔮 Future Improvements

- Implement a complete end-to-end RAG pipeline.
- Explore advanced retrieval strategies.
- Compare retrieval techniques using evaluation metrics.
- Build an interactive RAG application.
- Explore contextual retrieval and advanced reranking techniques.

## 👨‍💻 Author

**Mithunraj A**

B.Tech – Artificial Intelligence and Data Science

- GitHub: [@Mithunraj27](https://github.com/Mithunraj27)
- LinkedIn: [Mithunraj A](https://www.linkedin.com/in/mithunraj27/)

---

⭐ If you find this repository useful, feel free to explore the notebooks and share your feedback!

*Learning, experimenting, and building with Generative AI and RAG.*

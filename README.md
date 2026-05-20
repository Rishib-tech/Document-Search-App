# 📄 Doclens - A Document Search Engine APP

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![RAG](https://img.shields.io/badge/RAG-Retrieval_Augmented_Generation-0A66C2?style=for-the-badge)

**An advanced AI-powered RAG (Retrieval-Augmented Generation) application built with Streamlit that enables users to upload documents and interact with them using natural language queries. The system retrieves semantically relevant context using embeddings and generates intelligent, context-aware responses with LLMs.

---

## ✨ Features

- **Semantic Document Search** — Upload PDFs, TXT, or other documents and get intelligent answers
- **End-to-End RAG Pipeline** — Document loading, chunking, embedding generation, vector storage & retrieval
- **LLM Integration** — Powered by OpenAI (easily extendable to other models)
- **Clean & Interactive UI** — Built with Streamlit for a smooth user experience
- **Modular Codebase** — Well-organized `src/` structure for easy learning and extension
- **Great for Experimentation** — Perfect foundation to try advanced RAG techniques, agents, LangGraph, etc.

---

## 🚀 Live Demo

**Demo Video**:
https://github.com/Rishib-tech/Document-Search-App/blob/main/asset/doc_search_demo.mp4 

---

## 🛠️ Tech Stack

- **Language**: Python 3.11+
- **UI Framework**: Streamlit
- **RAG Framework**: LangChain
- **Embeddings**: OpenAI Embeddings
- **LLM**: OpenAI GPT models
- **Package Manager**: uv (recommended)

---

## 📥 How to Clone and Run Locally

### 1. Clone the Repository

```bash
git clone https://github.com/Rishib-tech/Document-Search-App.git
cd Document-Search-App
```

### 2. Create Virtual Environment (Recommended)

```bash
# Install uv (fast Python package manager)
pip install uv

# Create and activate virtual environment
uv venv --python 3.11

# Activate environment
# Windows:
.venv\Scripts\activate
# macOS / Linux:
source .venv/bin/activate
```

### 3. Install Dependencies

```bash
uv pip install -r requirements.txt
```

### 4. Add Your OpenAI API Key

Create a `.env` file in the root directory and add your key:

```env
OPENAI_API_KEY=sk-your-openai-api-key-here
```

> **Note**: `.env` is already added to `.gitignore` for security.

### 5. Run the Application

```bash
streamlit run streamlit_app.py
```

The app will automatically open in your browser.

---

## 📁 Project Structure

```
Document-Search-Engine-App/
├── assets/                  # Demo videos and images
├── data/                    # Sample documents
├── src/                     # Core RAG logic and modules
├── .env.example             # Example environment variables
├── .gitignore
├── LICENSE
├── main.py                  # Alternative entry point
├── requirements.txt
├── README.md
└── streamlit_app.py         # Main Streamlit application
```



---

## ⭐ Show Your Support

If you liked this project or found it helpful for learning RAG, please give it a ⭐ on GitHub!  
It really helps the project reach more people.

---

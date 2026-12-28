# 📚 PDF RAG Chatbot – Ask Questions from Your Documents

An AI-powered **Retrieval-Augmented Generation (RAG)** application that allows users to upload PDF documents and ask questions based on their content.

Instead of manually searching through lengthy PDFs, users can simply upload a document, ask a question, and receive relevant, context-aware answers.

## 🚀 Project Overview

This project demonstrates how Large Language Models (LLMs), vector embeddings, and semantic search can work together to build an intelligent document question-answering system.

The application follows a complete RAG pipeline:

1. Upload a PDF document.
2. Extract text from the PDF.
3. Split the extracted text into smaller chunks.
4. Generate embeddings using Hugging Face.
5. Store and retrieve document embeddings using ChromaDB.
6. Retrieve relevant document chunks based on the user's question.
7. Generate contextual answers using Groq LLM.

## ✨ Features

- 📄 Upload PDF documents.
- 💬 Ask questions about uploaded documents.
- 🔍 Retrieve relevant information using semantic search.
- 🤖 Generate context-aware answers using an LLM.
- ⚡ Interactive interface built with Streamlit.
- 📚 Supports document-based question answering.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Streamlit | User interface |
| LangChain | RAG pipeline orchestration |
| Hugging Face | Text embeddings |
| ChromaDB | Vector database |
| Groq | LLM inference |
| PyPDF | PDF text extraction |
| UV | Python package and environment management |

## 🔄 RAG Architecture

**PDF Upload → Text Extraction → Text Chunking → Embeddings → ChromaDB → Semantic Retrieval → Groq LLM → Answer Generation**

## 📂 Project Structure

```text
PDF-RAG-Chatbot/
│
├── app.py
├── create_database.py
├── pyproject.toml
├── uv.lock
├── .gitignore
├── README.md
│
└── deep learning.pdf  (optional sample PDF)
```

## ⚙️ Installation & Setup

### 1. Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/PDF-RAG-Chatbot.git
cd PDF-RAG-Chatbot
```

### 2. Install dependencies

```bash
uv sync
```

### 3. Configure environment variables

Create a `.env` file in the project directory:

```env
GROQ_API_KEY=your_groq_api_key
```

Never upload your API key to GitHub.

### 4. Run the application

```bash
uv run streamlit run app.py
```

Open the local URL displayed in your terminal to access the application.

## 🎯 Learning Outcomes

Through this project, I gained practical experience in:

- Understanding the complete Retrieval-Augmented Generation workflow.
- PDF loading and document processing.
- Text chunking and embedding generation.
- Vector database integration and semantic retrieval.
- Integrating LLMs using Groq.
- Building interactive AI applications using Streamlit.
- Managing Python dependencies and environments using UV.
- Debugging integration and compatibility issues.

## 🔮 Future Improvements

- Support for multiple PDF uploads.
- Chat history and conversational memory.
- Source citations for generated answers.
- Improved document retrieval and response accuracy.
- Deployment for public access.

## 👩‍💻 Author

**Vibhasha Suthar**

Aspiring Data Scientist | Machine Learning & Generative AI Enthusiast

- GitHub: https://github.com/vibhashasuthar0712
- LinkedIn: https://linkedin.com/in/vibhasha-suthar-280b51351/

---

⭐ If you find this project interesting, feel free to explore the repository!

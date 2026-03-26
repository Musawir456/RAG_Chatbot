# 🤖 RAG_Chatbot

> A production-ready **Retrieval-Augmented Generation (RAG)** chatbot that lets you have intelligent conversations with your PDF documents — powered by LangChain, FAISS, HuggingFace Embeddings, and DeepSeek via OpenRouter.

---

## 📌 Overview

**RAG_Chatbot** eliminates the guesswork from document Q&A. Instead of relying solely on an LLM's training data, it retrieves the most semantically relevant chunks from your PDF and feeds them as grounded context to the model — drastically reducing hallucinations and delivering accurate, cited-style responses.

Upload any PDF. Ask anything. Get precise answers — streamed in real time.

---

## ✨ Features

- 📄 **PDF Ingestion** — Load and parse any PDF using PyMuPDF
- ✂️ **Smart Chunking** — Recursive text splitting with configurable chunk size & overlap
- 🧠 **Semantic Embeddings** — HuggingFace `all-MiniLM-L6-v2` for fast, high-quality embeddings
- ⚡ **FAISS Vector Store** — Lightning-fast similarity search with persistent index caching
- 🔁 **Smart Index Caching** — SHA-256 fingerprinting prevents redundant re-indexing
- 🌊 **Streaming Responses** — Real-time token streaming via LangChain + Streamlit
- 🤖 **DeepSeek LLM** — Powered by `deepseek/deepseek-chat-v3.1:free` via OpenRouter API
- 💬 **Chat History** — Full multi-turn conversation memory within the session
- 🎨 **Streamlit UI** — Clean, minimal chat interface out of the box

---

## 🏗️ Architecture

```
User Question
      │
      ▼
┌─────────────┐      ┌──────────────────────┐
│  Streamlit  │─────▶│   RAG Pipeline        │
│   (app.py)  │      │   (backend.py)        │
└─────────────┘      │                      │
                     │  ┌─────────────────┐ │
                     │  │  PDF Loader     │ │
                     │  │  (PyMuPDF)      │ │
                     │  └────────┬────────┘ │
                     │           │          │
                     │  ┌────────▼────────┐ │
                     │  │  Text Splitter  │ │
                     │  │  (Recursive)    │ │
                     │  └────────┬────────┘ │
                     │           │          │
                     │  ┌────────▼────────┐ │
                     │  │  FAISS Index    │ │
                     │  │  (Cached)       │ │
                     │  └────────┬────────┘ │
                     │           │          │
                     │  ┌────────▼────────┐ │
                     │  │  Retriever (k=4)│ │
                     │  └────────┬────────┘ │
                     │           │          │
                     │  ┌────────▼────────┐ │
                     │  │  DeepSeek LLM   │ │
                     │  │  (via OpenRouter│ │
                     │  └────────┬────────┘ │
                     └───────────┼──────────┘
                                 │
                                 ▼
                        Streamed Answer
```

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| **Frontend** | Streamlit |
| **LLM Orchestration** | LangChain |
| **LLM Model** | DeepSeek Chat v3.1 (via OpenRouter) |
| **Embeddings** | HuggingFace `all-MiniLM-L6-v2` |
| **Vector Store** | FAISS (CPU) |
| **PDF Parsing** | PyMuPDF |
| **API Server** | FastAPI + Uvicorn |
| **Config** | python-dotenv |

---

## 🚀 Getting Started

### Prerequisites

- Python 3.9+
- An [OpenRouter](https://openrouter.ai/) API key (free tier available)

### 1. Clone the Repository

```bash
git clone https://github.com/Musawir456/RAG_Chatbot.git
cd RAG_Chatbot
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Configure Environment Variables

Create a `.env` file in the root directory:

```env
OPENROUTER_API_KEY=your_openrouter_api_key_here
OPENROUTER_API_BASE=https://openrouter.ai/api/v1
```

### 4. Add Your PDF

Place your PDF file in the root directory and update the `PDF_PATH` variable in `BackEnd/backend.py`:

```python
PDF_PATH = "your_document.pdf"
```

### 5. Run the App

```bash
streamlit run APP/app.py
```

Open your browser at `http://localhost:8501` and start chatting with your document! 🎉

---

## 📁 Project Structure

```
RAG_Chatbot/
│
├── APP/
│   └── app.py               # Streamlit frontend & chat UI
│
├── BackEnd/
│   └── backend.py           # RAG pipeline, FAISS indexing, LLM setup
│
├── .indices/                # Auto-generated FAISS index cache (git-ignored)
│
├── requirements.txt         # Python dependencies
├── .env                     # API keys (not committed)
└── README.md
```

---

## ⚙️ Configuration

Key parameters in `backend.py` you can tune:

| Parameter | Default | Description |
|---|---|---|
| `chunk_size` | `1000` | Characters per text chunk |
| `chunk_overlap` | `200` | Overlap between chunks |
| `embed_model_name` | `all-MiniLM-L6-v2` | HuggingFace embedding model |
| `k` (retriever) | `4` | Number of chunks retrieved per query |
| `temperature` | `0` | LLM temperature (0 = deterministic) |
| `model` | `deepseek-chat-v3.1:free` | OpenRouter model ID |

---

## 🔒 How Index Caching Works

The backend uses **SHA-256 fingerprinting** to uniquely identify each (PDF + chunking config + embedding model) combination. If you run the same PDF twice, the FAISS index is loaded from disk — no redundant recomputation.

```
Hash = SHA256(pdf_sha256 + chunk_size + chunk_overlap + embed_model)
Index stored at: .indices/<hash>/
```

---

## 📝 Example Usage

```
You:        What is the difference between supervised and unsupervised learning?
Assistant: Based on the document, supervised learning involves training a model on
           labelled data where each input has a corresponding output...
           [streamed in real time]
```

---

## 🤝 Contributing

Contributions are welcome! Please feel free to open an issue or submit a pull request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

```
MIT License

Copyright (c) 2026 Abdul Musawir

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT.
```

---

## 👤 Author

**Abdul Musawir**

- GitHub: [@Musawir456](https://github.com/Musawir456)

---

## ⭐ Show Your Support

If this project helped you, please consider giving it a **star** on GitHub — it means a lot! 🌟

---

<p align="center">Built with ❤️ using LangChain, FAISS, and Streamlit</p>

# 🧠 Chatbot using RAG + Groq + LangChain + Streamlit

This is a **Chatbot app** powered by **Retrieval-Augmented Generation (RAG)** using a PDF (e.g., the "Attention Is All You Need" paper). It uses **Groq's LLaMA3 or Mixtral models**, **LangChain**, **Sentence Transformers**, and **Streamlit**.

---

## 🚀 Features

- 📄 PDF-based document question answering
- ⚡️ Fast inference with [Groq](https://console.groq.com/)
- 🧠 Vector store with HuggingFace embeddings
- 🧩 LangChain for chaining and retrieval
- 💬 Streamlit UI for chat interface
- 🧾 Conversation memory with `st.session_state`

---
```
## 📁 Project Structure
ChatBot_using_RAG/
│
├── main.py 
├── attention-is-all-you-need-Paper.pdf # Doc for RAG
├── Pipfile 
├── Pipfile.lock 
└── README.md 
```

## create .env file
GROQ_API_KEY=your_groq_key_here

Below is a preview of the Streamlit application:

![App Screenshot](RAG_chat_screen.png)
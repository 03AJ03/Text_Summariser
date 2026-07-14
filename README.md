<div align="center">

# 📝 AI Text Summarizer

### Transform long-form text into concise, meaningful summaries using Google's T5 Transformer.

![Python](https://img.shields.io/badge/Python-3.x-blue?style=for-the-badge&logo=python)
![FastAPI](https://img.shields.io/badge/FastAPI-Backend-009688?style=for-the-badge&logo=fastapi)
![PyTorch](https://img.shields.io/badge/PyTorch-Deep%20Learning-EE4C2C?style=for-the-badge&logo=pytorch)
![Transformers](https://img.shields.io/badge/Hugging%20Face-Transformers-yellow?style=for-the-badge&logo=huggingface)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

</div>

---

## 📖 Overview

**AI Text Summarizer** is an NLP web application that generates concise, context-aware summaries from lengthy text using the **T5 (Text-to-Text Transfer Transformer)** model from Hugging Face.

Built with **FastAPI** and served using **Uvicorn**, the application provides a lightweight interface for quickly summarizing articles, reports, essays, research papers, and other long-form content.

---

## ✨ Features

- 🧠 Transformer-based abstractive text summarization
- ⚡ High-performance backend using FastAPI + Uvicorn
- 📄 Summarizes long articles and paragraphs
- 🎯 Context-aware summary generation
- 💻 Clean and responsive web interface
- 🚀 Easy local deployment
- 🔍 Built using Hugging Face Transformers and PyTorch

---

## 🛠️ Tech Stack

| Category | Technologies |
|----------|--------------|
| Backend | FastAPI, Uvicorn |
| AI Model | Hugging Face Transformers (T5) |
| Deep Learning | PyTorch |
| Frontend | HTML, CSS |
| Language | Python |

---

## 📂 Project Structure

```text
Text_Summariser/
│
├── app.py
├── Text_Summarizer.ipynb
├── requirements.txt
├── README.md
├── .gitignore
│
├── templates/
│   └── index.html
│
└── saved_summary_model/
    ├── config.json
    ├── generation_config.json
    ├── tokenizer.json
    └── tokenizer_config.json
```

---

## ⚙️ Installation

### Clone the repository

```bash
git clone https://github.com/03AJ03/Text_Summariser.git
cd Text_Summariser
```

### Install dependencies

```bash
pip install -r requirements.txt
```

---

## ▶️ Run the Application

Start the FastAPI server using Uvicorn.

```bash
uvicorn app:app --reload
```

Open your browser:

```
http://127.0.0.1:8000
```

---

## 🧠 How It Works

1. User enters a block of text.
2. The text is tokenized using the T5 tokenizer.
3. The Transformer model processes the input.
4. A concise abstractive summary is generated.
5. The summary is displayed through the web interface.

---

## 📸 Preview

### Home Page

> <img width="2872" height="1424" alt="image" src="https://github.com/user-attachments/assets/70e1d3d6-e855-42d7-a03e-c82b8eeb6478" />


---

### Generated Summary

> <img width="2880" height="1522" alt="image" src="https://github.com/user-attachments/assets/ec93c939-987f-463c-b56f-b495678f5579" />


---

## 🚀 Future Improvements

- 📄 PDF summarization
- 📑 DOCX support
- 🌍 Multi-language summarization
- 🎚️ Adjustable summary length
- 🔐 User authentication
- 📚 Summarization history
- 🐳 Docker support
- ☁️ Cloud deployment (Render / Hugging Face Spaces / Railway)

---

## ⚠️ Model Files

The trained model weights (`model.safetensors`) are **not included** in this repository because GitHub restricts files larger than **100 MB**.

To run the project locally, download or train the model and place it inside:

```text
saved_summary_model/
```

---

## 📌 Learning Outcomes

This project demonstrates practical experience with:

- Natural Language Processing (NLP)
- Transformer-based Language Models
- Hugging Face Transformers
- FastAPI Backend Development
- Deep Learning with PyTorch
- Model Inference
- REST-based Web Applications

---


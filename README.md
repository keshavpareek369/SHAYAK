# SHAYAK – Intelligent Government Scheme Assistant

> An AI-powered Government Scheme Assistant that uses Retrieval-Augmented Generation (RAG), OCR, and Large Language Models to help citizens discover government welfare schemes they are eligible for.

![Python](https://img.shields.io/badge/Python-3.10+-blue)
![Streamlit](https://img.shields.io/badge/Streamlit-App-red)
![LangChain](https://img.shields.io/badge/LangChain-RAG-green)
![ChromaDB](https://img.shields.io/badge/VectorDB-Chroma-orange)
![License](https://img.shields.io/badge/License-MIT-lightgrey)

---

# Overview

Navigating hundreds of government welfare schemes can be difficult due to complex eligibility requirements and scattered information.

**SHAYAK** simplifies this process by combining **Retrieval-Augmented Generation (RAG)**, **semantic search**, and **Large Language Models (LLMs)** to provide personalized government scheme recommendations based on a user's profile.

The application retrieves relevant schemes from a knowledge base, evaluates eligibility using AI, and explains why a user qualifies (or does not qualify) in simple language.

---

# Features

- AI-powered semantic search for government schemes
- Retrieval-Augmented Generation (RAG) using LangChain and ChromaDB
- LLM-based eligibility analysis using Gemini and Groq (Llama 3.3)
- OCR support for extracting information from uploaded documents
- Voice input using Speech Recognition
- Personalized recommendations based on user profile
- Search history management
- Optimized vector database loading
- Interactive Streamlit interface

---

# System Architecture

```text
                  User Input
                       │
        ┌──────────────┼──────────────┐
        │              │              │
   Text Input     Voice Input      OCR
        │              │              │
        └──────────────┴──────────────┘
                       │
                User Profile
                       │
                       ▼
            Semantic Retrieval (RAG)
                       │
          Chroma Vector Database
                       │
       HuggingFace Sentence Embeddings
                       │
                       ▼
           Relevant Government Schemes
                       │
                       ▼
        Gemini / Groq LLM Eligibility Check
                       │
                       ▼
         Personalized Scheme Recommendations
```

---

# Tech Stack

### Backend

- Python
- LangChain
- ChromaDB
- Hugging Face Embeddings
- Google Gemini API
- Groq API (Llama 3.3)

### Frontend

- Streamlit

### AI & NLP

- Retrieval-Augmented Generation (RAG)
- Sentence Transformers
- Semantic Search

### OCR & Speech

- Tesseract OCR
- SpeechRecognition

### Data

- JSON Knowledge Base
- Eligibility Dataset

---

# Project Structure

```text
SHAYAK/
│
├── app.py
├── Final_fast_app.py
├── OCR.py
├── SinglePage_full_text.py
│
├── schemes.json
├── eligibility_summary-2.json
├── user_history.json
│
├── rag_db/
│
├── requirements.txt
│
└── README.md
```

---

# Installation

## Clone the Repository

```bash
git clone https://github.com/keshavpareek369/SHAYAK.git
cd SHAYAK
```

## Create Virtual Environment

```bash
python -m venv venv
```

### Windows

```bash
venv\Scripts\activate
```

### Linux / macOS

```bash
source venv/bin/activate
```

## Install Dependencies

```bash
pip install -r requirements.txt
```

---

# Environment Variables

Create a `.env` file in the project root.

```env
GOOGLE_API_KEY=your_google_api_key
GROQ_API_KEY=your_groq_api_key
```

---

# Running the Application

```bash
streamlit run Final_fast_app.py
```

or

```bash
streamlit run app.py
```

---

# How It Works

1. The user enters personal information.
2. Optional voice input or document upload is processed.
3. The user query is converted into vector embeddings.
4. ChromaDB retrieves the most relevant government schemes.
5. Gemini or Groq analyzes the user's eligibility.
6. Eligible schemes are ranked and presented with detailed explanations.

---

# Key Capabilities

- Government scheme discovery
- AI-powered eligibility verification
- Semantic search over scheme documents
- OCR document processing
- Voice-assisted interaction
- Personalized recommendations
- Search history tracking

---

# Future Improvements

- Aadhaar-based profile verification
- Multi-language support
- Government API integration
- PDF eligibility reports
- Mobile application
- User authentication
- Feedback-driven recommendation improvements

---

# Applications

- Government citizen service portals
- Rural digital assistance platforms
- Common Service Centres (CSCs)
- NGOs working on welfare outreach
- Public welfare information systems

---

# Author

**Keshav Pareek**

- GitHub: https://github.com/keshavpareek369
- LinkedIn: https://www.linkedin.com/in/keshavpareek

---

# License

This project is intended for educational and research purposes.

# 🛡️ CyberSafe AI

> Your Personal Cybersecurity Awareness Assistant

Built for **InnoViast Week 1 Assignment** — AI Solutions Engineering Track

---

## 🎯 What is CyberSafe AI?

CyberSafe AI is an intelligent chatbot that helps everyday users stay safe online. It answers cybersecurity questions in simple, beginner-friendly language.

---

## ✨ Features

- 🤖 AI-powered cybersecurity Q&A
- 🎨 Modern dark theme UI
- 🔴🟡🟢 Cyber Risk Level Checker
- 💡 Suggested question cards
- ⚠️ Smart error handling
- 🚫 Ethical boundaries — refuses hacking requests
- 📄 PDF knowledge base support

---

## 🛠️ Tech Stack

- **Frontend:** Streamlit
- **Backend:** Python
- **AI Model:** Google Gemini 1.5 Flash
- **Knowledge Base:** PDF FAQs
- **Libraries:** google-genai, python-dotenv, PyPDF2

---

## 🚀 Setup Instructions

### 1. Install dependencies
```bash
pip install -r requirements.txt
```

### 2. Add API Key
Create a `.env` file:
```
GEMINI_API_KEY=your_api_key_here
```

### 3. Run the app
```bash
streamlit run app.py
```
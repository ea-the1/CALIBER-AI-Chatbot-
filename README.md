# 🤖 CALIBER AI – Personal AI Assistant

CALIBER AI is a Python-based personal AI assistant developed as an academic project for the Programming for AI course.

It provides an interactive browser-based interface where users can ask questions, study different subjects, generate MCQs, get programming assistance, create PDF notes, and interact using voice.

The project uses **Python, Streamlit, Ollama, and SQLite** to provide a simple and interactive AI assistant experience.

## ✨ Features

- **General Chat:** Ask questions and receive AI-generated responses.
- **Study Assistant:** Understand different subjects and topics in easy language.
- **MCQs Generator:** Generate multiple-choice questions for practice.
- **Programming Help:** Get assistance with Python, C++, Java, JavaScript, and MIPS Assembly.
- **Notes Maker:** Create short notes, detailed notes, and exam preparation notes.
- **PDF Export:** Download generated notes as PDF files.
- **Voice Assistant:** Ask questions using your microphone.
- **Voice Output:** Listen to AI-generated answers using browser speech synthesis.
- **Multilingual Support:** Supports English, Urdu, Roman Urdu, Hindi, and Punjabi.
- **Online Knowledge Search:** Retrieve relevant information from Wikipedia.
- **Chat History:** Save and access previous conversations.
- **Conversation Management:** Create new chats, delete conversations, and download chat history.
- **White Theme:** Simple and clean browser interface.

## 🛠️ Technologies Used

### Programming Language
- Python

### Python Libraries
- Streamlit
- SQLite3
- SpeechRecognition
- Audioop
- Ollama
- Requests
- ReportLab
- JSON
- UUID
- Datetime

### Other Technologies
- Ollama – Local AI model connection.
- Qwen 2.5 (1.5B) – AI language model.
- SQLite – Database management.
- Wikipedia API – Online knowledge search.
- HTML, CSS, and JavaScript – Interface styling and browser voice output.
- JavaScript Speech Synthesis – Text-to-speech functionality.

## 📚 Python Concepts Used

This project demonstrates several fundamental Python programming concepts:

1. Variables and assignment
2. Data types
3. Lists
4. Tuples
5. Dictionaries
6. Functions and parameters
7. Conditional statements
8. For loops
9. Try and except error handling
10. Return statements

These concepts are used throughout the project to manage data, process user input, control application functionality, and organize code.

## ⚙️ Installation and Setup

### Requirements

- Python 3.10 or later
- Ollama
- Internet connection for online features

### 1. Clone the Repository

```bash
git clone https://github.com/ea-the1/CALIBER-AI-Chatbot-.git
```

### 2. Open the Project Folder

```bash
cd CALIBER-AI-Chatbot-
```

### 3. Create a Virtual Environment

```bash
python -m venv .venv
```

### 4. Activate the Virtual Environment

Windows:

```bash
.venv\Scripts\activate
```

### 5. Install Required Libraries

```bash
pip install -r requirements.txt
```

### 6. Install Ollama

Download and install Ollama from:

https://ollama.com/

### 7. Download the AI Model

```bash
ollama pull qwen2.5:1.5b
```

### 8. Run the Application

```bash
python -m streamlit run app.py
```

The application will open in your web browser.

## 📂 Project Structure

```text
CALIBER-AI-Chatbot-/
│
├── app.py
├── requirements.txt
├── README.md
└── .gitignore
```

The SQLite database files are created locally when the application runs.

## 🎯 Project Objective

The main objective of CALIBER AI is to develop a personal AI assistant using Python and AI technologies.

It combines fundamental Python programming concepts with practical technologies to create an interactive assistant that supports learning, programming, and everyday questions.

## 👨‍💻 Project Type

Academic Project – Programming for AI

## 📌 Important Notes

- Ollama must be installed and running.
- The Qwen model must be downloaded before using the assistant.
- An internet connection is required for Wikipedia search and online speech recognition.
- Voice availability depends on the browser and installed system voices.
- The AI model runs locally through Ollama.
- No paid AI API key is required.

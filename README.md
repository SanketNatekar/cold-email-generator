# ApplyFlow: A Personalized Cold Email Generator for Job Applications

> **A smart AI-powered tool that auto-generates cold emails from job postings and your resume using LLaMA 3.1 via Groq.**

---

## Overview

This project automates the process of writing personalized cold emails for job applications. It combines the power of Large Language Models (LLMs) with your resume and the content of job listings to generate a tailored, professional outreach email in seconds.

---

## Features

-Extracts job details directly from any public job posting URL
-Parses resumes in **PDF** and **DOCX** formats
-Uses **LLaMA 3.1 via Groq** to generate highly personalized cold emails
-Clean UI built using **Flask + Gunicorn**
-End-to-end AI pipeline for resume parsing, job scraping, and email generation

---

## 🛠Tech Stack

| Layer                      | Tools Used                                                   |
| -------------------------- | ------------------------------------------------------------ |
| Frontend (Web UI)          | Flask                                           |
| Backend (LLM & Processing) | Python, LangChain, Groq API                                  |
| Parsing & Scraping         | PyPDF2, python-docx, BeautifulSoup, LangChain WebBaseLoader  |
| Deployment                 | Gunicorn
| Environment Management     | Python-dotenv                                                |

---

## Demo Screenshot
![Screenshot 2025-07-06 162125](https://github.com/user-attachments/assets/e9ae07fd-e290-42d2-8c8a-d45b066bd7a6)

---

## ⚙Installation & Setup

### 1. Clone the repository

```bash
git clone https://github.com/SanketNatekar/cold-email-generator.git
cd cold-email-generator
```

### 2. Create a virtual environment

```bash
python3 -m venv venv
venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure your `.env`

Create a `.env` file with the following:

```
GROQ_API_KEY=your_groq_api_key_here
```

---

## Run the App

### Using Flask (for local testing)

```bash
python app.py
```
---

## Project Structure

```
cold-email-generator/
│
├── app.py                  # Flask entry point
├── chains.py               # Handles LLM prompts and logic
├── utils.py                # Text cleaning, resume parsing
├── requirements.txt        # Required libraries
├── .env                    # API key 
├── README.md               # Project documentation
```


---

## 🔐 Security Note

> Your `.env` file contains sensitive credentials (API keys) and **must not be committed** to version control. Add `.env` to your `.gitignore`.


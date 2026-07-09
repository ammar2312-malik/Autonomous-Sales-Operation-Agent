# 🚀 SalesOps AI 
### Enterprise AI Sales Assistant • Agentic AI • RAG • Microsoft Graph • Django

<p align="center">

<img src="https://img.shields.io/badge/Python-3.11-blue?logo=python">
<img src="https://img.shields.io/badge/Django-5.x-092E20?logo=django">
<img src="https://img.shields.io/badge/Mistral-AI-orange">
<img src="https://img.shields.io/badge/FAISS-VectorDB-green">
<img src="https://img.shields.io/badge/Microsoft-Graph_API-blue">
<img src="https://img.shields.io/badge/TailwindCSS-Frontend-38B2AC">


</p>

---

# 📌 Overview

**SalesOps AI** is an enterprise-grade AI Sales Assistant designed to automate customer communication, email management, meeting scheduling, and knowledge retrieval using Large Language Models and Retrieval-Augmented Generation (RAG).

Unlike traditional chatbot applications, Nxvora operates as an intelligent autonomous assistant capable of understanding customer intent, searching internal knowledge bases, generating contextual responses, scheduling meetings, and managing Outlook workflows with minimal human intervention.

The platform combines modern AI technologies with a production-inspired Django architecture to create a centralized control panel for AI-driven sales automation.

---

# ✨ Key Features

## 🤖 Intelligent Email Automation

- AI-powered email classification
- Automatic priority detection
- Context-aware response generation
- Customer conversation history
- Inbox summarization

---

## 🧠 Retrieval-Augmented Generation (RAG)

- PDF Knowledge Base
- Semantic Search
- FAISS Vector Database
- Context Injection
- Knowledge-based Question Answering

---

## 📅 Calendar Automation

- Microsoft Outlook Calendar Integration
- AI Meeting Scheduling
- Microsoft Teams Meeting Creation
- Google Meet Fallback
- Meeting Reminder Notifications
- Live Calendar Updates

---

## 👥 Customer Management

- Conversation History
- Customer Threads
- AI Generated Responses
- Activity Timeline

---

## 📊 AI Dashboard

- Agent Status
- Email Analytics
- Upcoming Meetings
- Activity Feed
- Live Notifications

---

## 🤖 AI Processing Workflow

```mermaid
flowchart LR

Email["Incoming Email"]

Intent["Intent Detection"]

Priority["Priority Classification"]

Decision{"Request Type"}

Meeting["Meeting Scheduler"]

Knowledge["Knowledge Retrieval"]

Reply["General AI Reply"]

RAG["FAISS Semantic Search"]

LLM["Mistral LLM"]

Response["AI Response"]

Outlook["Microsoft Outlook"]

Email --> Intent
Intent --> Priority
Priority --> Decision

Decision -->|Meeting| Meeting
Decision -->|Knowledge| Knowledge
Decision -->|General| Reply

Knowledge --> RAG
RAG --> LLM

Meeting --> LLM
Reply --> LLM

LLM --> Response
Response --> Outlook
```

---

## 🏗️ High-Level Architecture

```mermaid
flowchart LR

User["👤 User"]

UI["🖥️ Django Web Dashboard"]

Bridge["🔗 Agent Bridge"]

Agent["🤖 Autonomous AI Agent"]

LLM["🧠 Mistral AI"]

KB["📚 FAISS Knowledge Base"]

Graph["📅 Microsoft Graph"]

Outlook["📧 Outlook"]

User --> UI

UI --> Bridge

Bridge --> Agent

Agent --> LLM

Agent --> KB

Agent --> Graph

Graph --> Outlook
```



---

# 🛠 Tech Stack

## Backend

- Python
- Django

## Artificial Intelligence

- Mistral AI
- Retrieval-Augmented Generation (RAG)
- FAISS Vector Database
- Semantic Search

## Cloud APIs

- Microsoft Graph API
- Microsoft Authentication Library (MSAL)

## Frontend

- HTML
- Tailwind CSS
- JavaScript

## Database

- SQLite

## Authentication

- Azure AD OAuth
- Microsoft OAuth

---

# 📂 Project Structure

```
NxvoraAISalesAssistant/

├── agent_core/
│   ├── services/
│   ├── tools/
│   ├── knowledge_base/
│   ├── vector_store/
│   └── prompts.py
│
├── dashboard/
├── inbox/
├── calendarapp/
├── knowledge/
├── customers/
├── activity/
├── accounts/
├── core/
├── templates/
├── static/
├── webui/
│
├── manage.py
├── requirements.txt
└── README.md
```

---

# 🌟 Highlights

✔ Enterprise-inspired Architecture

✔ Agentic AI Workflow

✔ Retrieval-Augmented Generation (RAG)

✔ Microsoft Outlook Automation

✔ AI Email Classification

✔ Autonomous Background Agent

✔ Knowledge Base Search

✔ Teams & Google Meet Integration

✔ Customer Conversation Memory

✔ Live Dashboard

---

# 🚀 Getting Started

```bash
git clone https://github.com/ammar2312-malik/AI-Sales-Assistant-.git

cd AI-Sales-Assistant-

python -m venv venv

source venv/bin/activate

pip install -r requirements.txt

python manage.py migrate

python manage.py runserver
```

---

# ⚙ Configuration

Create a `.env` file.

```env
MISTRAL_API_KEY=

AZURE_CLIENT_ID=

AZURE_TENANT_ID=common

MS_CLIENT_SECRET=
```

---


# 🔮 Roadmap

- Docker Support
- PostgreSQL
- Redis Cache
- Celery Workers
- Multi-Agent Collaboration
- CRM Integration
- Analytics Dashboard
- Docker Compose Deployment
- Kubernetes Deployment

---

# 💼 Why This Project?

This project demonstrates practical implementation of modern AI engineering concepts including:

- Agentic AI
- Large Language Models
- Retrieval-Augmented Generation
- Microsoft Graph Integration
- Semantic Search
- Enterprise Django Architecture
- Background Task Automation
- OAuth Authentication
- AI Workflow Orchestration

---

# 👨‍💻 Author

### Ammar Malik

**AI Engineer | Data Engineer | Generative AI Developer |*

> *Transforming data into intelligence and intelligence into automation.*

**Specializing in Agentic AI • LLMs • RAG • Data Engineering • Intelligent Automation**

---
---

<p align="center">

Made with ❤️ using Django, Mistral AI, FAISS and Microsoft Graph API

</p>

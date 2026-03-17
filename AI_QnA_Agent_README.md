# 🤖 AI Q&A Chatbot Agent — Built with n8n + Groq

A fully functional AI-powered Q&A chatbot built using **n8n workflow automation** and **Groq's free LLM API**. The agent remembers conversation history and responds in real time via a hosted chat interface.

## 🚀 Live Demo
Chat interface hosted via n8n — publicly accessible once workflow is published.

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| [n8n](https://n8n.io) | Workflow automation & chat interface |
| [Groq API](https://console.groq.com) | Free LLM inference (llama-3.3-70b-versatile) |
| Simple Memory | Conversation history & context |

## 📊 Workflow Architecture

```
[Chat Trigger] → [AI Agent] → [Response]
                     ↓
              [Groq Chat Model]
              [Simple Memory]
```

## ⚙️ Setup Instructions

### 1. Prerequisites
- [n8n account](https://n8n.io) (free tier)
- [Groq API key](https://console.groq.com) (free)

### 2. Import Workflow
1. Download `workflow.json` from this repo
2. In n8n, go to **Workflows → Import**
3. Upload the JSON file

### 3. Add Your API Key
1. Open **Groq Chat Model** node in n8n
2. Add new credential
3. Paste your Groq API key
4. Select model: `llama-3.3-70b-versatile`

### 4. Publish & Test
1. Click **Publish** in n8n
2. Click **Test Chat** to start chatting!

## 🔐 Security Note
- Never share your API keys publicly
- The `workflow.json` in this repo has API keys removed
- Always use n8n credentials system to store keys safely

## 📸 Screenshot
![AI Q&A Chatbot Working](Ai_agent_.png)

> ✅ AI Agent successfully responding | Groq Chat Model connected | Simple Memory enabled | 732 Tokens used

## 👩‍💻 Author
**Marisha Dwivedi**
- AI Developer | Agentic AI Specialist
- [LinkedIn](https://linkedin.com) | [Portfolio](https://learntech-ai.netlify.app)

## 📄 License
MIT License — free to use and modify!

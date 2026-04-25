🤖 AI Email Automation System (n8n + Gemini + Gmail)
📌 Overview

This project is an AI-powered automation workflow built using n8n that processes incoming emails, analyzes them using AI, and automatically routes or responds based on intelligent decision-making.

The system simulates a real-world customer support automation pipeline used in modern AI-driven companies.

⚙️ Features
📩 Automatically detects new Gmail emails
🧠 AI analyzes email content using Google Gemini
🧾 Extracts meaning, intent, and context
🔁 Smart routing system:
Sends email reply if issue is simple
Sends Telegram alert if manager attention is needed
📊 Uses Google Sheets as a lightweight database
⚡ Fully automated workflow (no manual intervention)
🏗️ Tech Stack
n8n – automation engine
Gmail API – email trigger & replies
Google Sheets API – customer data storage
Google Gemini API – AI decision making
Telegram Bot API – alert system
🔄 Workflow Architecture
Gmail Trigger detects new email
Google Sheets fetches customer data
Gemini AI analyzes the email + context
AI decides routing logic:
EMAIL response OR
TELEGRAM alert
System sends response automatically
🧠 AI Logic

The AI is instructed to:

Understand customer intent
Match email with stored user data
Decide whether response is automated or escalated
Format output in structured routing format
📊 Use Case

This system can be used for:

Customer support automation
SaaS onboarding emails
Subscription management systems
Internal helpdesk automation
AI-powered operations workflows
🚀 Project Level

This is an intermediate-level AI automation system demonstrating:

Multi-tool integration
AI decision-making workflows
Conditional routing logic
Real-world business automation design
📌 Notes
All credentials are removed for security
Data used in this project is simulated/fake
Designed for portfolio and learning purposes
👨‍💻 Author

Built by: BENJAMIN PADUVA
Focus: AI Automation | n8n Workflows | LLM Integration

⭐ Future Improvements
Add error handling + retries
Connect CRM (HubSpot / Notion)
Add logging database (PostgreSQL / Firebase)
Add approval system for sensitive replies
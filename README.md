# 🤖 AI Meeting Notes & Action Item Extractor

![n8n](https://img.shields.io/badge/Built%20With-n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)
![OpenRouter](https://img.shields.io/badge/AI-OpenRouter-7C3AED?style=for-the-badge)
![Google Drive](https://img.shields.io/badge/Google%20Drive-4285F4?style=for-the-badge&logo=googledrive&logoColor=white)
![Google Sheets](https://img.shields.io/badge/Google%20Sheets-34A853?style=for-the-badge&logo=googlesheets&logoColor=white)
![Gmail](https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white)
![Telegram](https://img.shields.io/badge/Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)

> **An AI-powered n8n workflow that automatically analyzes meeting transcripts, extracts key insights, detects high-priority meetings, logs reports to Google Sheets, and sends notifications through Telegram and Gmail.**

---

# 📖 Overview

Keeping track of meeting discussions, decisions, and action items can quickly become overwhelming—especially when multiple meetings happen every week.

This workflow automates the entire process using **AI**.

Simply upload a meeting transcript (PDF) into a Google Drive folder, and the workflow automatically extracts the content, analyzes it with AI, detects important information, notifies the team when necessary, stores the meeting in a database, and emails a complete report.

---

# ✨ Features

- 📂 Detects newly uploaded meeting transcripts from Google Drive
- 📄 Extracts text from PDF files
- 🤖 AI-powered meeting analysis
- 📝 Generates executive summaries
- ✅ Extracts meeting decisions
- ⚠️ Detects project risks
- 📋 Extracts action items
- 👤 Identifies owners and deadlines
- 🚨 Detects high-priority meetings
- 📱 Sends Telegram notifications
- 📊 Logs every meeting into Google Sheets
- 📧 Sends automated Gmail reports
- 🧹 Cleans and formats AI-generated data

---

# 🏗 Workflow Architecture

```text
Google Drive Trigger
        │
        ▼
Download PDF
        │
        ▼
Extract Text from PDF
        │
        ▼
AI Meeting Analyzer
(OpenRouter)
        │
        ▼
Parse JSON
        │
        ▼
Clean Meeting Data
        │
        ▼
Is High Priority?
      ┌────────┐
      │        │
    TRUE      FALSE
      │        │
      ▼        │
Telegram       │
      │        │
      └────┬───┘
           ▼
Google Sheets
           │
           ▼
Gmail Report
```

---

# ⚙ Workflow Steps

## 1️⃣ Google Drive Trigger

Monitors a Google Drive folder and starts the workflow whenever a new meeting transcript is uploaded.

---

## 2️⃣ Download File

Downloads the uploaded PDF.

---

## 3️⃣ Extract Text

Extracts all readable text from the meeting transcript.

---

## 4️⃣ AI Meeting Analyzer

Analyzes the meeting using OpenRouter AI and generates structured JSON containing:

- Meeting Title
- Meeting Date
- Executive Summary
- Priority
- Decisions
- Risks
- Action Items
- Owners
- Deadlines

---

## 5️⃣ Parse JSON

Converts the AI response into structured data.

---

## 6️⃣ Clean Meeting Data

Formats arrays and nested objects into clean, readable text suitable for reports and notifications.

---

## 7️⃣ High Priority Detection

Checks whether the meeting has been classified as **High Priority**.

- **TRUE** → Telegram notification
- **FALSE** → Skip Telegram

Both branches continue to Google Sheets and Gmail.

---

## 8️⃣ Telegram Notification

Sends an instant notification containing:

- Meeting Title
- Executive Summary
- Decisions
- Risks
- Action Items

---

## 9️⃣ Google Sheets Database

Stores every processed meeting for future reference.

Logged fields include:

- Meeting Title
- Date
- Priority
- Executive Summary
- Decisions
- Risks
- Action Items

---

## 🔟 Gmail Report

Sends a professional meeting summary to stakeholders.

---

# 📸 Sample Output

## Telegram

```text
🚨 HIGH PRIORITY MEETING

📌 Title:
Project Kickoff Meeting

📅 Date:
July 22, 2026

⚠️ Priority:
High

✅ Decisions

• Use Google Drive for document storage
• Use n8n for workflow automation

⚠️ Risks

• OCR accuracy may decrease for low-quality scanned receipts

📋 Action Items

• Finish authentication
Owner: Ben
Deadline: July 28
```

---

## Google Sheets

| Meeting | Priority | Decisions | Risks | Action Items |
|----------|----------|-----------|--------|--------------|
| Project Kickoff Meeting | High | ✔ | ✔ | ✔ |

---

## Gmail

A structured meeting report including:

- Executive Summary
- Priority
- Decisions
- Risks
- Action Items

---

# 🛠 Tech Stack

| Category | Technology |
|-----------|------------|
| Automation | n8n |
| AI | OpenRouter |
| Cloud Storage | Google Drive |
| Database | Google Sheets |
| Email | Gmail |
| Notifications | Telegram Bot |
| Document Processing | PDF Extract |
| Data Transformation | JavaScript |

---

# 💼 Use Cases

- Team Meetings
- Project Kickoff Meetings
- Sprint Planning
- Client Meetings
- Stakeholder Updates
- Daily Stand-ups
- Internal Documentation
- Operations Management

---

# 📁 Repository Structure

```text
AI-Meeting-Notes-Action-Item-Extractor/
│
├── workflow/
│   └── ai-meeting-notes-action-item-extractor.json
│
├── docs/
│   └── architecture.png
│
├── screenshots/
│   ├── workflow.png
│   ├── telegram-demo.png
│   ├── gmail-demo.png
│   └── google-sheets-demo.png
│
├── README.md
├── LICENSE
└── .gitignore
```

---

# 🚀 Future Improvements

- Slack Integration
- Microsoft Teams Notifications
- Google Calendar Integration
- Meeting Sentiment Analysis
- Speaker Identification
- Notion Task Creation
- Jira & Trello Integration
- Multi-language Support
- Meeting Analytics Dashboard

---

# 👨‍💻 Author

**Belio Sinangote**

Aspiring **AI Automation Specialist** passionate about building real-world automation workflows with **n8n**, AI, and cloud services.

- 🌐 GitHub: https://github.com/belioautomation
- 💼 LinkedIn: https://www.linkedin.com/in/belio-sinangote-180375402/?skipRedirect=true

---

# ⭐ Support

If you found this project useful, please consider giving it a **⭐ Star** on GitHub.

It helps support my work and motivates me to continue building practical AI automation projects.

---
**Part of my _30 Days of n8n Automation Challenge_ 🚀**

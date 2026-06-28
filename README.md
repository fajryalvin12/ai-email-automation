# AI Email Automation — Gmail Summary to Telegram

An AI-powered email automation workflow built with n8n that automatically summarizes incoming Gmail emails using Anthropic Claude AI and delivers the key points instantly as a Telegram notification.

---

## How It Works

```
New Email Arrives (Gmail)
        ↓
Gmail Trigger detects new message
        ↓
Claude AI extracts 3 key points from email content
        ↓
Summary sent automatically to Telegram bot
```

---

## Features

- 📧 **Auto-detect new emails** — Gmail trigger fires instantly when a new email arrives
- 🤖 **AI-powered summarization** — Claude AI extracts the 3 most important points
- 📱 **Instant Telegram notification** — Summary delivered to your Telegram in seconds
- ⚡ **Fully automated** — Zero manual intervention needed once workflow is active
- 🇮🇩 **Bahasa Indonesia output** — Summary delivered in Bahasa Indonesia

---

## Workflow Preview

![n8n Workflow](screenshots/workflow.png)

---

## Tech Stack

| Component | Technology |
|---|---|
| Workflow Automation | N8n |
| AI Model | Anthropic Claude (claude-sonnet-4-6) |
| Email Trigger | Gmail API (OAuth2) |
| Notification | Telegram Bot API |

---

## Workflow Nodes

**1. Gmail Trigger**
Monitors inbox for new incoming emails. Fires automatically when a new message is detected.

**2. Message a Model (Anthropic Claude)**
Receives email subject and snippet from Gmail trigger. System prompt instructs Claude to summarize in Bahasa Indonesia with 3 key bullet points.

**3. Telegram**
Takes Claude's summary output and sends it as an automated text message to a specified Telegram chat via a custom bot.

---

## Setup Guide

### Prerequisites
- N8n account (cloud or self-hosted)
- Anthropic API key
- Gmail account
- Telegram account + Bot token from @BotFather

### Steps

**1. Import workflow to n8n**
- Open n8n canvas
- Recreate the 3-node workflow: Gmail Trigger → Message a Model → Telegram

**2. Setup credentials**

*Anthropic:*
- Go to Credentials → Add → Anthropic
- Enter your API key

*Gmail:*
- Go to Credentials → Add → Gmail OAuth2
- Authorize with your Google account

*Telegram:*
- Create a bot via @BotFather on Telegram
- Copy the bot token
- Go to Credentials → Add → Telegram
- Enter the token

**3. Configure nodes**

*Gmail Trigger:*
- Event: Message Received

*Message a Model:*
- Model: claude-sonnet-4-6
- System Message: `You are an email assistant. Summarize the email in Bahasa Indonesia, maksimal 3 poin penting. Format: bullet point.`
- Prompt: `Subject: {{ $json.Subject }} Content: {{ $json.snippet }}`

*Telegram:*
- Operation: Send a Text Message
- Chat ID: Your Telegram user ID (get from @userinfobot)
- Text: `{{ $json.content[0].text }}`

**4. Activate workflow**
Toggle the workflow from Inactive → Active. Send a test email and check your Telegram!

---

## Example Output

```
• Akses Google Account Diizinkan – Akun Google telah memberikan izin akses kepada n8n.cloud
• Peringatan Keamanan – Jika tidak merasa memberikan izin, kemungkinan ada pihak lain yang mengakses akun
• Tindakan Segera – Periksa dan cabut akses melalui pengaturan keamanan Google jika tidak pernah mengotorisasi
```

---

## Use Cases

This type of workflow is ideal for:
- Business owners who receive high email volume daily
- Teams that need instant email monitoring without checking inbox
- Anyone who wants AI to filter and summarize their inbox automatically

---

## Author

**Fajry Alvin Hidayat**
Fullstack Web Developer | AI Automation Engineer

- Portfolio: [portfolio-fajryalvin.vercel.app](https://portfolio-fajryalvin.vercel.app)
- GitHub: [github.com/fajryalvin12](https://github.com/fajryalvin12)
- LinkedIn: [linkedin.com/in/fajryalvin](https://linkedin.com/in/fajryalvin)

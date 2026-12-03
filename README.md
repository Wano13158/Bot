# 🤖 Telegram AI Channel Moderator Bot

> **[🇺🇦 Українська версія (Ukrainian)](README.uk.md)**

Asynchronous Telegram channel submission & moderation bot built with **aiogram** and **Groq API (LLM + Vision)**.

---

## ✨ Features

- **AI Content Moderation (`Groq`):**
  - Evaluates both submitted text and images (encoded as base64 data URLs for vision checks).
  - Returns a structured verdict: `APPROVE`, `MAYBE`, or `REJECT`.
  - Automatically flags personal data, 18+ content, extremism, exact addresses/geolocations, license plates, nicotine/snus, and misinformation.
- **Admin Review Workflow:**
  - Pending or flagged submissions are forwarded to an admin group with inline **Approve / Reject** buttons before publishing to the channel.
  - Supports formatted channel posts with author attribution.

---

## 📁 Structure

- `main.py` — bot handlers, AI vision/text moderation, admin callbacks, and channel publishing.
- `config.py` — API tokens (`API_TOKEN`, `GROQ_KEY`), `ADMIN_GROUP_ID`, `CHANNEL_ID`, and config validation.

---

## 🚀 Setup & Run

```bash
git clone https://github.com/Wano13158/Bot.git
cd Bot
pip install aiogram groq
# Set API_TOKEN, GROQ_KEY, ADMIN_GROUP_ID, CHANNEL_ID in config.py / env
python3 main.py
```

---
> 🌐 **[Перейти до українського опису →](README.uk.md)**

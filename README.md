# Telegram AI Channel Moderator Bot

Telegram channel submission & moderation bot built with **aiogram** and **Groq API** (text + vision moderation).

## Features
- **AI Content Moderation (`Groq`):** Analyzes submitted text and images (`APPROVE` / `MAYBE` / `REJECT`) against channel safety rules (filters personal data, 18+, extremism, exact locations, license plates, fakes).
- **Admin Review Workflow:** Sends flagged or pending posts to an admin group with inline Approve/Reject buttons before publishing to the target channel.
- **Media Support:** Handles text posts and photo submissions with automatic base64 encoding for vision checks.

## Setup
```bash
pip install aiogram groq
# Configure API_TOKEN, GROQ_KEY, ADMIN_GROUP_ID, CHANNEL_ID in config.py / env
python3 main.py
```

---
### 🇺🇦 Опис
Бот-предрозкладка для Telegram-каналу з **ШІ-модерацією тексту та фото** через **Groq API** (`aiogram`). Перевіряє пости на заборонений контент, відправляє на підтвердження адмінам або публікує в канал.

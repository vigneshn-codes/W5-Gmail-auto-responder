# 📧 Gmail Auto-Responder — n8n AI Workflow

Automatically read incoming Gmail messages and reply with a professionally crafted AI-generated response — powered by n8n and GPT-4o Mini.

---

## 🚀 What It Does

Every minute, the workflow checks your Gmail inbox. When a new email arrives, it reads the subject, sender, and content — then uses GPT-4o Mini to write a polished, formatted reply and sends it automatically. No manual drafting. No delays.

---

## 🔄 Workflow Overview

```
Gmail Inbox (polls every minute)
        ↓
GPT-4o Mini drafts a reply
        ↓
Gmail sends the reply automatically
```

---

## 🧩 Nodes Breakdown

| Node | Type | Purpose |
|------|------|---------|
| **Gmail Trigger** | Trigger | Polls Gmail inbox every minute for new messages |
| **Message a Model** | AI (OpenAI) | Reads email content and generates a professional reply |
| **Reply to a Message** | Output | Sends the AI-generated reply to the original thread |

---

## ⚙️ Configuration

### Prerequisites

- [n8n](https://n8n.io/) instance (self-hosted or cloud)
- Gmail account with OAuth2 connected
- OpenAI API Key

### Credentials Required

| Credential | Used By |
|-----------|---------|
| `Gmail OAuth2` | Gmail Trigger + Reply to a Message nodes |
| `OpenAI API` | Message a Model node |

### Settings

| Setting | Value |
|---------|-------|
| Poll Frequency | Every minute |
| Timezone | Asia/Kolkata (IST) |
| Execution Order | v1 |
| Temperature | 0.7 (balanced creativity) |

---

## 🤖 AI Prompt & Format

The model is instructed to:

- Write **only the email body** (no subject line)
- Structure every reply as: **Greeting → Message → Footer**
- Automatically append the signature:

```
Best Regards,
Vignesh - n8n Ai Automation!
```

Model used: **GPT-4o Mini** — fast, cost-effective, and excellent at professional email writing.

---

## 📦 How to Import

1. Copy the workflow JSON
2. Open your n8n instance
3. Go to **Workflows → Import from JSON**
4. Paste the JSON and click **Import**
5. Connect your Gmail OAuth2 and OpenAI credentials
6. **Activate** the workflow

---

## 💬 How It Works in Practice

1. Someone sends you an email
2. Within a minute, n8n detects it
3. GPT-4o Mini reads the subject, sender, and snippet
4. A formatted reply is drafted automatically
5. The reply is sent directly in the same Gmail thread ✅

---

## 🛠️ Customization Ideas

- **Tone:** Adjust the system prompt for formal, casual, or technical replies
- **Filter Emails:** Add an IF node to only auto-reply to specific senders or subjects
- **CC / BCC:** Extend the reply node to copy teammates on certain replies
- **Signature:** Update the footer in the system prompt to match your branding
- **Language:** Instruct the model to reply in Tamil, Hindi, or any other language
- **Draft Mode:** Instead of auto-sending, save responses as Gmail Drafts for review
- **Logging:** Add a Google Sheets node to log all auto-replies for tracking

---

## ⚠️ Important Notes

- The workflow replies to **every** incoming email — consider adding filters to avoid replying to newsletters or promotional emails
- Test with a secondary Gmail account before activating on your primary inbox
- GPT-4o Mini uses the **email snippet**, not the full body — works well for most emails; upgrade to full body extraction for long threads

---

## 📁 File Structure

```
n8n-gmail-autoresponder/
├── workflow.json          ← Import this into n8n
└── README.md              ← You are here
```

---

## 👤 Author

Vignesh Nagarajan - AI Engineer

---

## 📄 License

MIT — free to use, modify, and share.
# AI-Powered-Social-Media-Content-Generator
<img width="1536" height="1024" alt="1f314849-e256-41e2-9d78-690db339520d" src="https://github.com/user-attachments/assets/c8673982-2263-409f-9725-7dbe84bf90d8" />

## 🧩 Tools & Technologies

| Tool | Purpose |
|------|----------|
| 🕒 **Cron** | Schedule daily workflow runs |
| 📰 **RSS Node** | Pull latest articles |
| 🧠 **OpenAI Node** | Generate summaries and verify authenticity |
| 🛡️ **Custom Auth Check Function** | Evaluate credibility before posting |
| 🐦 **Twitter / LinkedIn Nodes** | Publish posts |
| 📗 **Google Sheets Node** | Log and track published posts |

---

## 🛠️ Setup Instructions

### 1. Import Workflow
Import the provided `social_media_content_generator.json` file into your **n8n** instance.

1. Open your n8n dashboard.  
2. Click **Import Workflow** → upload the JSON file.  
3. Once imported, you’ll see nodes for Cron, RSS, OpenAI, Auth Check, Twitter/LinkedIn, and Google Sheets.

---

### 2. Configure Credentials

Set up the following credentials in n8n before running the workflow:

| Service | Credential Type | Description |
|----------|-----------------|--------------|
| 📰 **RSS Feed** | RSS URL | Add the source feed you want to pull articles from. |
| 🧠 **OpenAI** | API Key | Used to generate summaries and verify authenticity. |
| 🐦 **Twitter / LinkedIn** | OAuth Tokens | For posting verified content automatically. |
| 📗 **Google Sheets** | OAuth or Service Account | To log post data and status updates. |

---

### 3. Deploy Workflow

After configuring credentials:
```bash
1. Save your workflow in n8n.
2. Click **Activate Workflow**.
3. The Cron node will trigger it daily at the scheduled time.

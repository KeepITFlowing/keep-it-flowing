# 🧭 Keep-It-Flowing  
**Bug Tracking CRM (Next.js + Express + MongoDB)**  
Deployed & runnable entirely in **GitHub Codespaces** — no local installs or admin rights required.

---

## 🚀 Overview
Keep-It-Flowing is a personal bug-tracking CRM similar to Jira.  
It includes:
- 🧩 Frontend: Next.js (React) Kanban board + analytics dashboard  
- ⚙️ Backend: Node.js/Express REST API with JWT auth & MongoDB persistence  
- 📊 Metrics: Ticket trends, throughput, and average close time  
- 💬 Integrations (optional): Slack notifications, S3 file uploads  

---

## 🧑‍💻 1️⃣ Launch a Codespace

1. Open the GitHub repo:  
   **`https://github.com/<your-username>/keep-it-flowing`**

2. Click the **Code** button → **Codespaces** tab → **Create Codespace on main**

3. Wait 1–2 minutes for the browser-based VS Code IDE to load.  
   > The Codespace VM includes Docker and Node pre-installed.

---

## ⚙️ 2️⃣ Add Environment Variables

Inside the Codespace:

1. In the Explorer (left sidebar), open the `backend` folder  
2. Right-click → **New File** → name it `.env`  
3. Paste this configuration:

   ```env
   MONGODB_URI=mongodb://mongo:27017/bugtracker
   JWT_SECRET=replace_with_any_long_random_string

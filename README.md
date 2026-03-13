# GIX AI — Deployment Guide

## Project Structure
```
gix-ai/
├── api/
│   └── chat.js          ← Backend: hides your API key
├── public/
│   └── index.html       ← Frontend: the full website
├── vercel.json          ← Vercel config
├── package.json
└── .env.example
```

---

## 🚀 Deploy to Vercel (FREE — Recommended)

### Step 1 — Create accounts
- Sign up at https://vercel.com (free)
- Sign up at https://github.com (free)

### Step 2 — Upload your code to GitHub
1. Go to https://github.com/new → create a repo called `gix-ai`
2. Upload all files from this folder to that repo

### Step 3 — Deploy on Vercel
1. Go to https://vercel.com/new
2. Click **"Import Git Repository"** → select your `gix-ai` repo
3. Click **Deploy** — Vercel auto-detects everything

### Step 4 — Add your API key (SECRET)
1. In Vercel dashboard → your project → **Settings → Environment Variables**
2. Add:
   - Name:  `ANTHROPIC_API_KEY`
   - Value: `sk-ant-api03-xxxxxxxxxxxxxx` ← your actual key
3. Click Save → then go to **Deployments → Redeploy**

### Step 5 — Your site is LIVE!
Vercel gives you a free URL like: `https://gix-ai.vercel.app`
You can also add a custom domain (e.g. `gixai.com`) in Vercel settings.

---

## 🔑 Where to get your Anthropic API Key
1. Go to https://console.anthropic.com
2. Create account → Go to **API Keys**
3. Click **Create Key** → copy it
4. Paste it in Vercel Environment Variables (Step 4 above)

---

## 🌐 Custom Domain (Optional)
1. Buy a domain at Namecheap / GoDaddy / Google Domains
2. In Vercel → Project → Settings → Domains → Add your domain
3. Follow the DNS instructions Vercel shows you

---

## Features in this build
- ✅ API key 100% hidden on server (users never see it)
- ✅ Chat memory (last 20 messages sent for context)
- ✅ Voice input (speech-to-text, Chrome/Edge)
- ✅ Voice output (text-to-speech, auto-speaks AI replies)
- ✅ Futuristic purple/pink/blue animated UI
- ✅ Particle network background
- ✅ Custom cursor
- ✅ Mobile responsive

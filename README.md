# Anime Crypto Gen 🎌⚡
**Free AI Agent — Anime Crypto Art Prompt Generator**

Generate stunning anime crypto art prompts for Midjourney, Stable Diffusion, DALL-E, and Leonardo AI. 100% free, no login required.

---

## 🚀 Deploy to Vercel (Recommended — Fixes CORS)

### Step 1 — Push to GitHub
1. Create a new GitHub repository (e.g. `anime-crypto-gen`)
2. Upload all 4 files maintaining this structure:
```
your-repo/
├── index.html
├── vercel.json
├── api/
│    └── generate.js
└── README.md
```

### Step 2 — Deploy on Vercel
1. Go to [vercel.com](https://vercel.com) → Sign up / Log in with GitHub
2. Click **"Add New Project"**
3. Select your repository → click **Deploy**
4. Done! Your site is live at `https://your-project.vercel.app`

### Step 3 — Use the App
1. Open your Vercel URL
2. A popup will ask for your **Anthropic API Key**
3. Get your free key at [console.anthropic.com](https://console.anthropic.com) → API Keys → Create Key
4. Paste the key → click **Save & Start**
5. Generate unlimited anime crypto art prompts! 🎉

---

## 🆓 Getting a Free Anthropic API Key

1. Go to [console.anthropic.com](https://console.anthropic.com)
2. Click **Sign Up** → register with email → verify
3. In dashboard → click **API Keys** → **+ Create Key**
4. Copy the key (starts with `sk-ant-...`)
5. New accounts get **$5 free credit** — enough for thousands of generations!

---

## 📁 File Structure

| File | Purpose |
|------|---------|
| `index.html` | Main website (UI, chips, sliders, result display) |
| `api/generate.js` | Vercel serverless function — proxies API calls (fixes CORS) |
| `vercel.json` | Vercel routing configuration |
| `README.md` | This guide |

---

## ✨ Features

- 8 character types (Crypto Girl, DeFi Warrior, Blockchain Samurai, etc.)
- 8 crypto tokens + custom token input
- 8 art styles (Cyberpunk, Chibi, Dark Fantasy, Mecha, etc.)
- 8 moods/vibes (To The Moon, Diamond Hands, Bull Run, etc.)
- AI creativity, detail, and length sliders
- Positive prompt, Negative prompt, and Tips tabs
- Copy to clipboard
- Generation history (last 5)
- Ctrl+Enter shortcut to generate
- API key stored safely in browser localStorage
- Fully responsive (mobile & desktop)

---

## 🛠 Tech Stack

- Pure HTML/CSS/JS — no build tools, no npm
- Vercel Serverless Functions (Node.js) for backend proxy
- Claude claude-sonnet-4-20250514 via Anthropic API

---

## ⚠️ Important Notes

- **Never share your API key** or commit it to a public repository
- Each user uses their own API key — your key is never exposed to others
- The `/api/generate.js` proxy keeps CORS working from browser → Anthropic API

---

Made with ❤️ — Free forever

# Mira — AI Customer Support Chatbot (Portfolio Demo)

A customer support assistant for a fictional handcrafted-homeware store, built on the **Claude API**. It answers product, shipping, returns, and order-tracking questions, and captures leads for bulk orders — the exact pattern most small e-commerce businesses need.

**Stack:** Single-file HTML/CSS/JS front end + one Vercel serverless function (no framework, no build step).

```
chatbot-demo/
├── index.html      ← the whole UI + chat logic
└── api/
    └── chat.js     ← serverless proxy that holds your API key
```

---

## Deploy to Vercel (free) in ~10 minutes

### Prerequisites
1. A free account at vercel.com (sign in with GitHub is easiest)
2. An Anthropic API key from console.anthropic.com (Settings → API Keys). You'll need to add a small amount of credit (even $5 lasts a long time for a demo — each chat message costs a fraction of a rupee).

### Option A — GitHub import (recommended)
1. Create a new GitHub repository and push this folder to it.
2. On Vercel: **Add New → Project → Import** your repo. Leave all build settings as default (it's a static site + one function).
3. Before deploying, open **Environment Variables** and add:
   - Name: `ANTHROPIC_API_KEY`
   - Value: your key (starts with `sk-ant-…`)
4. Click **Deploy**. You'll get a live URL like `https://terra-weave-demo.vercel.app`.

### Option B — Vercel CLI
```bash
npm i -g vercel
cd chatbot-demo
vercel                       # follow prompts, accept defaults
vercel env add ANTHROPIC_API_KEY   # paste your key when asked
vercel --prod
```

### Test it
Open the live URL, click a suggested question chip, and confirm Mira replies. If you see the "couldn't reach the assistant" message, the env variable is missing or misspelled — check Vercel → Project → Settings → Environment Variables, then redeploy.

---

## How it works

- The browser sends the conversation history to `/api/chat` (never to Anthropic directly), so **your API key stays server-side**.
- `api/chat.js` validates the request (max 20 messages, max 2,000 chars each — basic abuse protection), adds the system prompt, and forwards it to Claude.
- The system prompt contains all "store knowledge." The model is instructed to treat it as the only source of truth, which keeps answers grounded.

---

## Customize it for a real client (your actual service)

1. **Store knowledge** — edit `SYSTEM_PROMPT` in `api/chat.js` (and the copy in `index.html` if you keep the preview fallback). Replace products, policies, and tone with the client's real details.
2. **Branding** — in `index.html`, change the CSS variables at the top (`--moss`, `--brass`, `--paper`…), the brand name, the assistant's name, and the greeting.
3. **Suggested chips** — edit the four `<button class="chip">` elements to match the client's top questions.
4. **Lead capture** — currently conversational (Mira asks for name/email). For production, add a step in `api/chat.js` that also posts captured leads to a Google Sheet or the client's CRM via webhook.
5. **Embed on a client site** — wrap the chat card in an iframe or convert it to a floating widget (fixed-position button that expands the card).

---

## Cost notes (for client conversations)

- Hosting: ₹0 (Vercel free tier is more than enough for a support widget).
- Claude API: pay-per-use. A typical support exchange costs well under ₹1; a small business doing a few hundred chats/month spends roughly ₹200–500/month. Always verify current pricing at anthropic.com/pricing before quoting a client.

---

## Recording your demo video (2–3 min)

Suggested flow — record with OBS or Windows Game Bar (Win+G):

1. **(0:00–0:20)** Show the live URL loading. One line: "This is Mira, an AI support assistant I built for an e-commerce store using the Claude API."
2. **(0:20–1:20)** Click through 3 chips: products → shipping → returns. Let the answers render on screen.
3. **(1:20–2:00)** Type "I'd like a corporate bulk order of 50 throws" and show Mira collecting name/email — call out the lead-capture behaviour.
4. **(2:00–2:30)** Ask something off-topic ("what's the weather?") to show it politely steers back — clients love seeing the bot stay on-brand.
5. **(2:30–2:50)** Quick flash of the code folder: "Two files, deployed free on Vercel, fully customizable for any business. Typical delivery: 7–10 days."

Keep your mic quality decent, and don't worry about being polished — clear beats fancy.

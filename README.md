# 🧠 AI Playground — Teachable AI & Spark

A single-page web app that teaches kids **how AI learns from data**. Built for the
classroom: simple, visual, and it runs from one `index.html` file — no install, no
accounts. Two AIs live side-by-side as clickable tabs so students can compare them.

## 🤖 Teachable AI (offline, learns only what you teach it)

An AI that starts out knowing **nothing**. It learns **only** from the examples you
give it, then answers new questions by finding the taught example that means the
most-similar thing.

- Runs **100% in the browser** — no API keys, no server, works offline after the first load.
- Uses in-browser sentence **embeddings** (Transformers.js + `all-MiniLM-L6-v2`)
  and **cosine-similarity** nearest-neighbor matching.
- **Teach** question → answer pairs; **Ask** in your own words (different wording still works).
- Every answer shows **which example it matched** and a **confidence score**.
- Great teaching moments: it gets things **confidently wrong** when it wasn't taught,
  and **faithfully repeats wrong answers** you give it on purpose (it trusts the data).
- Save / load your example set as a file, or start over anytime.

The first load downloads a small model (~25 MB) once; the browser caches it afterward.

## ⭐ Spark (cloud AI, powered by Google Gemini)

A kid-safe chat assistant for grades K–8, ported from the AI + Kids project. Unlike the
Teachable AI, Spark already "learned" from huge amounts of text on the internet, so it
needs a connection to think.

- Talks to a **Cloudflare Worker** that keeps the Google Gemini API key **server-side**
  (never in this file or this repo).
- The Worker only answers requests from approved web addresses. To use Spark on a new
  site, add that site's URL to `ALLOWED_ORIGINS` in the Worker and redeploy it.

## Run it

- **Locally:** open `index.html` in a browser. If your browser blocks the model from a
  local file, serve the folder first: `python3 -m http.server 8000`, then visit
  `http://localhost:8000`.
- **Hosted:** enable GitHub Pages (Settings → Pages → Branch: `main` → `/root`).

---

Runs in the browser • No accounts • Teachable AI needs no API keys and works offline.

# 🚀 Quick Start & Hosting Guide

Getting started with Traliran AI Hub is straightforward since there are **no build dependencies or compilation steps required**. You can use the hosted web app directly or deploy your own static instance in seconds.

---

## 1. Using the Hosted Version (Instant Access)

The easiest way to use Traliran AI Hub without setting up local hosting:

👉 **[Open Live App on GitHub Pages](https://traliran.github.io/traliran-ai-hub/)**

1. Open the link above in any modern browser.
2. Navigate to **Settings** (Gear icon).
3. Insert your desired provider's API key (or local endpoint URL like `http://localhost:11434` for Ollama).
4. Start chatting!

---

## 2. Running Locally on Your Machine

Because Traliran AI Hub uses pure HTML/JS/CSS, you don't need `npm` or `yarn`. However, opening `index.html` directly via the `file://` protocol can cause browser restrictions (such as blocked Web Workers or local storage issues).

We recommend serving the files using any simple static HTTP server.

### Option A: Python (Pre-installed on Linux/macOS)
Clone the repository and run Python's built-in HTTP server:

```bash
git clone https://github.com/traliran/traliran-ai-hub.git
cd traliran-ai-hub
python3 -m http.server 8080

```

Open http://localhost:8080 in your browser.

---

## Option B: Caddy (Recommended for clean web servers)

```
caddy file-server --listen :8080
```

## Option C: Node/NPX (If you already have Node installed)

```
npx servor . 8080
```
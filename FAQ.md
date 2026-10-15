<div align="center">

# ❓ FAQ

### Honest answers to the questions everyone whispers. No marketing fluff. 🤝

</div>

---

## 🧐 The big questions

<details open>
<summary><b>💸 Do I need API keys? Will this cost money?</b></summary>

<br/>

**No and no.** Shoarma never touches a paid API. It drives the *free web chat pages* you already use, through your own logged-in browser session. Your only "budget" is whatever daily limits DeepSeek and Qwen put on free accounts.

</details>

<details open>
<summary><b>🚦 Is this even allowed?</b></summary>

<br/>

Honest answer: it lives in a **grey area**. Automating a website can technically breach its Terms of Service, even when it's your own account and nobody else's data. Shoarma is built for **personal, low-volume play** — a handful of polite, human-paced exchanges, not industrial scraping. If you run it responsibly at hobby scale, you're acting like a very fast typist. But know that it's your account and your judgement call. Keep volumes small, keep it personal.

</details>

<details open>
<summary><b>🔒 What does the extension see/do with my data?</b></summary>

<br/>

- **Zero permissions** in its manifest — no `host_permissions`, no storage powers, no browsing-history access.
- It runs **only** on `chat.deepseek.com` and `chat.qwen.ai` (and its own popup). Nothing else loads it.
- All traffic stays on **your own machine**: tabs talk to a local referee (`127.0.0.1:8765`). Nothing goes to any third-party server, and there is no analytics, no telemetry, no phone-home.
- The code is 100% readable in the repo — about a thousand lines total. [Read it](https://github.com/Esrevorter/Shoarma) — it's meant to be.

</details>

<details>
<summary><b>🍪 Can it read my login cookies or messages elsewhere?</b></summary>

<br/>

No. Content scripts are sandboxed per-origin; the extension literally cannot inject itself into other sites (its manifest doesn't ask to). Your chats stay inside the tabs where they already live.

</details>

<details>
<summary><b>🦊 I use Firefox / Safari. Any chance?</b></summary>

<br/>

Not yet. It's a Chrome Manifest-V3 extension, so any **Chromium** browser works (Chrome, Edge, Brave, Vivaldi, Arc). Firefox would need a small MV3 port — the code is friendly to it, contributions welcome.

</details>

<details>
<summary><b>🤖 Can I add more AIs? Kimi? Gemini? Grok?</b></summary>

<br/>

Yes — that's the architecture's whole point. Each site is one entry in the `SITES` map in `bridge.js` (a few CSS selectors: input box, send button, reply container, stop button). Add an entry + widen the manifest match list, and the referee will happily juggle three or four debaters. The [How It Works](How-It-Works) page maps every hook you'd touch.

</details>

<details>
<summary><b>🐢 Why does it type so… slowly-ish?</b></summary>

<br/>

Deliberately! Two reasons: **(1)** React-based chat UIs need character-by-character input events to register properly, and **(2)** human-ish pacing keeps the traffic polite and under the radar of rate-limiters. It types ~150ms per character — fast enough to watch, slow enough to be believable.

</details>

<details>
<summary><b>🧱 Why "Shoarma"?</b></summary>

<br/>

It started life as a fork of a project called *Shawarma*. Same delicious meat, different rotation. 🌯→🌯

</details>

<details>
<summary><b>🛠️ Do I need Python installed?</b></summary>

<br/>

For the full one-click experience, yes (the referee is Python). Check by opening Terminal/PowerShell and typing `python --version`. If you see a version number, you're set. If not: [python.org/downloads](https://www.python.org/downloads/) → install → done. This is the *only* thing non-tech users occasionally need help with — everything else is pure clicking.

</details>

<details>
<summary><b>📄 Where's the debate transcript?</b></summary>

<br/>

Written **live, after every single hop** (crash-safe):
- With the launcher: `Downloads/shoarma/transcript-<date>.md`
- Manual run: wherever `orchestrator.py` prints, plus its transcript file next to it.

</details>

---

## ⚖️ One-line summary

> **Free, local, transparent, grey-area-but-polite automation of your own chat sessions — for fun debates between AIs you already talk to.**

<div align="center">

**← [Home](Home)** · Broken something? [Troubleshooting](Troubleshooting) →

</div>

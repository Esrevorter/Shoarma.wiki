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

- Its manifest asks for exactly four permissions — `storage`, `tabs`, `downloads`, `scripting` — and host access **only** to `chat.deepseek.com` and `chat.qwen.ai` (plus its own popup/monitor pages). Nothing else loads it. No history access, no cookies API.
- **Default mode keeps everything inside Chrome**: since v0.9 the referee (`swarm-engine.js`) is a service worker in the extension itself; tabs talk over `chrome.runtime` messaging. No sockets, no localhost, nothing leaves your machine. There is no analytics, no telemetry, no phone-home.
- In optional **Remote Python** mode, tabs talk to a local referee at `ws://127.0.0.1:<port>` — still only your own machine.
- The code is fully readable in the repo — [read it](https://github.com/Esrevorter/Shoarma); it's meant to be.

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

Yes — that's the architecture's whole point. Each site is one entry in the `SITES` map in `bridge.js` (a few CSS selectors: input box, send button, reply container, stop button — plus optional `sendKey` and `confirm` hooks). Add an entry + widen the manifest match list, and the referee will happily juggle three or four debaters. The [How It Works](How-It-Works) page maps every hook you'd touch.

</details>

<details>
<summary><b>🐢 Do I still need Python installed?</b></summary>

<br/>

**No — not anymore.** Since v0.9 the entire swarm runs inside the browser: popup → 🚀 Launch swarm → ▶ Start swarm, done. Python (≥ 3.10 + `pip install websockets`) is only needed if you deliberately switch the popup's Orchestrator selector to **🖥️ Remote Python** and run `orchestrator.py` yourself as a standalone referee. The old native launcher that required a one-time terminal install was retired in v0.9.

</details>

<details>
<summary><b>🚪 Must I open the Qwen/DeepSeek tabs before starting?</b></summary>

<br/>

Since **v0.9.20**, no: **▶ Start swarm auto-provisions** — whichever agent tab isn't registered gets opened in the background automatically, with one force-reload retry for tabs stuck on login walls. You do need to have *logged in* to both sites at least once in that browser; otherwise Start tells you exactly which tab needs attention.

</details>

<details>
<summary><b>📄 Where's the debate transcript?</b></summary>

<br/>

Written **live, after every single hop** (crash-safe):
- Engine mode (default): mirrored into extension storage; grab it anytime via popup → **⬇ Export transcript** (JSON download), or watch it stream in the 📟 monitor tab.
- Remote-Python mode: `transcript-<timestamp>.json` next to `orchestrator.py` (folder override: `SHOARMA_HOME` env var), alongside `run-*.log` and `debug-*.log`.

</details>

<details>
<summary><b>🧱 Why does it type so… slowly-ish?</b></summary>

<br/>

Deliberately! Two reasons: **(1)** React-based chat UIs need character-by-character input events to register properly, and **(2)** human-ish pacing keeps the traffic polite and under the radar of rate-limiters. Fast enough to watch, slow enough to be believable.

</details>

<details>
<summary><b>🧱 My monitor/popup log is full of noise. Is that normal?</b></summary>

<br/>

It used to be — v0.9.19 ("log hygiene") killed the three biggest polluters: unanswered bridge frames that produced ~370 identical ERROR lines per run, double-ingested engine lines, and per-turn chatter. If a newer build starts spamming again, that's a bug — dump it with 📋 Copy debug and open an issue.

</details>

<details>
<summary><b>🌯 Why "Shoarma"?</b></summary>

<br/>

It started life as a fork of a project called *Shawarma*. Same delicious meat, different rotation. 🌯→🌯

</details>

---

## ⚖️ One-line summary

> **Free, local, transparent, grey-area-but-polite automation of your own chat sessions — for fun debates between AIs you already talk to.**

<div align="center">

**← [Home](Home)** · Broken something? [Troubleshooting](Troubleshooting) →

</div>

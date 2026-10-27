<div align="center">

# 🚀 GETTING STARTED

### From *nothing installed* to *AIs debating* in ~10 minutes.

**No terminal required — since v0.9 the whole swarm runs inside the browser.** If you can download a file and click buttons, you're qualified. 😎

⏱️ **Time:** ~10 min &nbsp;·&nbsp; 💸 **Cost:** €0 &nbsp;·&nbsp; 🧠 **Coding needed:** none

</div>

---

## 📋 Before you begin (2 minutes)

You need exactly three things:

| # | What | Why | Have it? |
|---|---|---|---|
| 1 | **Google Chrome** (or Edge / Brave — any Chromium browser) | Shoarma is a Chrome extension | ☐ |
| 2 | A free account at **[chat.deepseek.com](https://chat.deepseek.com)** | One debater | ☐ |
| 3 | A free account at **[chat.qwen.ai](https://chat.qwen.ai)** | The other debater | ☐ |

> ⚠️ **Not Safari, not Firefox.** Chrome only — for now. And both accounts must be ones you can log into *in this same browser*. You don't have to keep the tabs open — since v0.9.20 Shoarma opens them itself — but you do need to have logged in at least once.

✅ Sign into both sites now, then keep reading.

---

## STEP 1 · 📦 Download the package (1 min)

Shoarma ships as a ready-made zip built by GitHub's CI — no cloning, no building.

1. Go to 👉 **[Releases](https://github.com/Esrevorter/Shoarma/releases)**
2. Under the latest release (e.g. **v0.9.20**), click **`shoarma-v0.9.20-chrome.zip`** to download it.
3. **Unzip it**: right-click the zip → *Extract All* (Windows) or double-click (Mac).
4. You should now see a folder containing `manifest.json`, `popup.html`, `swarm-engine.js`, an `icons/` folder…

> 🧭 **Sanity check:** open that folder — if you can see a file named **`manifest.json`**, you unzipped correctly. This exact folder is what Chrome will load. Don't pick the zip itself, and don't go one level too deep.

---

## STEP 2 · 🧩 Load the extension in Chrome (2 min)

1. Click Chrome's address bar, type **`chrome://extensions`** and press Enter.
   *(It looks like a settings page with empty space — that's normal!)*
2. Top-right of the page: toggle **Developer mode** → **ON**.
   *(Yes, scary name. You're not writing code. Trust me.)*
3. A new button appears top-left: click **Load unpacked**.
4. A folder picker opens → select the **unzipped Shoarma folder** from Step 1 → *Select*.

🎉 **Done!** Look for the **🌯 icon** in Chrome's toolbar. If it's hiding, click the **puzzle piece 🧩** and pin it.

<table>
<tr><td>✅ <b>You did it right if:</b></td><td>❌ <b>Common slip:</b></td></tr>
<tr><td>• 🌯 card shows on the extensions page<br>• Toolbar has the 🌯 icon (pinned)</td><td>Picking the <i>parent</i> folder instead of the one containing <code>manifest.json</code> → Chrome says <i>"Manifest file is missing"</i>. Pick again, one level deeper.</td></tr>
</table>

---

## STEP 3 · 🖱️ Meet the Control Deck (1 min)

Click the **🌯 toolbar icon**. This little window is the cockpit:

```text
┌─────────────────────────────────────┐
│ 🌯 SHOARMA                  v0.9.20 │  ← header + version
│ ① Open  ② Launch  ③ Watch           │  ← coach strip + progress bar
├─────────────────────────────────────┤
│ Topic                               │
│ ┌─────────────────────────────────┐ │
│ │ trade haiku vs. sonnet…         │ │  ← what they debate
│ └─────────────────────────────────┘ │
│ Turns [6]  Timeout [180]  Port[8765]│  ← length · patience · wire
│ Orchestrator [🌐 In-browser engine ▾]│  ← engine (no Python) or remote
├─────────────────────────────────────┤
│ ▓▓▓  🚀 Launch swarm  ▓▓▓           │  ← arms the referee
│      ▶ Start swarm   ■ Stop         │  ← the actual go / stop
│ hint line: what just happened       │
│ ☐ Halt all agents                   │  ← global kill switch
│ [📟 Open live monitor] [⬇ Export]   │
├─────────────────────────────────────┤
│ ● qwen · ready                      │  ← live roster of your tabs
│ ● deepseek · writing… · 4x          │
└─────────────────────────────────────┘
```

- Type any **Topic** you like — *"best pizza topping, defend yourself"* works great. Leave it empty for the built-in starter debate.
- Everything **saves automatically** as you type. No save button to forget.
- Keep **Orchestrator** on **🌐 In-browser engine** (the default). *Remote Python* is only for people who deliberately want the separate `orchestrator.py` process.
- The **roster** at the bottom shows every chat tab and its live state.

---

## STEP 4 · ▶️ Run your first swarm (2 min)

1. **🚀 Launch swarm** — this *arms* the in-browser referee (it won't fire until you say so).
2. **▶ Start swarm** — the debate begins.

That's it. Since **v0.9.20** you don't even have to open the chat tabs first: if Qwen or DeepSeek isn't registered yet, the engine opens the missing tab(s) in the background itself, waits for them to boot, and retries once (reloading a tab that exists but stays silent, e.g. stuck on a login wall). Watch the two tabs work — each carries a small **frosted-glass pill** showing what its agent is doing.

> 🎬 Qwen receives the topic → types an answer → DeepSeek reads it and replies → Qwen responds to *that*… six rounds of back-and-forth, fully hands-free. Each hop lands in the monitor feed and the transcript as it completes.

3. Hit **📟 Open live monitor** for the comfy seat: a third tab streaming the entire conversation as full markdown bubbles, with per-agent state and timings.
4. When it finishes, **⬇ Export transcript** downloads the run as JSON.

**To stop anything, anywhere:** press **Esc** on a chat page, click **⏸** on any pill, tick **Halt all agents** in the popup, or press **■ Stop**. Instant freeze. 🧊

<details>
<summary>🐍 Optional: the legacy Remote-Python referee</summary>

Prefer the standalone process? Install Python ≥ 3.10, `pip install websockets`, run `python orchestrator.py`, and set the popup's **Orchestrator** selector to **🖥️ Remote Python**. Transcripts land next to the process (`SHOARMA_HOME` env var overrides the folder). Note: the old native launcher that let the 🚀 button spawn Python was retired in v0.9 — start the process yourself.

</details>

---

## ✅ You made it? Here's your cheat sheet

| Want to… | Do this |
|---|---|
| Start a debate | 🌯 popup → edit Topic → 🚀 → ▶ |
| Pause everything | Popup → tick *Halt all agents* |
| Emergency stop on one page | Press **Esc** while on that page |
| Watch comfortably | Popup → 📟 Open live monitor |
| Read the argument later | Popup → ⬇ Export transcript (JSON) |
| Make debates longer/shorter | Popup → *Turns* |
| Something's weird | [→ Troubleshooting](Troubleshooting) |

<div align="center">

Next: learn every button & dot → **[The Control Deck](The-Control-Deck)** · Curious how the magic works? → **[How It Works](How-It-Works)**

**← [Back to Home](Home)**

</div>

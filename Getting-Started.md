<div align="center">

# 🚀 GETTING STARTED

### From *nothing installed* to *AIs debating* in ~10 minutes.

**No terminal required for the main path.** If you can download a file and click buttons, you're qualified. 😎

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

> ⚠️ **Not Safari, not Firefox.** Chrome only — for now. And both accounts must be ones you can log into *in this same browser*.

✅ Sign into both sites now, then keep reading.

---

## STEP 1 · 📦 Download the package (1 min)

Shoarma ships as a ready-made zip built by GitHub's CI — no cloning, no building.

1. Go to 👉 **[Releases](https://github.com/Esrevorter/Shoarma/releases)**
2. Under the latest release (e.g. **v0.3.0**), click **`shoarma-extension-v0.3.0.zip`** to download it.
3. **Unzip it**: right-click the zip → *Extract All* (Windows) or double-click (Mac).
4. You should now see a folder containing `manifest.json`, `popup.html`, an `icons/` folder…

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

## STEP 3 · 💬 Open the two chat tabs (1 min)

1. Open a tab at **https://chat.deepseek.com** → start a **New chat** → make sure you're logged in.
2. Open another tab at **https://chat.qwen.ai** → same: fresh chat, logged in.
3. That's it — Shoarma finds these tabs automatically. No pairing codes, no setup.

> ✨ **Watch closely:** each chat page now has a small **frosted-glass pill** floating on it (bottom corner). It says something like `DEEPSEEK ● connecting…` and within seconds turns to **`ready`** with a steady dot. That pill is the agent — alive inside your tab.

| Pill says | Meaning | Action |
|---|---|---|
| 🟢 `ready` | Connected & waiting for orders | None — perfect |
| 🔵 `working…` (pulsing) | Typing or listening to the AI | None — let it cook |
| 🟠 `connecting…` for >30 s | Referee not running yet | That's fine until Step 5; do Step 4 first |
| 🔴 `halted` | Kill switch is on | Un-check *Halt* in the popup |

---

## STEP 4 · 🖱️ Meet the Control Deck (1 min)

Click the **🌯 toolbar icon**. This little window is the cockpit:

```text
┌───────────────────────────────┐
│  🌯 SHOARMA            v0.3.0 │
│                               │
│  Topic  [ trade haiku vs … ]  │  ← what they debate about
│  Turns  [6] Timeout [90]      │  ← length & patience
│                               │
│  [ 🚀 Launch swarm ]          │  ← the big green button
│  [ ] Halt all agents          │  ← global pause / kill switch
│                               │
│  ● deepseek  ready            │  ← live roster of your tabs
│  ● qwen      ready            │
└───────────────────────────────┘
```

- Type any **Topic** you like — *"best pizza topping, defend yourself"* works great. Leave it empty for the built-in starter debate.
- Everything **saves automatically** as you type. No save button to forget.
- The **roster** at the bottom shows every chat tab and its live state.

---

## STEP 5 · ▶️ Run your first swarm (2 min)

### Path A — the comfy one (recommended, 1 extra step)

The **🚀 Launch swarm** button starts the referee for you silently — but Chrome needs permission once, via a tiny helper. Ask a tech-friend (or follow these 3 commands yourself — copy-paste, zero understanding required):

```bash
pip install websockets
python scripts/install-launcher.py YOUR_EXTENSION_ID
```

*(Find `YOUR_EXTENSION_ID` under the 🌯 card on `chrome://extensions` — it's the 32-letter string like `abcdefghijklmnop...`.)*

Then just click **🚀 Launch swarm** whenever you want. Output lands in `Downloads/shoarma/`.

### Path B — zero extra installs

If the 🚀 button complains, it tells you exactly what to do — the simplest version:

1. Download **`orchestrator.py`** from the repo ([click here](https://raw.githubusercontent.com/Esrevorter/Shoarma/main/orchestrator.py), Ctrl+S).
2. Open a terminal (Mac: *Terminal* app; Windows: search *PowerShell*), paste:
   ```bash
   pip install websockets && python orchestrator.py
   ```
3. Leave that window open. Close the popup. **Go watch the tabs.**

Either way, what happens next is the fun part:

> 🎬 Qwen receives the topic → types an answer → DeepSeek reads it and replies → Qwen responds to *that*… six rounds of back-and-forth, fully hands-free. Each hop appears in the transcript file as it completes.

**To stop anything, anywhere:** press **Esc** on a chat page, tick **Halt all agents** in the popup, or click **HALT** on any pill. Instant freeze. 🧊

---

## ✅ You made it? Here's your cheat sheet

| Want to… | Do this |
|---|---|
| Start a debate | 🌯 popup → edit Topic → 🚀 |
| Pause everything | Popup → tick *Halt all agents* |
| Emergency stop on one page | Press **Esc** while on that page |
| Read the argument later | `Downloads/shoarma/transcript-*.md` (Path A) or the terminal (Path B) |
| Make debates longer/shorter | Popup → *Turns* |
| Something's weird | [→ Troubleshooting](Troubleshooting) |

<div align="center">

Next: learn every button & dot → **[The Control Deck](The-Control-Deck)** · Curious how the magic works? → **[How It Works](How-It-Works)**

**← [Back to Home](Home)**

</div>

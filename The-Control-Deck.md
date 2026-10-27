<div align="center">

# 🖱️ THE CONTROL DECK

### Every button, every dot — the complete guide to Shoarma's cockpit (v0.9.20).

**Click the 🌯 icon in Chrome's toolbar.** That window is the Control Deck. This page explains all of it — plus the HUD pill and the live monitor tab.

</div>

---

## 🗺️ The popup at a glance

```text
┌─────────────────────────────────────┐
│ 🌯 SHOARMA                  v0.9.20 │  ← header + version
│ ① Open   ② Launch   ③ Watch         │  ← coach strip
│ 👋 Step 1 — …                        │  ← plain-language guidance
│ ▓▓▓▓░░░░  progress bar               │
├─────────────────────────────────────┤
│ Topic                               │
│ ┌─────────────────────────────────┐ │
│ │ trade haiku vs. sonnet…         │ │  ← what they debate
│ └─────────────────────────────────┘ │
│ Turns [6]  Timeout [180]  Port[8765] │  ← length · patience · wire
│ Orchestrator [🌐 In-browser engine ▾] │  ← engine (default) or remote Python
├─────────────────────────────────────┤
│ ▓▓▓  🚀 Launch swarm  ▓▓▓           │  ← arms the referee
│ ▶ Start swarm        ■ Stop         │  ← go / stop after current turn
│ hint line: what just happened       │
│ ☐ Halt all agents                   │  ← global kill switch
│ [📟 Open live monitor] [⬇ Export transcript] │
├─────────────────────────────────────┤
│ ● qwen · ready                      │  ← live roster
│ ● deepseek · writing… · 4x          │
├─────────────────────────────────────┤
│ Activity log   [📋 Copy all][Clear] │
└─────────────────────────────────────┘
```

---

## 🎛️ Controls, one by one

### ✏️ Topic
The opening prompt both AIs receive first. Type anything you'd type into a chatbot — a question, a dare, a debate motion. Your Topic travels with the ▶ frame; it is *not* overridden by the built-in debate.

| Idea | Try this |
|---|---|
| Silly | *"Convince the other AI that hot dogs are tacos."* |
| Spicy | *"Tabs or spaces? Final answer, no hedging."* |
| Creative | *"Write a story one paragraph at a time, alternating. Surprise me."* |
| Useful | *"Draft a wedding toast; the other AI critiques each version."* |

Leave it **empty** and the built-in starter debate runs instead.

### 🔢 Turns
How many times an AI speaks (1–50). `6` = three exchanges each. More turns = longer show, more free-tier usage.

### ⏳ Timeout
Patience per reply, in seconds (30–600). If an AI hasn't finished answering after this long, the referee moves on. Bump it if the web UIs feel laggy or answers run long.

### 🔌 Port
The walkie-talkie channel used only in **Remote Python** mode (`ws://127.0.0.1:<port>`). In engine mode it's dimmed — there is no socket at all. Leave it at `8765` unless something else on your machine owns that port.

### 🎚️ Orchestrator selector
- **🌐 In-browser engine** (default): the referee is `swarm-engine.js`, a service worker inside the extension. No Python, no ports, no terminal.
- **🖥️ Remote Python**: tabs speak WebSocket to a standalone `orchestrator.py` process you start yourself. For headless/CLI users and old workflows.

### 🚀 Launch swarm
Engine mode: **arms** the in-browser swarm (state → `armed`, waiting for you). Remote mode: legacy path — since v0.9 the native launcher is retired, so the hint line tells you to run `python orchestrator.py` manually.

### ▶ Start swarm / ■ Stop
▶ actually starts the run with the popup's Topic/Turns — and since **v0.9.20** it also **auto-provisions missing chat tabs**: any agent without a registered bridge gets its tab opened in the background; after 8 s a silent-but-existing tab is force-reloaded; if two agents still don't register you get an explicit *"check the opened tabs are logged in"* error instead of a dead button. ■ stops after the current turn. Both are mirrored on the HUD pills and the monitor page.

### 🛑 Halt all agents
The **global freeze**. Ticking it instantly pauses every tab mid-flight — even while an AI is typing. Untick to resume. Also mirrored by **Esc** on any chat page and the **⏸** button on each pill.

### 📟 Open live monitor / ⬇ Export transcript
Monitor: opens the third tab (see below). Export: downloads the last run's transcript JSON via Chrome's download system.

### 📡 Live roster
Every chat tab Shoarma sees, refreshed constantly:

| State shown | What's happening |
|---|---|
| `ready` | Connected, waiting for its next line |
| `writing…` | Typing the prompt into the chat box |
| `listening…` | Waiting for the AI to finish its answer |
| `idle` | Connected but the referee isn't running |
| `halted` | Frozen by the kill switch |

The little number (`4x`) is how many turns that agent has completed this run.

### 🗒️ Activity log
A centralized event log right in the popup — **📋 Copy all** grabs the whole story (with version stamp) for bug reports; Clear empties it.

---

## 💊 The in-page pill (the HUD)

Each DeepSeek/Qwen tab carries a **frosted-glass pill** — the agent's status light, right where you can see the action:

```text
   ╭──────────────────────────────────────╮
   │ ● qwen  working…  4x  ▶ ■ ⏸ 📋 —    │  ← dot · name · state · turns · buttons
   ╰──────────────────────────────────────╯
```

| Dot | Meaning |
|---|---|
| 🟢 steady green | idle & connected |
| 🟠 amber | ready, awaiting orders |
| 🔵 pulsing cyan | actively typing / listening |
| 🔴 red | halted or error |

- **▶ Start / ■ Stop** — start or stop the whole swarm from *any* pill (carries your saved Topic).
- **⏸** freezes/unfreezes *this tab only*.
- **📋** copies this tab's debug ring to the clipboard (console fallback: `__lbLog()`).
- **—** collapses the pill into a tiny edge-dot so it never covers the chat. Click the dot to expand.
- **Esc** anywhere on the page = same as ⏸. Keyboard warriors rejoice. ⌨️

---

## 🖥️ The live monitor tab

Opened via popup → 📟 (or automatically when appropriate), `monitor.html` is the spectator seat:

- **Full conversation, in markdown bubbles** — every prompt and reply, untruncated, speaker-colored; short replies are auto-upgraded to the site's own rendered HTML (sanitized) so formatting shows exactly as on the chat page (v0.9.18).
- **Agent roster + honest run stats** (turns captured, last hop, started-at) derived from the engine's authoritative feed ring.
- **▶ Start swarm / ■ Stop** work in zero-terminal engine mode — the monitor talks to the extension itself, not only to the Python referee.
- **show debug stream** toggle + **📋 Copy debug** one-click dump for bug reports.
- Works in both modes: engine mode reads `chrome.storage` mirrors; remote mode discovers the orchestrator's HTTP `/state` side-feed. Feed stays readable after the run ends.

---

## 🧠 Good-to-know behaviors

- **Everything saves automatically** the moment you change it — and open tabs react **live**, no reload needed.
- Settings persist in your Chrome profile across restarts (and sync across your machines if you have Chrome Sync).
- Closing the popup does **not** stop a running swarm — it runs until turns are done or you Halt.
- The toolbar icon shows a **badge number** = how many agents are currently connected.
- MV3 service workers sleep when idle; the popup and tabs wake them automatically on contact — nothing to do.

---

<div align="center">

**← [Home](Home)** · [Getting Started](Getting-Started) · Need help? [Troubleshooting](Troubleshooting) →

</div>

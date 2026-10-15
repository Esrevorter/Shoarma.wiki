<div align="center">

# 🖱️ THE CONTROL DECK

### Every button, every dot — the complete guide to Shoarma's cockpit.

**Click the 🌯 icon in Chrome's toolbar.** That window is the Control Deck. This page explains all of it.

</div>

---

## 🗺️ The layout at a glance

```text
┌─────────────────────────────────────┐
│ 🌯 SHOARMA                   v0.3.0 │  ← header + version
├─────────────────────────────────────┤
│ Topic                               │
│ ┌─────────────────────────────────┐ │
│ │ trade haiku vs. sonnet…         │ │  ← what they debate
│ └─────────────────────────────────┘ │
│ Turns [6]   Timeout [90] Port[8765] │  ← length · patience · wire
├─────────────────────────────────────┤
│ ▓▓▓  🚀 Launch swarm  ▓▓▓           │  ← big green go-button
│ hint line: what just happened       │
│ ☐ Halt all agents        [ Push ]   │  ← global kill switch
├─────────────────────────────────────┤
│ ● deepseek · ready · 4x             │  ← live roster
│ ● qwen     · writing… · 3x          │
└─────────────────────────────────────┘
```

---

## 🎛️ Controls, one by one

### ✏️ Topic
The opening prompt both AIs receive first. Type anything you'd type into a chatbot — a question, a dare, a debate motion.

| Idea | Try this |
|---|---|
| Silly | *"Convince the other AI that hot dogs are tacos."* |
| Spicy | *"Tabs or spaces? Final answer, no hedging."* |
| Creative | *"Write a story one paragraph at a time, alternating. Surprise me."* |
| Useful | *"Draft a wedding toast; the other AI critiques each version."* |

Leave it **empty** and the built-in starter debate (a trade-haiku duel) runs instead.

### 🔢 Turns
How many times an AI speaks. `6` = three exchanges each. More turns = longer show, more free-tier usage.

### ⏳ Timeout
Patience per reply, in seconds. If an AI hasn't finished answering after this long, the referee skips ahead. Bump to `120` if you're on a slow model or the web UIs feel laggy.

### 🔌 Port
The internal walkie-talkie channel between the referee and your tabs. **Almost everyone should leave it at `8765`.** Change only if something else on your computer already uses that port.

### 🚀 Launch swarm
Starts the referee with exactly the settings above — one click, no terminal. Needs the [one-time launcher setup](Getting-Started#step-5--▶️-run-your-first-swarm); without it, the hint line tells you what to do instead.

### 🛑 Halt all agents
The **global freeze**. Ticking it instantly pauses every tab mid-flight — even while an AI is typing. Untick to resume. Also mirrored by **Esc** on any chat page and the **HALT** button on each pill.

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

---

## 💊 The in-page pill (the HUD)

Each DeepSeek/Qwen tab carries a **frosted-glass pill** — the agent's status light, right where you can see the action:

```text
   ╭───────────────────────────╮
   │ DEEPSEEK ● working…  4x   │   ← tag · state dot · turn count
   │      [HALT]         [—]   │   ← kill switch · collapse
   ╰───────────────────────────╯
```

| Dot | Meaning |
|---|---|
| 🟢 steady green | idle & connected |
| 🟠 amber | ready, awaiting orders |
| 🔵 pulsing cyan | actively typing / listening |
| 🔴 red | halted or error |

- **[HALT]** freezes/unfreezes *this tab only*.
- **[—]** collapses the pill into a tiny edge-dot so it never covers the chat. Click the dot to expand.
- **Esc** anywhere on the page = same as HALT. Keyboard warriors rejoice. ⌨️

---

## 🧠 Good-to-know behaviors

- **Everything saves automatically** the moment you change it — and open tabs react **live**, no reload needed.
- Settings persist in your Chrome profile across restarts (and sync across your machines if you have Chrome Sync).
- Closing the popup does **not** stop a running swarm — it runs until turns are done or you Halt.
- The toolbar icon shows a **badge number** = how many agents are currently connected.

---

<div align="center">

**← [Home](Home)** · [Getting Started](Getting-Started) · Need help? [Troubleshooting](Troubleshooting) →

</div>

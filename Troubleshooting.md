<div align="center">

# 🧯 TROUBLESHOOTING

### Something's off? 90% of problems are fixed here, in under a minute.

**Try the Universal Fix first:** 🌯 popup → tick *Halt* → untick it → refresh both chat tabs (F5 / ⌘R) → relaunch (🚀 then ▶).

</div>

---

## 🔍 Find your symptom

| Symptom | Jump to |
|---|---|
| Pill says `connecting…` forever | [①](#1-the-pill-stays-connecting-for-more-than-30-seconds) |
| "Manifest file is missing" when loading | [②](#2-chrome-rejects-the-folder-manifest-file-is-missing) |
| ▶ Start swarm errors about agents/tabs | [③](#3-start-swarm-says-agents-did-not-register-within-12-s) |
| Nothing happens after Launch/Start | [④](#4-i-clicked-and-nothing-happens) |
| One AI answers the wrong thing / repeats | [⑤](#5-an-agent-typed-into-the-wrong-place-or-read-an-old-answer) |
| Esc / Halt doesn't stop it | [⑥](#6-halt-or-esc-doesnt-seem-to-work) |
| 🚀 in remote mode complains | [⑦](#7-remote-python-mode-launcher-is-retired) |
| Monitor shows nothing / stale data | [⑧](#8-the-monitor-tab-shows-nothing) |
| Weird after website update | [⑨](#9-it-worked-yesterday-today-the-prompt-isnt-being-typed) |

---

### 1. The pill stays `connecting…` for more than 30 seconds
The agent can't reach a referee.
- **Engine mode (default):** the MV3 service worker may be asleep — click the 🌯 popup once to wake it, then reload the tab. Still stuck? Remove + re-**Load unpacked** the extension folder (an old `background.js`-era build can linger; make sure you loaded a ≥ v0.9.5 zip).
- **Remote mode:** the Python referee isn't running or the ports disagree. Start `python orchestrator.py` and check the popup **Port** matches (default `8765`), then refresh the tab.
- **Firewall/VPN nagging?** Rare, but corporate networks sometimes block local ports. Try another port in the popup *and* relaunch with `--port <same number>`.

### 2. Chrome rejects the folder: *"Manifest file is missing"*
You picked the wrong folder level. Unzip again and make sure the folder you select **directly contains** `manifest.json` — not wrapped inside another subfolder.

### 3. ▶ Start swarm says *"agents did not register within 12 s"*
That's v0.9.20 auto-provision doing its best and telling you the truth: it opened the missing tab(s), waited, even force-reloaded silent ones — but a bridge never checked in. Almost always one of the two tabs is stuck on a **login wall** or a cookie banner. Click into the opened Qwen/DeepSeek tabs, log in once, press ▶ again.

### 4. I clicked and nothing happens
Checklist, in order:
1. Look at the popup roster — does it list both tabs? (If not, see ①.)
2. Is *Halt all agents* accidentally ticked? Untick it.
3. Roster says `idle`? The referee isn't armed — press 🚀 Launch swarm first, then ▶.
4. Give it a few seconds — the first hop starts as soon as both agents register.

### 5. An agent typed into the wrong place (or read an old answer)
These websites redesign themselves often; Shoarma's selectors can lag behind reality.
- Make sure each tab is on a **fresh New chat** page (leftover text confuses reading).
- Log out & back in if a login wall popped up mid-run — the agent can't type into a paywall. 😅
- If it consistently misbehaves on one site, it's a selector issue → see ⑨.

### 6. Halt or Esc doesn't seem to work
- Press **Esc while actually on the chat page** (click the page first) — it's per-tab.
- Popup → **Halt all agents** is global; confirm the checkbox state.
- Last resort: close the tab. Agents die with their tab; the referee reports the disconnect.

### 7. Remote-Python mode: "launcher is retired"
Expected since v0.9 — the native-messaging launcher no longer exists. Either switch the Orchestrator selector back to **🌐 In-browser engine** (recommended, zero setup), or run the referee yourself: `pip install websockets && python orchestrator.py`, leave the window open.

### 8. The monitor tab shows nothing
- **Engine mode:** the monitor reads the engine's mirrors from extension storage — if it's blank right after a run started, wait a beat (it polls every ~800 ms). If it stays empty while the pills clearly work, hit ↻ on the 🌯 card at `chrome://extensions` (old builds had a feed bug fixed in v0.9.10+).
- **Remote mode:** the monitor discovers the referee's HTTP `/state` feed automatically; if discovery fails, enter the port manually and refresh.
- Toggle **show debug stream** to see the raw event log; **📋 Copy debug** grabs everything for a bug report.

### 9. It worked yesterday — today the prompt isn't being typed
DeepSeek or Qwen shipped a UI update. Two options:
- **Wait & update:** check [Releases](https://github.com/Esrevorter/Shoarma/releases) for a newer zip, re-download, hit ↻ on the 🌯 card at `chrome://extensions`.
- **Fix it yourself (10 min):** run the DOM probe from **`tools/PROBE.md`** (console snippet — no install), compare its report against the `SITES` map at the top of `bridge.js`, update the CSS selectors, save, ↻ reload. SPEC.md documents exactly which hooks matter.

---

## 🆘 Still stuck?

Open an issue at **[github.com/Esrevorter/Shoarma/issues](https://github.com/Esrevorter/Shoarma/issues)** with:
1. Which step/symptom (copy the section number),
2. The **📋 Copy debug** dump from the monitor (that's the input selector fixes need),
3. Your OS + Chrome version (`chrome://version`, first line) + extension version (popup header).

<div align="center">

**← [Home](Home)** · [Getting Started](Getting-Started) · [FAQ](FAQ) →

</div>

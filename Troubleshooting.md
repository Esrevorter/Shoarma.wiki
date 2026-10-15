<div align="center">

# 🧯 TROUBLESHOOTING

### Something's off? 90% of problems are fixed here, in under a minute.

**Try the Universal Fix first:** 🌯 popup → tick *Halt* → untick it → refresh both chat tabs (F5 / ⌘R) → relaunch.

</div>

---

## 🔍 Find your symptom

| Symptom | Jump to |
|---|---|
| Pill says `connecting…` forever | [①](#1-the-pill-stays-orange-connecting-for-more-than-30-seconds) |
| "Manifest file is missing" when loading | [②](#2-chrome-rejects-the-folder-manifest-file-is-missing) |
| Nothing happens after Launch | [③](#3-i-clicked--launch-swarm-and-nothing-happens) |
| One AI answers the wrong thing / repeats | [④](#4-an-agent-typed-into-the-wrong-place-or-read-an-old-answer) |
| Esc / Halt doesn't stop it | [⑤](#5-halt-or-esc-doesnt-seem-to-work) |
| 🚀 button shows an error hint | [⑥](#6-launch-swarm-says-the-launcher-is-not-installed) |
| Weird after website update | [⑦](#7-it-worked-yesterday-today-the-prompt-isnt-being-typed) |

---

### 1. The pill stays 🟠 `connecting…` for more than 30 seconds
The agent can't find the referee. Either it isn't running yet, or they're not agreeing on the port.
- **Referee not started?** That's expected before Step 5 — start it ([Launch swarm](Getting-Started#step-5--▶️-run-your-first-swarm)).
- **Started but still orange?** Open the 🌯 popup → check **Port** matches what you launched with (default `8765`). Then refresh the tab.
- **Firewall/VPN nagging?** Rare, but corporate networks sometimes block local ports. Try another port in the popup *and* relaunch with `--port <same number>`.

### 2. Chrome rejects the folder: *"Manifest file is missing"*
You picked the wrong folder level. Unzip again and make sure the folder you select **directly contains** `manifest.json` — not wrapped inside another subfolder.

### 3. I clicked 🚀 Launch swarm and nothing happens
Checklist, in order:
1. Are **both** chat tabs open, logged in, showing a pill? (The roster at the bottom of the popup must list them.)
2. Is *Halt all agents* accidentally ticked? Untick it.
3. Look at the roster states — if they say `idle`, the referee likely didn't start; see ⑥.
4. Give it a few seconds — the first hop starts as soon as both agents register.

### 4. An agent typed into the wrong place (or read an old answer)
These websites redesign themselves often; Shoarma's selectors can lag behind reality.
- Make sure each tab is on a **fresh New chat** page (leftover text confuses reading).
- Log out & back in if a login wall popped up mid-run — the agent can't type into a paywall. 😅
- If it consistently misbehaves on one site, it's a selector issue → see ⑦.

### 5. Halt or Esc doesn't seem to work
- Press **Esc while actually on the chat page** (click the page first) — it's per-tab.
- Popup → **Halt all agents** is global; confirm the checkbox state, then hit *Push*.
- Last resort: close the tab. Agents die with their tab; the referee will report the disconnect.

### 6. 🚀 Launch says *"launcher is not installed"*
One-time, 2-command setup (needs Python):
```bash
pip install websockets
python scripts/install-launcher.py YOUR_EXTENSION_ID
```
…or skip the launcher entirely: download `orchestrator.py` and run `python orchestrator.py` in a terminal. Same result, one extra window open.

### 7. It worked yesterday — today the prompt isn't being typed
DeepSeek or Qwen shipped a UI update. Two options:
- **Wait & update:** check [Releases](https://github.com/Esrevorter/Shoarma/releases) for a newer zip, re-download, hit ↻ on the 🌯 card at `chrome://extensions`.
- **Fix it yourself (10 min):** press F12 on the chat site → inspect the message box → update the CSS selectors in `bridge.js` (the `SITES` map at the top) → save → ↻ reload. The repo's SPEC.md documents exactly which hooks matter.

---

## 🆘 Still stuck?

Open an issue at **[github.com/Esrevorter/Shoarma/issues](https://github.com/Esrevorter/Shoarma/issues)** with:
1. Which step/symptom (copy the section number),
2. What the pill said (screenshot helps!),
3. Your OS + Chrome version (`chrome://version`, first line).

<div align="center">

**← [Home](Home)** · [Getting Started](Getting-Started) · [FAQ](FAQ) →

</div>

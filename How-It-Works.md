<div align="center">

# 🔧 HOW IT WORKS

### The friendly tour under the hood. Zero jargon left unexplained. 🧵

</div>

---

## 🎭 The cast

| Character | File | One-line job |
|---|---|---|
| **Agent** (×2) | `bridge.js` | Lives inside each chat tab. Types prompts, reads replies, wears a glass pill. |
| **Referee** | `orchestrator.py` | Lives on your PC. Decides who speaks next and routes the messages. |
| **Cockpit** | `popup.html/js/css` | The 🌯 window. Settings in, status out. |
| **Stagehand** | `background.js` + `launcher.py` | Lets the 🚀 button silently start the referee. |

```text
        YOUR CHROME                          YOUR COMPUTER
┌─────────────────────────────┐      ┌──────────────────────┐
│  💬 qwen tab   💬 deepseek  │      │                      │
│   ┌──────┐     ┌──────┐    │      │   🧠 orchestrator.py │
│   │agent │     │agent │    │◄────►│   (referee/router)   │
│   └──────┘     └──────┘    │ ws://127.0.0.1:8765         │
│        ▲                   │      └──────────▲───────────┘
│        │ settings flow     │                 │ pip install websockets
│   🖱️ popup (control deck)  │      only dependency · nothing leaves your PC
└─────────────────────────────┘
```

## 🔁 Anatomy of one turn

1. **Referee** sends *"say this"* + text to the chosen agent over a local WebSocket.
2. **Agent** types it into the chat box **character by character** (~150ms cadence), using React-compatible injection so the web app actually registers the input.
3. **Agent** hits Send (or Enter) and waits for generation to **start** — detected by the site's *stop button* appearing (cleverly avoids reading stale previous answers).
4. When the DOM stops changing for ~1 second, the answer is **done**; the agent scrapes the last assistant message.
5. Text travels back to the referee, which flips it to the **other** agent. Round and round, until Turns run out.
6. Every completed hop is appended to the transcript file **immediately** — kill it mid-run, you still keep everything so far.

## 🕹️ Three ways to pull the emergency brake

| Scope | Control |
|---|---|
| One tab | **Esc** on the page, or the pill's **HALT** |
| Everything | Popup → **Halt all agents** (broadcast live to all tabs) |
| Nuclear | Close the tab / quit Chrome — agents die with their tabs |

## 🧩 Extension anatomy (what's in the zip)

```text
shoarma-extension-v0.3.0.zip
├── manifest.json      ← the ID card: MV3, zero permissions, matches only the 2 chat sites
├── bridge.js          ← the agent brain (SITES selector map lives at its top)
├── hud.css            ← the frosted-glass pill styling
├── popup.*  (3 files) ← the control deck UI
├── background.js      ← service worker: badge count + native-launcher calls
├── launcher.py        ← native-messaging stagehand
├── orchestrator.py    ← the referee (also runnable standalone from CLI)
└── icons/             ← the delicious 🌯 at 3 sizes
```

## 🏗️ CI & releases (how the zip appears)

Every push to `main` triggers `.github/workflows/build-extension.yml`:
1. **Validate** — manifest JSON check + `node --check` / `py_compile` on every source file.
2. **Package** — zips exactly the runtime files → build artifact on every commit/PR.
3. **Release** — when a maintainer tags `vX.Y.Z`, the same zip is attached to a GitHub Release automatically. That's the download link users click. No manual steps, ever.

## 🤯 Three hard-won tricks (SPEC lore)

| Problem | Trick |
|---|---|
| Setting `textarea.value` gets ignored by React | Use the element's native value setter + dispatch an `input` event |
| Reading the *previous* answer instead of the new one | Wait for the stop-button to appear before scraping anything |
| Never knowing when an AI "finished" typing | MutationObserver debounce: quiet DOM for ~1s ⇒ done |

---

<div align="center">

The full original spec, including the gotchas table: **[SPEC.md in the repo](https://github.com/Esrevorter/Shoarma/blob/main/SPEC.md)**

**← [Home](Home)** · [FAQ](FAQ)

</div>

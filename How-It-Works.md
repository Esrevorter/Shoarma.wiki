<div align="center">

# 🔧 HOW IT WORKS

### The friendly tour under the hood (v0.9.20). Zero jargon left unexplained. 🧵

</div>

---

## 🎭 The cast

| Character | File | One-line job |
|---|---|---|
| **Agent** (×2) | `bridge.js` | Lives inside each chat tab. Types prompts, reads replies, wears a glass pill. Speaks to whichever referee is configured. |
| **Referee — default** | `swarm-engine.js` | A Chrome **service worker inside the extension** (since v0.9). Decides who speaks next and routes the messages. No Python, no sockets. |
| **Referee — optional** | `orchestrator.py` | Standalone process for "Remote Python" mode: same protocol over `ws://127.0.0.1:<port>`, plus an HTTP `/state` side-feed for the monitor. |
| **Cockpit** | `popup.html/js/css` | The 🌯 window. Settings in, status out, arm/start/stop buttons. |
| **Spectator seat** | `monitor.html/js/css` | Third tab: live full-text conversation, roster, debug stream, copy-dump. |

```text
        YOUR CHROME  (default: everything stays inside the browser)
┌───────────────────────────────────────────────┐
│  💬 qwen tab   💬 deepseek tab                 │
│   ┌──────┐      ┌──────┐                      │
│   │bridge│      │bridge│  chrome.runtime msgs │
│   └──┬───┘      └───┬──┘                      │
│      ▼              ▼                         │
│   ┌────────────────────────────┐              │
│   │ swarm-engine.js            │  turn cap,   │
│   │ (MV3 service worker)       │  A↔B routing,│
│   │ mirrors → chrome.storage   │  transcript  │
│   └──────────┬─────────────────┘              │
│              ▼                                │
│      📟 monitor tab (reads storage mirrors)   │
└───────────────────────────────────────────────┘

   OPTIONAL "Remote Python" MODE instead:
   bridge.js ⇄ ws://127.0.0.1:8765 ⇄ orchestrator.py
```

The bridge picks its transport from the popup's **Orchestrator** setting (`chrome.storage.sync.bridgeMode`, default `engine`). Engine mode never opens a socket at all.

## 🔁 Anatomy of one turn

1. **Referee** sends *"say this"* + text to the chosen agent (runtime message in engine mode; JSON frame over WebSocket in remote mode).
2. **Agent** types it into the chat box **character by character**, using React-compatible injection (native value setter + `input` events, fiber probes) so the web app actually registers the input.
3. **Agent** submits: click the Send button, or the site's declared shortcut — DeepSeek needs **Ctrl+Enter** (`sendKey`), plain Enter just inserts a newline there. Handler-signature sniffing (`detectEnterCombo`) double-checks before guessing.
4. **Agent** waits for generation to **start** — detected by the stop button appearing *or* a new assistant bubble materializing (Qwen has no reliable Stop button).
5. When the DOM goes quiet (~1 s debounce), the answer is **done**; the agent scrapes the last assistant bubble — walking **open shadow roots**, rejecting user-role bubbles (echo guard), filtering UI chrome words ("I prefer this response"), and re-checking truncated captures once.
6. Text travels back to the referee, which flips it to the **other** agent. Strict A↔B alternation until the Turns budget runs out.
7. Every hop is mirrored into the transcript immediately (engine: `chrome.storage.local`; Python: written to disk after every hop) — kill it mid-run, you still keep everything so far.

## 🩹 Self-healing behaviors worth knowing

| Failure mode | Defense |
|---|---|
| Two `say` frames racing on one composer | single-flight guard per agent; newest-only queue while busy |
| Site consumed the message but emptied its composer late | **ghost-send detection**: final settle check treats it as submitted; reply captured after a throw is *adopted*, not re-sent (v0.9.4) |
| Failed capture | one bounded retry per hop + `clear_input` cool-down between attempts; then an honest error — never a placeholder relayed as an argument |
| Same prompt failing forever | broken-record guard: max 2 attempts per identical text, then clean termination |
| MV3 worker dying on undefined Promises | `asPromise()/safeCatch()` wrappers + coalescing unhandled-rejection shield (v0.9.8/19) |
| Chat tabs not open when you press ▶ | **auto-provision** (v0.9.20): spawn missing tabs, force-reload silent ones, then fail with an actionable hint |

## 🕹️ Three ways to pull the emergency brake

| Scope | Control |
|---|---|
| One tab | **Esc** on the page, or the pill's **⏸** |
| Everything | Popup → **Halt all agents** (broadcast live to all tabs) · **■ Stop** ends the run after the current turn |
| Nuclear | Close the tab / quit Chrome — agents die with their tabs |

## 🧩 Extension anatomy (what's in the zip)

```text
shoarma-v0.9.20-chrome.zip
├── manifest.json      ← MV3; permissions: storage, tabs, downloads, scripting
│                        host access ONLY to the two chat sites
├── swarm-engine.js    ← the in-browser referee (service worker)
├── bridge.js          ← the agent brain (SITES selector map lives at its top)
├── hud.css            ← the frosted-glass pill styling
├── popup.*  (3 files) ← the control deck UI
├── monitor.* (3 files)← the live monitor page
├── orchestrator.py    ← optional Python referee (remote mode)
└── icons/             ← the delicious 🌯 at 3 sizes
```

### The SITES selector map (from `bridge.js`, verbatim)

| Site | input | send | bubbles | stop | extras |
|---|---|---|---|---|---|
| `chat.deepseek.com` | `#chat-input, textarea[placeholder], …` | submit button / aria-label Send / 发送 | `[data-role="assistant"], .markdown-body, …` | Stop aria-label | **sendKey: `ctrl+enter`** |
| `chat.qwen.ai` | `textarea` | `button[type=submit]` / aria-label Send | same bubble set | Stop aria/title | **confirm:** auto-click for "best/good/this response" gates |

Adding another model = one entry here + widening the manifest match list. The referee will happily juggle three or four debaters.

## 🏗️ CI & releases (how the zip appears)

Every push to `main` triggers `.github/workflows/build-extension.yml`:
1. **Validate** — manifest JSON check + `node --check` (incl. `swarm-engine.js`) + `py_compile`.
2. **Package** — `tools/build_release.py`, the canonical builder since v0.9.5: it refuses to ship unless every manifest-referenced path exists and retired files stay out (an old hand-rolled `zip` once shipped a broken bundle — never again).
3. **Release** — when a maintainer tags `vX.Y.Z`, the same zip is attached to a GitHub Release automatically. That's the download link users click. No manual steps, ever.

## 🤯 Hard-won tricks (SPEC lore)

| Problem | Trick |
|---|---|
| Setting `textarea.value` gets ignored by React | Use the element's native value setter + dispatch an `input` event |
| Reading the *previous* answer instead of the new one | Wait for generation-start signal (stop button OR new bubble) before scraping anything |
| Reading your *own prompt* back as the answer | Reject bubbles inside user-role subtrees; skip any capture identical to what was just sent |
| Qwen renders replies inside shadow roots | Recursive candidate scan through open shadow roots, dedup nested matches |
| Never knowing when an AI "finished" typing | MutationObserver debounce: quiet DOM for ~1 s ⇒ done |
| Background tabs throttle timers/rAF | Agent asks the engine to `activate-tab` (foreground) before touching the page |

---

<div align="center">

The full original spec, including the gotchas table: **[SPEC.md in the repo](https://github.com/Esrevorter/Shoarma/blob/main/SPEC.md)** · Selector-drift help: **[Troubleshooting](Troubleshooting)** §7 and `tools/PROBE.md`

**← [Home](Home)** · [FAQ](FAQ)

</div>

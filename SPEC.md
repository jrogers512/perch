# Desktop Narrator — Spec (Rev A, Dec 16, 2026)

## Idea

A local agent watches a desktop continuously and narrates it as a timestamped
text event stream. A smarter remote LLM (Heddy) follows the narration cheaply
and pulls real screenshots only at decision points, including screenshots from
the past via a frame ring buffer. Audio is descoped. This is the
screenshot-to-stream leap, inverted: instead of streaming video to a big model,
stream text interpretation from a small local one.

## Targets (in order)

1. **Browser LXC (CT 928, XFCE/X11)** — always on, testable headlessly, xdotool.
2. **BigBlue Bazzite (KDE/Wayland)** — PipeWire screencast portal, AT-SPI, ydotool/uinput.
3. **BigBlue Windows** — DXGI Desktop Duplication, UI Automation, SendInput.
4. **Never the work Mac.** Explicit non-goal.

## Architecture

```
desktop agent (per target)                brain side (sh1 / pve2)
┌─────────────────────────────┐           ┌──────────────────────────────┐
│ capture (change-gated)      │  frames   │ narrator: small local VLM    │
│ frame ring buffer (5 min)   │ ────────► │   on 7900 XT (pve2 AG02)     │
│ structured events:          │  events   │ event log (append-only)      │
│   a11y tree, window focus,  │ ────────► │ MCP/RPC server               │
│   OCR of changed regions    │           │   events_since, screenshot,  │
│ executor: click/type/press  │ ◄──────── │   click, type, press, windows│
└─────────────────────────────┘  commands └──────────────────────────────┘
                                                     ▲
                                              Heddy (Muse) polls events,
                                              pulls screenshots to verify
```

## Narration: hybrid, structured first

The VLM is the fallback narrator, not the only one. Most desktop state is
already text:

- Window focus/open/close, titles, focused app (WM events)
- Accessibility tree diffs: dialogs, buttons, labels (AT-SPI / UIA)
- OCR of changed tile regions (tesseract, local)
- VLM caption only when structured sources can't explain a change
  ("video playing", "image-heavy page", "dialog text unclear")

Event format, append-only, one line per event:

```
12:04:31 focus: Firefox, tab "Proxmox - pve2"
12:04:35 window: dialog "Confirm migration", buttons [Migrate] [Cancel]
12:04:40 ocr: "progress 62%"
12:05:02 vlm: terminal output scrolling, no dialogs
```

Narration is **advisory, never authoritative**. Before any consequential
action, Heddy pulls a real screenshot and verifies. The narrator says where
to look; it does not get to say what was seen.

## Capture

- Change-gated: tile-hash diffing, capture on damage, 1-2 fps max while
  changing, ~0 when static. Downscale to ~1280 wide for narration;
  full-res frames kept in ring buffer for screenshot pulls.
- Ring buffer: last 5 minutes of frames, timestamped, on the desktop agent.
  `screenshot(at=t)` serves from buffer; `screenshot(region=...)` crops.
- Privacy: per-app exclusion list (password managers, banking). Excluded
  windows produce `focus: <excluded app>` and no frames/OCR/VLM.

## RPC surface (MCP-shaped, plain HTTP/JSON first)

- `events_since(t, limit)` — narration tail
- `screenshot(at?, region?)` — PNG, full or cropped, now or from ring buffer
- `list_windows()` — titles, geometry, focus
- `click(x, y, button)`, `type(text)`, `press(keys)`, `scroll(dy)`
- `status()` — agent health, capture fps, narrator lag, buffer depth

Transport: agent dials out to sh1 over LAN (no inbound ports on desktops).
Auth: shared token per agent, stored outside git. LAN-only; remote access
rides existing Cloudflare Access / SSH paths, no new public FQDN.

## Safety gate

- Executor refuses: password fields (a11y role), send/delete/pay/confirm
  buttons unless the command carries an explicit confirm flag from Heddy
  after screenshot verification.
- Kill switch: local hotkey/file flag stops executor instantly; narration
  can continue read-only.
- Every action logged with timestamp, command, and pre-action screenshot id.
- Rate limit actions (e.g. 2/sec) to prevent runaway loops.

## Narrator model

- Small vision model served locally on the 7900 XT (pve2, AOOSTAR AG02)
  once installed; candidates: Qwen2.5-VL 7B class or smaller, quantized.
- Until then: structured narration only (a11y + OCR + window events).
  That stage is useful alone and is the build order's stage 1.
- Narrator prompt is fixed and terse: one line, factual, no speculation,
  flag uncertainty as `vlm?:`.

## Build order

1. **Stage 1 — structured narrator + ring buffer + RPC**, browser LXC.
   XFCE/X11: xdotool, AT-SPI, tesseract. Prove event quality and
   `screenshot(at)` from buffer. Heddy drives a real task end to end.
2. **Stage 2 — Bazzite agent.** PipeWire portal capture (permission grant
   persists), KWin window events, AT-SPI, ydotool. Same RPC.
3. **Stage 3 — VLM narrator** on 7900 XT, wired as fallback captioner.
   Measure narration accuracy vs screenshots; tune change-gating.
4. **Stage 4 — Windows agent.** DXGI duplication, UI Automation,
   SendInput. Same RPC. Runs only when Windows is booted, obviously.

## Open questions

- Narrator model choice and quantization once 7900 XT is serving;
  measure tokens/sec and caption latency before committing.
- Ring buffer retention: 5 min enough? Disk vs RAM on each target.
- Event log retention and whether Heddy tails live or polls per task.
- Multi-monitor geometry mapping on BigBlue (dual Sceptre + TV later).

## Non-goals

- Audio capture/streaming (descoped Dec 16, 2026).
- Work Mac, ever.
- Autonomous action without Heddy in the loop; narrator never acts.
- Replacing Guacamole/RDP for human use; this is an agent interface.

## Narration authority (revised Dec 16, 2026)

Narration may become authoritative for routine state after benchtesting
proves accuracy (event precision/recall vs screenshot ground truth, per
target). Critical items are always double-checked with a real screenshot
before action, regardless of narration accuracy: password fields,
pay/send/delete/confirm buttons, and anything irreversible.

## Licensing

Public repo, open for now, Josh retains ownership and future
commercialization rights. That combination means:

- **AGPL-3.0** for the public code. Anyone may use/modify, but network
  use triggers source disclosure, which makes closed commercial forks
  impractical.
- **CLA required for contributions**, granting Josh the right to
  relicense contributed code commercially. Without a CLA, dual licensing
  later is blocked by every contributor's copyright.
- Josh as copyright holder may dual-license commercially at any time;
  AGPL does not restrict the copyright holder.
- Explicitly NOT MIT/Apache: those grant everyone, including competitors,
  unrestricted commercial use forever, with no take-backs.

# TFT Overlay for macOS — Design

**Date:** 2026-06-23
**Status:** Approved (pending spec review)

## Summary

A native macOS overlay app for Teamfight Tactics (TFT). Because there is no
live TFT game-state API, the app reads the screen via screen capture and
recognizes game elements with perceptual-hash template matching, then draws an
always-on-top overlay over the game.

Headline goals (player-facing features):

- **A — Comp & build guidance:** recommended comps, item builds, augment ratings.
- **C — Opponent scouting:** recognize opponents' boards/items live.
- **D — Meta stats:** tier lists / "what to play this patch" reference.

The first shipped slice is a thin vertical slice ("read my own board") that
proves the three risky unknowns: screen capture, transparent overlay, and
recognition.

## Important context & risk acknowledgement

- **No API for live TFT board state.** The LoL Live Client Data API does not
  cover TFT. Everything depends on reading pixels.
- **Real-time opponent scouting violates Riot's TFT developer policy** and runs
  under Riot Vanguard anti-cheat, so there is nonzero account risk. This is a
  **personal, experimental, single-user project** and the user has explicitly
  accepted that risk.
- **Lowest-risk technical posture:** screen capture only. No memory reading, no
  process injection — the app only "looks at the screen."
- **All major TFT overlays are Windows-only.** A Mac-native overlay fills a real
  gap, but also means little prior art to lean on.

## Setup requirement

TFT must be run in **borderless windowed** mode (not exclusive fullscreen). On
macOS a true-fullscreen game occupies its own Space and no window can float over
it; borderless windowed is the standard way overlays work on Mac.

## Architecture

Native macOS app (Swift + SwiftUI), run locally as a personal `.app`, **not
sandboxed** (Screen Recording permission requires this). The app is a pipeline
of focused, independently-testable modules:

```
ScreenCaptureKit → CoordinateMapper → Recognizer → GameStateModel → OverlayWindow
    (frames)         (crop regions)    (hash-match)   (units/traits)   (draw labels)
```

### Modules

- **CaptureService** — uses **ScreenCaptureKit** to grab the display ~2–5 fps
  (TFT planning phase is slow; low fps keeps CPU low). Excludes our own overlay
  window from capture (`SCContentFilter` excluding our window) so we don't
  photograph ourselves. Emits `CVPixelBuffer` frames.
- **CoordinateMapper** — converts known *fractional* UI positions (board hexes,
  scoreboard rows) into pixel rectangles for the current resolution and Retina
  scale. The reliability linchpin; isolated and unit-tested.
- **Recognizer** — crops each region, computes a **perceptual hash** (e.g.
  dHash), and matches against a precomputed hash database of champion/item
  icons via nearest-neighbor. Pure function → unit-testable against saved
  screenshots. Returns recognized id + confidence.
- **AssetStore** — champion/item/trait icons + metadata for the current set,
  downloaded from **Community Dragon** (free, no API key), cached locally, with
  precomputed icon hashes.
- **GameStateModel** — recognized state: units on board → derived active traits;
  later, star levels, items, scoreboard, opponents.
- **OverlayWindow** — transparent, borderless, always-on-top, click-through
  (`ignoresMouseEvents`) `NSWindow` spanning the display, drawing SwiftUI labels
  over the game. Toggle hotkey.
- **AppCoordinator** — wires capture → recognizer → model → overlay; handles
  permissions and start/stop.

### Data flow

Capture frame → CoordinateMapper crops board cells → Recognizer hashes & matches
→ GameStateModel updates units/traits → OverlayWindow renders labels positioned
over the board.

## MVP vertical slice — "read my own board"

Goal: prove capture + overlay + recognition end-to-end. When in a TFT planning
phase:

1. Launch → request/verify Screen Recording permission → show transparent
   overlay with a toggle hotkey.
2. CaptureService streams the display.
3. **One-time calibration:** user confirms/clicks the board's bounding box once;
   saved to disk. Sidesteps the hardest reliability problem (per-resolution
   board location) for v1 rather than guessing.
4. CoordinateMapper turns the box into the (up to 10) hex-cell rectangles.
5. Recognizer hashes each occupied cell and matches the champion.
6. GameStateModel computes active traits from recognized champions.
7. Overlay draws each champion's name on/near its hex + a small active-traits
   summary panel.

**Out of scope for v1:** star levels, items, bench, opponents, meta data. Just:
which champions are on my board, and what traits are active.

## Roadmap after MVP

- **M2** — star levels + items on own units; bench row.
- **M3** — scoreboard reading (8 players' health/level/names) + "who you fight next."
- **M4** — opponent board scouting (feature C): recognize an opponent's board + items when viewed.
- **M5** — meta panels: comp suggestions, tier lists, item/augment builds (features A & D), from community data.
- **M6** — polish: multi-resolution auto-calibration, settings, hotkeys.

## Testing

- **Recognizer** and **CoordinateMapper** are pure → **TDD against saved TFT
  screenshots**: capture real frames as fixtures, assert recognized champions
  and computed cell rectangles.
- **CaptureService** and **OverlayWindow** touch the OS → manual verification.

## Key risks & mitigations

- **Board animations perturb hashes** → match on the static portrait sub-region
  of a unit; sample multiple frames and take the consensus.
- **Retina / display scaling** → operate on physical-pixel buffers; carry scale
  through CoordinateMapper.
- **Set/patch updates change assets** → re-pull Community Dragon assets and
  recompute hashes per patch; key the asset cache by set/patch.
- **Exclusive fullscreen hides the overlay** → documented borderless-windowed
  setup requirement.
- **Account risk under Vanguard** → screen-capture-only posture; personal use;
  user-accepted.

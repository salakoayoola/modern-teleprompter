# Modern Teleprompter — Product Requirements Document

**Project:** `modern-teleprompter`
**Version:** 1.0 (Initial)
**Date:** 2026-05-27
**Status:** Draft

---

## 1. Executive Summary

Modern Teleprompter is a cross-platform, production-grade teleprompting application targeting professional presenters, broadcasters, content creators, and public speakers. It runs natively on the web, Android, and iOS from a single shared codebase.

Unlike legacy teleprompter software constrained by hardware or browser compatibility, this product is built with the full power of modern runtimes — smooth 120fps scrolling, real-time AI-assisted pacing, voice-tracked autoscrolling, team sync, and rich per-script settings — all from a polished, premium interface that feels equally at home on a phone, tablet, or desktop browser.

> **Inspiration:** This project draws from lessons learned building a legacy ES5 teleprompter for an iPad Mini running iOS 9. Every limitation encountered in that project — coarse speed quantisation, the absence of dynamic visual feedback, no synced control surfaces, the constraints of a browser-only runtime — informs the feature set here.

---

## 2. Problem Statement

### 2.1 Who Is This For?

| Persona | Description |
|---|---|
| **Solo creator** | YouTuber, podcaster, or short-form video creator shooting alone; needs fast script loading, phone-as-prompter, and a clean recording mode |
| **Broadcast professional** | News anchor or corporate presenter using a physical teleprompter rig; needs remote operator control, mirroring, multi-script queuing |
| **Public speaker** | Keynote speaker or preacher; needs cue-based navigation, eyeline guidance, and rehearsal mode |
| **Accessibility user** | Speaker with a speech impediment or reading difficulty; needs large text, high contrast, line highlighting, and very fine speed control |

### 2.2 Core Pain Points (Observed)

1. **Inaccurate speed calibration.** Most teleprompters use an arbitrary numeric scale (e.g. 1–100) that has no relationship to actual words-per-minute. A user must manually hunt for the right speed by feel, repeatedly starting and stopping.
2. **No visual feedback on pacing.** There is no indication of whether the reader is ahead, behind, or on pace relative to their natural speaking speed.
3. **Single surface control.** Adjusting speed mid-session requires touching the screen, interrupting the presenter's eye contact with the lens.
4. **No voice tracking reliability.** Voice-tracked scrolling using the Web Speech API suffers from duplicate-word ambiguity and recognition lag, producing jumpy or frozen scroll behaviour.
5. **No cross-device continuity.** A script edited on a laptop cannot be instantly used on a phone without manually copying text.
6. **No rehearsal intelligence.** The app simply scrolls text. There is no understanding of whether the presenter is struggling, rushing, or reading naturally.

---

## 3. Goals & Non-Goals

### Goals

- Ship a single, polished app to Web (PWA), iOS (App Store), and Android (Play Store) from a shared codebase (React Native / Expo).
- Replace arbitrary speed indices with a true WPM-calibrated model that recommends and visualises optimal pace.
- Deliver reliable voice-tracked autoscrolling using local on-device speech models, not browser Web Speech API.
- Support remote operator control: a second device (phone, tablet, web browser) can control scroll speed and position for a presenter on a separate screen.
- Support script libraries synced across devices via a backend (Supabase / CloudFlare D1).
- Provide a rehearsal/practice mode with post-session pacing analytics.

### Non-Goals (v1.0)

- Hardware teleprompter controller integration (HDMI, serial) — deferred to v2.
- Live subtitling / real-time caption output — deferred.
- Video recording inside the app — handled by native camera app.
- AI script generation — considered for v2.

---

## 4. Feature Specification

### 4.1 Script Library

**Core behaviour:**

- Scripts are stored locally on-device (SQLite via Expo SQLite) and optionally synced to a cloud backend.
- Each script stores: `title`, `body` (plain text), `created_at`, `updated_at`, `settings` (JSON blob per-script overrides), `tags[]`.
- The library view shows scripts sorted by `updated_at` descending with a search bar and tag filter chips.
- Scripts can be imported from: plain text paste, `.txt` file upload, URL fetch (scrape visible text), or shared text from another app via Share Sheet (iOS) / Share Intent (Android).
- Scripts support **Chapters** — inline `[CHAPTER: My Section]` markers that appear as skip-to points in the prompter UI, usable for navigation.

**Edit experience:**

- Full-screen rich text editor with word count, estimated read time (calculated from the user's calibrated WPM), and character count in the status bar.
- Font size and line spacing controls in the editor preview mode.
- Auto-save with undo history.

---

### 4.2 WPM Calibration Engine

This is the core intellectual differentiator of the product.

**Calibration flow:**

1. On first launch (and accessible from settings any time), the user reads a standardised 38-word passage aloud at their natural speaking pace while tapping Start/Stop.
2. The app records elapsed time and calculates reading WPM: `WPM = (38 / seconds) × 60`.
3. Calibration is stored as the user's **baseline WPM profile**.

**WPM → Speed mapping:**

The scroll speed in pixels-per-second is derived from a formula that accounts for:
- User's calibrated WPM
- Current font size (px) — larger fonts require faster pixel-scrolling to maintain WPM
- Side margins — narrower text blocks hold fewer characters per line, requiring faster scrolling
- Device screen pixel density (DPI) — normalised to maintain perceptual consistency across screens

```
scrollPxPerSec = baselineWPM
    × (fontSize² / referenceArea)
    × (1 / (1 - 2 × marginFraction))
    × (screenDPI / referenceDPI)
```

This formula is calibrated so that a user's natural WPM always looks and feels correct regardless of display size.

**Visual pace indicators (Gradient Speed Track):**

The speed slider always renders a three-zone gradient:
- 🔵 **Blue (left):** Below optimal pace for your calibrated WPM
- 🟢 **Green (centre):** Optimal zone — within ±10% of recommended speed
- 🔴 **Red (right):** Above optimal; risk of rushing

The green zone reflows dynamically in real time as font size or margins change — the slider always shows you where your optimal is.

**Live Pace Meter (prompter overlay):**

During a live session, a subtle circular arc progress indicator on the overlay shows:
- **Ahead of pace** (reading text faster than the scroll) — arc segment turns amber
- **On pace** — arc segment is green and pulsing
- **Behind pace** — arc segment turns blue
- Derived by comparing voice transcript progress to scroll position progress

---

### 4.3 Prompter View

**Text rendering:**

- Smooth, GPU-accelerated scrolling using `Animated.ScrollView` (React Native) or CSS `transform: translateY` with `requestAnimationFrame` (web).
- 120fps scroll support on ProMotion devices (iPhone 15 Pro, iPad Pro).
- Every word is individually wrapped in a span/view with measured position metadata, enabling voice tracking and line highlighting.
- **Active line highlight:** A soft horizontal band highlights the current reading line. Configurable: disabled, subtle, or strong.
- **Eyeline guide:** Two vertical markers on the screen edge indicate the reading focal point (vertical centre of screen by default, configurable).
- Mirror mode: horizontal CSS/transform flip for physical teleprompter glass use.

**Font and display:**

- Font family selector: Courier Prime (monospace, default), SF Pro Display, Inter, custom Google Font input.
- Font size: 20–200px, continuous slider.
- Line spacing: 1.0×–3.0×, continuous slider.
- Side margins: 0–45%, continuous slider.
- Text colour: white (default), cream, custom hex.
- Background: true black (default), dark grey, configurable.

**Countdown and start:**

- 3-2-1 countdown overlay (configurable to 0–5 seconds) before scroll begins.
- Optional "cue" audio tone at count zero.

**Chapter navigation:**

- Swipe left/right (or dedicated nav buttons) to jump between chapters.
- Chapter name floats briefly as a toast notification when navigating.

**Scroll controls overlay (collapsible):**

- The overlay slides up from the bottom; a thin drag handle collapses it to maximise text area.
- Controls: Play/Pause, speed slider with gradient track, ±5% speed nudge buttons, chapter back/forward, voice scroll toggle, exit.
- Touch anywhere on the text (outside the overlay) to show/hide it.

---

### 4.4 Voice-Tracked Autoscrolling

**Architecture:**

Unlike the legacy version (which uses the browser Web Speech API with its greedy ambiguity issues), this product integrates **on-device speech recognition**:

- **iOS:** `SFSpeechRecognizer` (Apple's on-device model, offline capable, <100ms latency)
- **Android:** `SpeechRecognizer` with on-device fallback via Android Speech Recognition (Offline Model required ≥ Android 8)
- **Web:** WhisperJS (WASM-compiled Whisper tiny model), streamed 3s audio chunks with rolling buffer

**Matching algorithm:**

- Each recognised word is matched against script words using a **sliding window anchor** approach:
  - The window is centred on the last confirmed match position.
  - Candidate matches within ±15 words of the anchor are ranked by: exact match > phonetic match (Soundex/double-metaphone) > fuzzy Levenshtein distance.
  - A match is only **confirmed** when its left-neighbouring word (or right-neighbouring, for the opening word) also confirms within the same recognition result.
  - The anchor only advances forward. Backward jumps are rate-limited (max 5 words backward per second) to prevent jumps from mis-recognition.
  - If no match is found for 3 consecutive recognition results, the engine emits a "lost track" event and shows a soft indicator; scroll continues at the last committed speed.
- This directly addresses the greedy duplicate-word jumping observed in the legacy project.

**UI:**

- Voice button on overlay; active state shows animated waveform.
- "Tracking" / "Lost" status label beside voice button.
- Word-level scroll: when a word is matched, the scroller smoothly animates to its position (not a jump).

---

### 4.5 Remote Operator Control

**Concept:** A director, producer, or assistant can control the presenter's teleprompter from a separate device.

**Implementation:**

- Presenter opens their script and taps "Enable Remote Control" — generates a 6-digit session PIN.
- Operator opens the app (or the companion web page at `prompter.app/remote`) and enters the PIN.
- Connection established via WebSocket (CloudFlare Durable Objects) — peer-to-peer where possible (WebRTC signalling), falling back to server relay.
- Operator controls: scroll speed, play/pause, chapter navigation, script position seek bar.
- Presenter's screen shows a subtle "Remote Active" indicator.
- Latency target: <150ms round-trip on a normal 4G connection.
- Security: PIN is one-time-use, session expires after 4 hours of inactivity.

---

### 4.6 Reading Pace Analytics (Rehearsal Mode)

After each session (or at any time from the library), the user can view a **Pace Report**:

- **WPM over time graph:** Line chart of words-per-minute across the script's duration, highlighting sections where pace deviated >15% from baseline.
- **Fastest / Slowest sections:** The top 3 segments that were rushed or dragged, shown with an excerpt.
- **Consistency score:** A single 0–100 score derived from variance in WPM. A consistent speaker scores higher.
- **Session history:** A list of all practice runs for a script, with scores and timestamps, allowing the presenter to see improvement over time.

> Analytics are stored locally. Opt-in cloud sync available for cross-device access.

---

### 4.7 Accessibility

- **Dynamic Type / System Font Scaling:** Respects iOS and Android system font size preferences for all UI chrome (not the prompter text, which has its own size control).
- **High Contrast Mode:** Increases border weight and switches text to full white on true black.
- **Reduced Motion Mode:** Disables opacity transitions, view slide animations, and live pace arc animations.
- **VoiceOver / TalkBack support:** All controls labelled with accessible names. The prompter view announces chapter transitions.
- **One-handed mode:** All active controls accessible from the bottom 40% of the screen.
- **Persistent scroll position:** On exiting the prompter mid-session, the position is saved and the user is offered to resume on next open (identical to the legacy implementation, but extended to sync across devices).

---

### 4.8 Settings Architecture

Settings operate at three levels:

1. **Global defaults** — apply to all new scripts; stored in user profile.
2. **Per-script overrides** — stored in the script's `settings` JSON blob; override global defaults when that script is loaded.
3. **Session overrides** — transient changes made during a session (e.g. speed bump mid-read); persist for the session but do not write back to per-script settings unless the user explicitly saves them.

---

## 5. Technical Architecture

### 5.1 Platform Strategy

| Platform | Runtime | Distribution |
|---|---|---|
| iOS | React Native (Expo) | Apple App Store |
| Android | React Native (Expo) | Google Play Store |
| Web | React (Next.js) | Progressive Web App (self-hosted / Vercel) |

Shared business logic, navigation, UI components, and state management live in a common TypeScript package. Platform-specific native modules (SpeechRecognizer, file picker) are encapsulated behind a common interface.

### 5.2 Tech Stack

| Layer | Technology |
|---|---|
| Framework | Expo (React Native) + Next.js (Web) |
| Language | TypeScript (strict) |
| State | Zustand (lightweight, no boilerplate) |
| Local DB | Expo SQLite (mobile) / IndexedDB via Deno KV (web) |
| Cloud sync | Supabase (Postgres + Auth + Realtime) |
| Remote Control | CloudFlare Durable Objects (WebSocket relay) |
| Voice (iOS) | `expo-speech-recognition` wrapping `SFSpeechRecognizer` |
| Voice (Android) | `expo-speech-recognition` wrapping Android SpeechRecognizer |
| Voice (Web) | Whisper.cpp compiled to WASM, streamed via AudioWorklet |
| Animations | React Native Reanimated 3 (shared values, worklets) |
| Navigation | Expo Router (file-based, works on all platforms) |
| Testing | Vitest (unit), Detox (E2E mobile), Playwright (E2E web) |
| CI/CD | GitHub Actions + EAS Build (Expo) |

### 5.3 Data Model

```typescript
interface Script {
  id: string;                   // UUID
  title: string;
  body: string;                 // Plain text, chapters marked with [CHAPTER: ...]
  tags: string[];
  settings: ScriptSettings;     // Per-script overrides
  sessions: Session[];          // Rehearsal history
  created_at: string;           // ISO 8601
  updated_at: string;
  synced_at: string | null;
}

interface ScriptSettings {
  fontSize: number;             // px, 20–200
  lineSpacing: number;          // multiplier, 1.0–3.0
  marginPercent: number;        // 0–45
  fontFamily: string;           // 'courier-prime' | 'inter' | 'sf-pro' | custom
  textColor: string;            // hex
  backgroundColor: string;      // hex
  mirrorMode: boolean;
  eyelineEnabled: boolean;
  eyelinePosition: number;      // 0.0 (top) – 1.0 (bottom), default 0.5
  countdownSeconds: number;     // 0–5
  lineHighlight: 'none' | 'subtle' | 'strong';
  speedOverride: number | null; // null = use WPM-derived speed
}

interface UserProfile {
  id: string;
  baselineWpm: number;          // Calibrated WPM from calibration session
  calibratedAt: string;
  settings: GlobalSettings;
}

interface Session {
  id: string;
  scriptId: string;
  startedAt: string;
  durationSeconds: number;
  completionPercent: number;
  paceDataPoints: PacePoint[];  // WPM sampled every 5s
  consistencyScore: number;     // 0–100
}

interface PacePoint {
  offsetSeconds: number;
  wpm: number;
  scriptWordIndex: number;
}
```

### 5.4 Scroll Engine

The scroll engine runs on the UI thread using React Native Reanimated worklets (mobile) or a `requestAnimationFrame` loop (web), ensuring no JS thread jank blocks scrolling.

```typescript
// Pseudocode — runs entirely in Reanimated worklet (UI thread)
function scrollWorklet(state: SharedScrollState): void {
  const pxPerFrame = state.speedPxPerSec / 60.0;  // Assumes 60fps; ProMotion adjusts via FrameCallback
  state.position.value += pxPerFrame;
}
```

Speed changes (from slider, remote, or voice tracking) are applied atomically to the shared value, producing imperceptible transitions.

---

## 6. Design System

### 6.1 Aesthetic

- **Dark-first:** True black `#000000` backgrounds (OLED-optimised).
- **Accent:** Electric Teal `#00D4AA` as primary action colour (accessible, gender-neutral, distinctive).
- **Secondary accent:** Warm Amber `#FF9B00` for speed/pacing indicators.
- **Typography:** Inter for UI chrome; Courier Prime as default prompter font (monospace rhythm aids reading consistency).
- **Elevation:** Blur-backed glassmorphism panels (`backdrop-filter: blur(20px)`) for overlays on mobile; adapts gracefully on platforms that support it.
- **Motion:** Spring animations (duration 350ms, damping 0.7). Reduced-motion users receive instant transitions.
- **Iconography:** SF Symbols on iOS; Material Symbols on Android; Lucide on web.

### 6.2 Screen Map

```
App
├── (auth)
│   └── Onboarding (Calibration + account creation)
├── (tabs)
│   ├── Library          — Script list, search, import
│   ├── Prompter         — Active prompter view (launched from Library)
│   ├── Analytics        — Pace reports, session history
│   └── Settings         — Profile, WPM calibration, display defaults
└── (modal)
    ├── Script Editor    — Create / edit script
    ├── Remote Control   — Operator panel (PIN entry or host)
    └── Chapter Nav      — Chapter picker sheet
```

---

## 7. Monetisation

| Tier | Price | Features |
|---|---|---|
| **Free** | $0 | Up to 5 scripts, no cloud sync, no remote control, basic analytics |
| **Pro** | $6.99/month or $49.99/year | Unlimited scripts, cloud sync, remote control, full analytics, Whisper web voice, custom fonts |
| **Team** | $14.99/seat/month | Everything in Pro + shared script libraries, team analytics dashboard |

---

## 8. Platform-Specific Considerations

### iOS
- Support for Stage Manager (iPadOS 16+): Prompter view works in resized windows.
- Control Centre shortcut to toggle voice tracking.
- Lock Screen / AirPlay mirror: Prompter continues to display and scroll on a mirrored AirPlay display while the iPhone is locked and controls are on a secondary screen.
- Dynamic Island indicator (iPhone 14 Pro+): Shows pace arc while prompter is backgrounded (Live Activity).

### Android
- Android Auto support: Limited control (play/pause, speed nudge) via car display.
- Floating Bubble mode: A small floating speed control bubble that persists over other apps during recording.
- Picture-in-Picture: Prompter continues scrolling in a PiP window while switching apps.

### Web (PWA)
- Installable as PWA (Web App Manifest, Service Worker).
- Works fully offline (scripts and Whisper model cached in Service Worker).
- Keyboard shortcuts: Space (play/pause), ↑/↓ (speed nudge), N (next chapter), P (previous chapter), M (mirror toggle).
- Gamepad API: Speed slider + play/pause mapped to a USB or Bluetooth gamepad for hands-free operation.

---

## 9. Launch Milestones

| Milestone | Target | Scope |
|---|---|---|
| **M1 — Core Prompter** | Week 6 | Script library, prompter view, WPM calibration, gradient speed track |
| **M2 — Voice Tracking** | Week 10 | On-device speech integration (iOS first), word-level scroll matching |
| **M3 — Cross-platform** | Week 14 | Android + Web parity with M1 feature set |
| **M4 — Remote Control** | Week 18 | WebSocket operator panel, PIN session |
| **M5 — Analytics** | Week 20 | Pace report, session history, consistency score |
| **M6 — Beta** | Week 22 | TestFlight / Play Beta / PWA beta URL |
| **M7 — Launch** | Week 26 | App Store + Play Store + web launch |

---

## 10. Open Questions

1. Should the Whisper WASM model be downloaded on first web launch (≈75MB) or streamed on demand? Offline capability favours download; initial load time favours on-demand.
2. What is the right balance between per-script settings and global defaults? Should the user be prompted to "save session settings to this script" on exit?
3. Is a companion **desktop app** (Electron / Tauri) worth building for v1, or do we rely on the PWA for desktop?
4. Should analytics data be opt-in or opt-out by default?
5. Should the free tier include voice tracking at all (browser Web Speech API fallback, with a nudge to upgrade for on-device Whisper)?

---

*End of Document*

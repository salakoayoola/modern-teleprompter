# Modern Teleprompter

A cross-platform, production-grade teleprompting application for web, iOS, and Android.

## Status

📋 **PRD Phase** — See [`doc/PRD.md`](./doc/PRD.md) for the full product requirements document.

## Vision

A teleprompter that understands your natural speaking pace, guides you visually, tracks your voice without jumping on duplicate words, and lets a remote operator control your session — across any device, natively.

## Tech Stack (planned)

- **Mobile:** React Native (Expo)
- **Web:** Next.js PWA
- **Language:** TypeScript
- **State:** Zustand
- **DB:** Expo SQLite (local) + Supabase (cloud sync)
- **Voice:** SFSpeechRecognizer (iOS) / Android SpeechRecognizer / Whisper.cpp WASM (web)
- **Remote:** CloudFlare Durable Objects (WebSocket)
- **Animations:** React Native Reanimated 3

## Inspiration

Developed from experience building [`legacy-teleprompter-web`](https://github.com/salakoayoola/legacy-teleprompter-web) — an ES5-constrained, iOS 9.3.5–compatible prompter. Every limitation encountered there (coarse speed quantisation, greedy voice tracking, single-surface control) shaped this spec.

## Getting Started

> Coming soon. The project is in the PRD/design phase. Implementation begins at M1.

## License

MIT

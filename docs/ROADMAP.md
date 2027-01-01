# Development Roadmap

## P0 — Foundation and Core Gameplay

- [x] P0.1 Repository and product foundation
- [ ] P0.2 Native Android project scaffold
- [ ] P0.3 Chat-first interface and navigation
- [ ] P0.4 Rule-based SLOP-GPT engine
- [ ] P0.5 Content-generation simulation
- [ ] P0.6 Economy and progression systems
- [ ] P0.7 Local persistence
- [ ] P0.8 Voice input and text-to-speech
- [ ] P0.9 Analytics, achievements, and QA

## Product constraints

- English is the only in-game language for the initial release.
- Offline-first; no account, backend, or paid AI API.
- AI behavior is simulated deterministically with local rules and templates.
- Media output initially uses bundled/local assets and generated metadata, not claims of real AI media generation.
- Native Android UI; no WebView.

## Definition of done for P0

The app launches, supports a chat conversation, interprets a small set of creator prompts, returns satirical responses/content cards, updates player stats, and persists progress locally.

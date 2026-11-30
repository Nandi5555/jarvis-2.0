# Jarvis 2.0

By Nandi Vardhan (Cueflow.co.in).

A desktop AI companion for macOS (Windows and Linux builds too). Hold a key and talk: it sees your screen, answers out
loud, points, draws and clicks, and works from a folder of your own notes (the "second brain").

## Requirements

- macOS with the Xcode Command Line Tools (`xcode-select --install`), for `swiftc`
- [Rust](https://rustup.rs) (stable)
- [Node.js](https://nodejs.org) 22 or newer
- On Windows or Linux: the [Tauri prerequisites](https://v2.tauri.app/start/prerequisites/)

## First-time setup

```bash
cd showcase/tauri/sidecar
npm ci          # install the agent's packages
npm test        # run its tests
cd ..
./build.sh dev  # build the debug app
```

## Run

```bash
showcase/tauri/src-tauri/target/debug/jarvis
```

It lives in the menu bar (no Dock icon). Click its icon for the settings panel. The first run opens the setup guide.

## After you change code

The app runs the built copy, not your source files. After editing any web, Node, Rust or Swift file:

```bash
cd showcase/tauri && ./build.sh dev
```

Then quit Jarvis and open it again.

## Tests

```bash
cd showcase/tauri/sidecar && npm test             # agent tests
cd showcase/tauri/src-tauri && cargo test         # Rust tests
```

## Release build

`./build.sh` (no `dev`) makes the release bundle for this OS (`Jarvis.app` and a DMG on macOS). It needs the Tauri CLI
once: `cargo install tauri-cli`. `.github/workflows/release.yml` builds macOS, Windows and Linux installers when you
push a `v*` tag.

## How it fits together

Four programs, passing one line of JSON at a time:

| Part | Language | Where | Job |
|---|---|---|---|
| Shell | Rust (Tauri 2) | `showcase/tauri/src-tauri/src` | windows, menu-bar icon, shortcuts; relays messages |
| Agent ("sidecar") | Node.js | `showcase/tauri/sidecar` | talks to the AI, runs tools, memory, speech |
| Voice and hands helpers | Swift (macOS) | `showcase/tauri/src-tauri/voice`, `hands` | listening; seeing and clicking in other apps |
| Pages | HTML and JavaScript | `showcase/jarvis`, `panel`, `onboarding` | the overlay, the settings panel, the setup guide |

```
showcase/
├── desktop.html          the overlay page
├── jarvis/               overlay scripts (character, bubbles, drawing, sound)
├── panel/                settings panel
├── onboarding/           setup guide
└── tauri/
    ├── build.sh          builds everything
    ├── sidecar/          the Node agent (entry: sidekick.mjs) and its tests
    └── src-tauri/        Rust shell (src/), Swift helpers (voice/, hands/), Windows/Linux helpers (*-win/)
docs/                     starter settings files
```

`AGENTS.md` has the detailed notes for anyone, person or AI, working on the code.

## Your data

Settings, memory, chats and logs: `~/Jarvis/Data`. Sign-ins: `~/.gg/auth.json`. Voice API keys: the macOS keychain.
Nothing is sent anywhere except to the AI and voice services you pick ([PRIVACY.md](PRIVACY.md)).

Starter settings to copy into `~/Jarvis/Data/settings.json`: [Classic](docs/settings.classic.example.json),
[Live](docs/settings.live.example.json).

## Credits and license

- Based on [Roamies](https://github.com/KenKaiii/Roamies) by Ken Kai
- Agent: Ken Kai's [gg-framework](https://github.com/KenKaiii/gg-framework)
- Modified by Eric Tech, 2026-11-22: renamed, second brain, updater off
- Jarvis 2.0 by Nandi Vardhan ([Nandi5555/jarvis-2.0](https://github.com/Nandi5555/jarvis-2.0)), 2026-11-30: removed the talk slides,
  promo art, one-line installers and update feed; pointed links at this repo; rewrote this README
- Copyright © 2026 Nandi Vardhan for the Jarvis 2.0 changes; the original work is by Ken Kai and Eric Tech
- License: [AGPL-3.0](LICENSE). If you share or host a changed version, you must share its source too
- Other licenses: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)

Art by Ken Kai. Not affiliated with Marvel, Disney or Valve.

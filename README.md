<div align="center">

# 🎮 Playbit

### Multiplayer social gaming, reimagined.

A cross-platform multiplayer party game built with **Flutter**, **Dart**, and **Firebase**.

[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](LICENSE)
[![Flutter](https://img.shields.io/badge/Flutter-3.8%2B-02569B?logo=flutter&logoColor=white)](https://flutter.dev)
[![Dart](https://img.shields.io/badge/Dart-3.8%2B-0175C2?logo=dart&logoColor=white)](https://dart.dev)
[![Platforms](https://img.shields.io/badge/Platforms-Android%20%7C%20iOS%20%7C%20Web-4CAF50)](#getting-started)
[![Backend](https://img.shields.io/badge/Backend-Firebase-FFCA28?logo=firebase&logoColor=black)](https://firebase.google.com)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

[Demo](#-demo) · [Features](#-features) · [Quick Start](#-quick-start) · [Architecture](#-architecture) · [Contributing](#-contributing)

</div>

---

## 📖 About

Playbit brings people together through interactive challenges, competitive mini-games, and real-time social play. Create a private room, share the room code with friends, and compete across six game stages with synchronized gameplay and a shared scoreboard.

Playbit combines real-time multiplayer, player presence, authentication, and game mechanics in a single Flutter app.

## 🎬 Demo

<h3 align="center">Mobile Experience & Gameplay</h3>

<table align="center">
  <tr>
    <td align="center" width="50%">
      <video src="https://github.com/user-attachments/assets/e5235673-8095-4180-99ac-28251ad70005" autoplay loop muted playsinline width="60%"></video>
    </td>
    <td align="center" width="50%">
      <img src="docs/example_01.png" width="60%" alt="Playbit mobile application screenshot">
    </td>
  </tr>
</table>

<h3 align="center">Web & Desktop Interface</h3>

<table align="center">
  <tr>
    <td align="center" width="50%">
      <img src="docs/example_02.png" width="90%" alt="Playbit desktop interface">
    </td>
    <td align="center" width="50%">
      <img src="docs/example_03.png" width="90%" alt="Playbit web interface">
    </td>
  </tr>
</table>

## ✨ Features

| Area | What you get |
|---|---|
| **Multiplayer** | Private rooms, room-code joining, configurable stages and options, shared scoreboards, final winner summary |
| **Real-time sync** | Cloud Firestore for game state, Realtime Database for presence, disconnect detection and cleanup |
| **Auth & profiles** | Email/password sign-in via Firebase Authentication, avatar uploads via Cloudinary |
| **Gameplay** | 6 distinct stages, multiple rounds with score aggregation, optional game modes, speech-to-text forbidden-word detection |
| **Localization** | JSON-based runtime text loading, 133 language keys configured (including English) |
| **Dev sandbox** | Fake services for offline UI/navigation work and deterministic gameplay, no Firebase needed |

## 🕹️ How to Play

1. **Sign up / log in** with email and password.
2. **Create a room**, as the host.
3. **Invite friends**, who join with the room code.
4. **Configure** stages and optional modes.
5. **Wait for sync**, until everyone is ready.
6. **Compete** across multiple rounds.
7. **See results**: scores are tallied and the winner is announced.

### Game Stages

| Stage | Game |
|:---:|---|
| 1 | 🧠 Trivia Blitz |
| 2 | 🎡 Wheel & Cups |
| 3 | 🧩 Brain Teaser |
| 4 | 🗣️ Social Guess |
| 5 | 🔨 Whack-a-Mole |
| 6 | ⚖️ Prisoner's Dilemma |

### Optional Modes

- **Drinking Mode**: optional player penalties based on individual round outcomes.
- **Forbidden Words Mode**: uses speech-to-text to detect restricted words and apply gameplay penalties.

> Drinking Mode is optional. Please play responsibly.

## 🚀 Quick Start

```bash
# 1. Clone
git clone https://github.com/y-haviv/playbit-multiplayer-game.git
cd playbit-multiplayer-game/playbit

# 2. Install dependencies
flutter pub get

# 3. Run in sandbox mode (no Firebase required)
flutter run --dart-define=DEBUG_MODE=true
```

Want the real backend? See [Configuration](#-configuration-and-secrets) and then run with `--dart-define=DEBUG_MODE=false`.

### Prerequisites

- Flutter SDK compatible with `sdk: ^3.8.1` (Dart is bundled)
- Android Studio or VS Code with the Flutter and Dart extensions
- An Android emulator/device or iOS simulator/device
- Python 3.8+ (only for the helper scripts)
- macOS + Xcode (only for iOS builds)

### Build

```bash
flutter build apk --release         # Android APK
flutter build appbundle --release   # Android App Bundle
flutter build web --release         # Web
flutter build ios --release         # iOS (macOS + Xcode required)
```

## 🔀 Run Modes

| | **Production** (`DEBUG_MODE=false`) | **Sandbox** (`DEBUG_MODE=true`) |
|---|---|---|
| Firebase | Initialized in `main.dart` | **Not** initialized |
| Auth | Firebase Authentication | Fake auth |
| Room / game sync | Firestore + Realtime Database | Fake services |
| Best for | Multiplayer integration, backend validation | UI/navigation work, deterministic gameplay tests |

```bash
flutter run --dart-define=DEBUG_MODE=false   # production-style
flutter run --dart-define=DEBUG_MODE=true    # sandbox
```

If `DEBUG_MODE` is omitted, it defaults to `false`.

## 🔐 Configuration and Secrets

Sensitive files are excluded from version control. **Never commit credentials or private keys.**

### 1. Firebase native config

Add these locally (both are already in `.gitignore`):

| Platform | Path |
|---|---|
| Android | `playbit/android/app/google-services.json` |
| iOS | `playbit/ios/Runner/GoogleService-Info.plist` |

### 2. Environment variables

```bash
cd playbit
cp .env.example .env                    # macOS / Linux
Copy-Item .env.example .env             # Windows PowerShell
```

Fill in your own Firebase and Cloudinary credentials:

```env
FIREBASE_API_KEY=
FIREBASE_AUTH_DOMAIN=
FIREBASE_PROJECT_ID=
FIREBASE_STORAGE_BUCKET=
FIREBASE_MESSAGING_SENDER_ID=
FIREBASE_APP_ID=
FIREBASE_DATABASE_URL=

CLOUDINARY_CLOUD_NAME=
CLOUDINARY_UPLOAD_PRESET=
```

## 🏗️ Architecture

Playbit uses a layered, MVVM-style architecture that separates UI, application state, and backend access.

```mermaid
flowchart TD
    A["Presentation<br/>Screens / Flutter Widgets"] --> B["ViewModels<br/>Room & player management<br/>Game state orchestration<br/>Stage management<br/>Session sync"]
    B --> C["Models / Services<br/>Auth · Firebase integration<br/>Game logic · Presence · Data models"]
    C --> D1["Firebase Authentication"]
    C --> D2["Cloud Firestore"]
    C --> D3["Realtime Database"]
    C --> D4["Cloudinary"]
```

| Layer | Responsibility |
|---|---|
| **Screens** | UI screens, widgets, user interaction |
| **ViewModels** | Application state, game orchestration, room lifecycle |
| **Models / Services** | Data structures, Firebase integration, business logic |

### Backend responsibilities

| Service | Responsibility |
|---|---|
| Firebase Authentication | Registration and sign-in |
| Cloud Firestore | Rooms, players, levels, rounds, scores |
| Firebase Realtime Database | Player presence and disconnect signaling |
| Cloudinary | Avatar image uploads |

Synchronization and stage progression are handled by dedicated services (`sync_players`, `presence`) and stage managers in `model_view/room/game/Levels/`.

## 🧰 Tech Stack

| Category | Technologies |
|---|---|
| App | Flutter, Dart |
| Architecture | MVVM-style |
| Auth | Firebase Authentication |
| Database | Cloud Firestore |
| Presence | Firebase Realtime Database |
| Media | Cloudinary |
| Speech | Speech-to-text integration |
| Localization | JSON translation resources |
| Tooling | Android Studio, VS Code, Python helper scripts |

## 📁 Repository Layout

```text
playbit-multiplayer-game/
├── .github/                  # Issue templates, PR template
├── docs/                     # Screenshots and demo media
├── playbit/                  # Flutter application
│   ├── lib/
│   │   ├── Screens/
│   │   ├── model_view/
│   │   ├── models/
│   │   ├── debug/            # Sandbox / fake services
│   │   ├── main.dart
│   │   └── constants.dart
│   ├── assets/               # texts, audio, sprites, images
│   ├── test/
│   ├── pubspec.yaml
│   └── .env.example
├── appendices/               # Helper scripts, experimental levels
├── README.md
├── CONTRIBUTING.md
├── SECURITY.md
├── CODE_OF_CONDUCT.md
├── CHANGELOG.md
└── LICENSE
```

## 🌍 Localization and Content Pipeline

Runtime text is loaded from `playbit/assets/texts/static_text.json`.

Game content lives alongside it:

```text
playbit/assets/texts/lv01_questions.json
playbit/assets/texts/lv02_wheel.json
playbit/assets/texts/lv03.json
playbit/assets/texts/lv04.json
```

### Helper scripts

Content-generation and translation tools live in `appendices/helper_scripts/`.

```bash
cd appendices/helper_scripts
pip install -r requirements.txt
cp .env.example .env
```

```bash
# Fetch trivia questions
python main.py fetch --source trivia --out output.json --amount 25

# Generate AI-powered questions (requires OPENAI_API_KEY)
python main.py fetch --source ai --out output.json --amount 10

# Translate existing JSON content
python main.py translate --file path/to/file.json
```

## ✅ Testing and Quality

Run before submitting a PR:

```bash
flutter analyze
flutter test
dart format lib test
```

> Automated test coverage is currently minimal; `playbit/test/widget_test.dart` is still the default starter test. Unit, widget, and integration tests are very welcome contributions.

## 🛠️ Troubleshooting

| Problem | Fix |
|---|---|
| App crashes on start in production mode | Confirm `google-services.json` / `GoogleService-Info.plist` and `.env` are present and filled in |
| Firebase errors during local UI work | Run with `--dart-define=DEBUG_MODE=true` to use fake services |
| Dependency or build errors | Run `flutter clean && flutter pub get`, and check `flutter doctor` |
| iOS build fails | iOS builds need macOS and Xcode |

## 🗺️ Roadmap

- [ ] Expand automated tests (unit, widget, integration)
- [ ] More mini-games and content packs
- [ ] Additional localization coverage
- [ ] Contributor-friendly "good first issue" labels

*(Edit this list to reflect your actual plans.)*

## 🤝 Contributing

Contributions are welcome: gameplay features, UI/UX, bug fixes, performance, architecture, tests, localization, and docs.

1. Read [CONTRIBUTING.md](CONTRIBUTING.md).
2. Use the templates in `.github/ISSUE_TEMPLATE/` and the PR checklist in `.github/pull_request_template.md`.
3. For significant changes, open an issue first to discuss your approach.

Please follow the [Code of Conduct](CODE_OF_CONDUCT.md).

## 🔒 Security

Please **do not** report vulnerabilities in public issues or discussions. See [SECURITY.md](SECURITY.md) for responsible disclosure instructions.

## 📄 License

Distributed under the **GNU General Public License v3.0**. See [LICENSE](LICENSE) for details.

## 📚 More Documentation

- [Changelog](CHANGELOG.md)
- [Application README](playbit/README.md)
- [Library README](playbit/lib/README.md)
- [Appendices](appendices/readme.md)
- [Helper Scripts](appendices/helper_scripts/README.md)
- [Experimental Gameplay](appendices/experimental_game_level_hight/README.md)

---

<div align="center">

**Playbit — Play Together. Connect Better.**

Built with Flutter and Firebase.

</div>

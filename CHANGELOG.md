# Changelog

All notable changes to **Playbit** are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Nothing yet.

## [1.0.0] - 2026-01-28

Initial public release.

### Added

#### Multiplayer
- Real-time multiplayer rooms powered by Firebase.
- Private room creation with unique room codes.
- Player authentication and profile management.
- Shared scoreboard and player ranking system.
- Player presence tracking, disconnect handling, and room synchronization.

#### Game stages
- **Trivia Blitz**: timed multiple-choice questions.
- **Wheel & Cups**: randomized game mechanics with configurable weights.
- **Brain Teaser**: logic, reasoning, and puzzle challenges.
- **Social Guess**: player predictions and comparison-based scoring.
- **Whack-a-Mole**: reaction-based challenges focused on speed and accuracy.
- **Prisoner's Dilemma**: group strategy and decision-making challenges.

#### Game modes and personalization
- **Drinking Mode**: optional game mode with drinking-related penalties and rewards.
- **Forbidden Words Mode**: speech-to-text integration for challenge detection.
- Configurable round and game settings.
- Avatar selection and player profile customization.
- User preferences and application settings.

#### Localization
- Localization infrastructure with more than 100 language keys.
- Dynamic localized UI text and game content.
- Python helper scripts for content translation and localization workflows.
- Flexible language configuration for future additions.

#### Architecture and tech
- MVVM architecture separating UI, application logic, and data responsibilities.
- Cross-platform Flutter application targeting Android, iOS, and Web.
- Provider-based reactive state management.
- Firebase integration: Authentication, Cloud Firestore, and Realtime Database.
- Cloudinary integration for avatar image uploads.
- Code organization:
  - `playbit/lib/Screens/`: UI screens organized by feature
  - `playbit/lib/model_view/`: ViewModels and application-level game logic
  - `playbit/lib/models/`: data models and backend-facing logic
  - `playbit/assets/`: application assets and localized content
  - `appendices/`: supporting materials, experiments, and helper scripts

#### Development tools
- **Debug sandbox** using fake services and data, so development works without live Firebase.
- Python helper scripts for localization and game content management.

#### User experience
- Responsive layouts for different screen sizes.
- Organized assets for avatars, icons, sprites, and audio.
- Error handling and user-facing feedback.
- UI animations and reactive state updates.

#### Documentation
- Main project [README.md](README.md), plus `playbit/README.md` and `appendices/README.md`.
- Setup and development instructions, plus architecture documentation.
- Security policy, contribution guidelines, and Code of Conduct.

### Known limitations

- Automated test coverage is minimal; the existing widget test is still the default starter test.
- A sensor-based height estimation game stage exists only as an experimental prototype in `appendices/experimental_game_level_hight/` and is **not** part of the main application.

[Unreleased]: https://github.com/y-haviv/playbit-multiplayer-game/compare/v1.0.0...HEAD
[1.0.0]: https://github.com/y-haviv/playbit-multiplayer-game/releases/tag/v1.0.0

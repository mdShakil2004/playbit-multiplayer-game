# Contributing to Playbit

Thank you for your interest in contributing to **Playbit**! Bug reports, feature ideas, code reviews, and pull requests all help make the project better.

Playbit is an open-source multiplayer social game built with Flutter, Dart, and Firebase. It explores cross-platform development, real-time multiplayer synchronization, game state management, authentication, and automated localization workflows. Developers, designers, and enthusiasts are all welcome.

## Table of Contents

- [Ways to Contribute](#ways-to-contribute)
- [Quick Start](#quick-start)
- [Development Setup](#development-setup)
- [Project Map](#project-map)
- [Code Standards](#code-standards)
- [Commit Guidelines](#commit-guidelines)
- [Before You Submit](#before-you-submit)
- [Pull Request Guidelines](#pull-request-guidelines)
- [Reporting Security Issues](#reporting-security-issues)
- [Documentation and Help](#documentation-and-help)
- [Licensing](#licensing)

## Ways to Contribute

| Contribution | How |
|---|---|
| 🐛 **Report a bug** | Open an issue (see [Bug Reports](#bug-reports)) |
| 💡 **Suggest a feature** | Open an issue or discussion (see [Feature Requests](#feature-requests)) |
| 🧪 **Add tests** | Test coverage is currently minimal, so unit, widget, and integration tests are especially welcome |
| 🌍 **Improve localization** | Fix or extend translations and content files |
| 📝 **Improve docs** | Fix typos, clarify setup steps, document architecture decisions |
| 💬 **Review and discuss** | Share feedback on architecture, performance, multiplayer sync, or game design |
| 🧑‍💻 **Write code** | Fix bugs, build features, or refactor |

For significant changes, please **open an issue first** so we can agree on the approach before you invest time.

## Quick Start

```bash
git clone https://github.com/y-haviv/playbit-multiplayer-game.git
cd playbit-multiplayer-game/playbit
flutter pub get
flutter run --dart-define=DEBUG_MODE=true
```

`DEBUG_MODE=true` runs the app in **sandbox mode** with fake services, so you can work on UI, navigation, and game flows **without setting up Firebase**. Use `DEBUG_MODE=false` only when you need the real backend. See [Development Setup](#development-setup).

## Bug Reports

1. Search existing issues to avoid duplicates.
2. Open a new GitHub issue using the bug report template.
3. Include:
   - A clear description of the problem
   - Steps to reproduce
   - Expected versus actual behavior
   - Environment details: Flutter version (`flutter --version`), operating system, device or emulator, and run mode (`DEBUG_MODE=true` or `false`)
   - Screenshots, logs, or screen recordings when applicable

## Feature Requests

Open a GitHub issue or discussion that covers:

- A description of the proposed feature
- The problem it solves
- Expected functionality and user experience
- Possible implementation approaches, if you have any

## Development Setup

### Prerequisites

- Flutter SDK 3.8.1 or later (Dart is included)
- Android Studio or VS Code with the Flutter and Dart extensions
- An Android emulator/device or iOS simulator/device
- Python 3.8+ (only for the helper scripts)
- macOS and Xcode (only for iOS builds)

### Local development

**1. Fork and clone**

```bash
git clone https://github.com/<your-username>/playbit-multiplayer-game.git
cd playbit-multiplayer-game
```

**2. Install dependencies**

```bash
cd playbit
flutter pub get
```

**3. Configure Firebase and environment variables** *(only needed for production mode)*

Follow the configuration instructions in the main [README.md](README.md). Use **your own** Firebase and Cloudinary projects.

**4. Run the app**

```bash
flutter run --dart-define=DEBUG_MODE=true    # sandbox, no Firebase required
flutter run --dart-define=DEBUG_MODE=false   # real Firebase backend
```

**5. Run tests and analysis**

```bash
flutter test
flutter analyze
```

### Working with helper scripts

If you are changing the Python localization or content-generation utilities:

```bash
cd appendices/helper_scripts
pip install -r requirements.txt
cp .env.example .env
```

Fill in the required environment variables before running the scripts.

### Keeping secrets out of Git

Never commit `.env` files, `google-services.json`, `GoogleService-Info.plist`, API keys, or private keys. They are listed in `.gitignore`. If you accidentally commit a secret, rotate it immediately and tell the maintainer.

## Project Map

| Path | What lives there |
|---|---|
| `playbit/lib/Screens/` | UI screens and widgets |
| `playbit/lib/model_view/` | ViewModels: state, game orchestration, room lifecycle |
| `playbit/lib/model_view/room/game/Levels/` | Stage managers for each game level |
| `playbit/lib/models/` | Data models and services |
| `playbit/lib/debug/` | Sandbox mode fake services |
| `playbit/assets/texts/` | Localization and game content JSON |
| `appendices/helper_scripts/` | Python content and translation tools |

## Code Standards

### Dart / Flutter

- Follow [Effective Dart](https://dart.dev/effective-dart).
- Use meaningful names for variables, classes, and functions.
- Keep functions focused and maintainable.
- Follow the existing MVVM-style architecture and keep UI, application state, and business logic separate.
- Handle loading, error, and empty states.
- Avoid unnecessary dependencies.
- Format code with `dart format lib test`.
- Run `flutter analyze` before submitting.

### Python

- Follow [PEP 8](https://peps.python.org/pep-0008/).
- Use type hints where appropriate.
- Write docstrings for modules, classes, and functions.
- Handle exceptions and invalid input properly.
- Run `pylint` or `flake8` when modifying Python utilities.

### Documentation

- Update relevant README files when behavior changes.
- Document important architectural decisions.
- Comment complex logic where needed.
- Keep setup instructions and configuration examples accurate.
- Document public APIs and key service interfaces.

## Commit Guidelines

Use clear, descriptive commit messages in this format:

```text
type: Brief, imperative description (max 72 chars)

- Optional bullet points with additional details
- Reference related issues, e.g. Closes #42
```

| Type | Purpose |
|---|---|
| `feat` | A new feature |
| `fix` | A bug fix |
| `docs` | Documentation changes |
| `refactor` | Code restructuring without behavior change |
| `perf` | Performance improvements |
| `test` | Adding or updating tests |
| `chore` | Maintenance and configuration |

**Examples**

```text
feat: Add multiplayer room invitation flow
fix: Handle player disconnection during active games
perf: Optimize game stage synchronization
refactor: Improve authentication state management
docs: Update localization setup instructions
```

### Branch naming

Create a separate branch for each change, named by type and topic:

```text
feat/room-invite-flow
fix/presence-disconnect-cleanup
docs/update-setup-guide
```

## Before You Submit

Run through this checklist before opening a pull request:

- [ ] `flutter test` passes
- [ ] `flutter analyze` reports no new errors
- [ ] `dart format lib test` has been run
- [ ] New features and changed flows work as expected
- [ ] Existing functionality is unaffected (no regressions)
- [ ] Relevant documentation is updated
- [ ] No secrets, credentials, or personal data are included

**For multiplayer-related changes**, also test the relevant scenarios:

- Room creation and joining with a room code
- State synchronization between multiple players
- Disconnect and reconnect behavior

## Pull Request Guidelines

1. Create a separate branch for your changes.
2. Keep the PR focused and avoid unrelated modifications.
3. Describe what you changed and why.
4. Reference related issues (for example, `Closes #42`).
5. Include screenshots or recordings for UI changes.
6. List the tests and validation steps you performed.
7. Disclose any known limitations.
8. Complete the checklist in `.github/pull_request_template.md`.

All pull requests are reviewed before merging. Reviews are done by volunteers, so please be patient, and feel free to leave a polite nudge if a PR has had no response for a while.

## Reporting Security Issues

> ⚠️ **Do not open public issues or discussions for suspected security vulnerabilities.**

Report them through [GitHub Private Vulnerability Reporting](../../security/advisories/new) if enabled. If it is unavailable, contact the repository maintainer directly. Include a description, reproduction steps, potential impact, affected components, and a suggested fix if you have one.

See [SECURITY.md](SECURITY.md) for the full disclosure policy.

## Documentation and Help

- [README.md](README.md): project overview and setup
- [SECURITY.md](SECURITY.md): security policy and vulnerability reporting
- [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md): community guidelines
- [CHANGELOG.md](CHANGELOG.md): project changes and updates
- [Application README](playbit/README.md): application-specific documentation
- [Library README](playbit/lib/README.md): library structure and implementation details
- [Helper Scripts Documentation](appendices/helper_scripts/README.md): localization and content-generation tools

Have a question? Open a GitHub discussion or issue and we'll help.

## Licensing

Playbit is distributed under the **GNU General Public License v3.0 (GPL-3.0)**.

By submitting a contribution, you agree that it will be distributed under the project's license. Please make sure you have the right to submit any code, assets, or other materials you contribute.

See [LICENSE](LICENSE) for the full text.

---

<div align="center">

**Thank you for contributing to Playbit!**

Let's build better multiplayer experiences together. 🚀

</div>

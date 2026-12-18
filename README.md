\# Playbit\
\
\<div align="center">\
\
\### Multiplayer Social Gaming, Reimagined.\
\
A cross-platform multiplayer social party game built with Flutter, Dart, and Firebase.\
\
[![License: GPL v3]\(https\://img.shields.io/badge/License-GPLv3-blue.svg)]\(LICENSE)\
[![Flutter]\(https\://img.shields.io/badge/Flutter-3.8%2B-02569B?logo=flutter&logoColor=white)]\(https\://flutter.dev)\
[![Dart]\(https\://img.shields.io/badge/Dart-3.8%2B-0175C2?logo=dart&logoColor=white)]\(https\://dart.dev)\
[![Platforms]\(https\://img.shields.io/badge/Platforms-Android%20%7C%20iOS%20%7C%20Web-4CAF50)]\(#)\
[![Backend]\(https\://img.shields.io/badge/Backend-Firebase-FFCA28?logo=firebase&logoColor=black)]\(https\://firebase.google.com)\
\
\</div>\
\
Playbit is a cross-platform multiplayer gaming experience designed to bring people together through interactive challenges, competitive mini-games, and real-time social experiences.\
\
Players can create private rooms, invite friends, join sessions using unique room codes, and compete across multiple game stages with synchronized gameplay and shared scoreboards.\
\
Built with Flutter and Firebase, Playbit combines real-time multiplayer functionality, player presence, authentication, and interactive game mechanics in a single application.\
\
\---\
\
\## Table of Contents\
\
\- [Project Overview]\(#project-overview)\
\- [Demo Media]\(#demo-media)\
\- [Core Features]\(#core-features)\
\- [Gameplay and Stage System]\(#gameplay-and-stage-system)\
\- [Architecture]\(#architecture)\
\- [Technology Stack]\(#technology-stack)\
\- [Repository Layout]\(#repository-layout)\
\- [Getting Started]\(#getting-started)\
\- [Configuration and Secrets]\(#configuration-and-secrets)\
\- [Run Modes]\(#run-modes-production-vs-sandbox)\
\- [Localization and Content Pipeline]\(#localization-and-content-pipeline)\
\- [Testing and Quality Checks]\(#testing-and-quality-checks)\
\- [Contributing]\(#contributing)\
\- [Security]\(#security)\
\- [License]\(#license)\
\- [Additional Documentation]\(#additional-documentation)\
\
\## Project Overview\
\
Playbit is designed for multiplayer social gaming experiences where players can connect, interact, and compete in private game sessions.\
\
The application supports:\
\
\- User registration and authentication.\
\- Private multiplayer room creation.\
\- Joining existing rooms through room codes.\
\- Configurable game stages and gameplay options.\
\- Real-time player synchronization.\
\- Multiplayer scoring and winner determination.\
\- Player presence and disconnect handling.\
\
The Flutter application is organized around an MVVM-style architecture with clear separation between UI, application state, and backend-facing logic.\
\
\### Application Structure\
\
\| Layer | Responsibility |\
\|---|---|\
\| Screens | UI screens, widgets, and user interactions |\
\| ViewModels | Application state, game orchestration, and room lifecycle |\
\| Models / Services | Data structures, Firebase integration, and business logic |\
\
Supporting development resources, localization utilities, and experimental gameplay implementations are maintained in the \`appendices/\` directory.\
\
\## Demo Media\
\
\<h3 align="center">Mobile Experience & Gameplay\</h3>\
\
\<table align="center">\
&#x20; \<tr>\
&#x20;   \<td align="center" width="50%">\
&#x20;     \<video src="https\://github.com/user-attachments/assets/13d70bfb-78f4-4d57-a169-067f1f0b7b47" autoplay loop muted playsinline width="60%">\</video>\
&#x20;   \</td>\
&#x20;   \<td align="center" width="50%">\
&#x20;     \<img src="docs/example_01.png" width="60%" alt="Playbit mobile application screenshot">\
&#x20;   \</td>\
&#x20; \</tr>\
\</table>\
\
\<h3 align="center">Web & Desktop Interface\</h3>\
\
\<table align="center">\
&#x20; \<tr>\
&#x20;   \<td align="center" width="50%">\
&#x20;     \<img src="docs/example_02.png" width="90%" alt="Playbit desktop interface">\
&#x20;   \</td>\
&#x20;   \<td align="center" width="50%">\
&#x20;     \<img src="docs/example_03.png" width="90%" alt="Playbit web interface">\
&#x20;   \</td>\
&#x20; \</tr>\
\</table>\
\
\## Core Features\
\
\### Multiplayer Experience\
\- Cross-platform application supporting Android, iOS, and Web.\
\- Private room creation and room-code-based joining.\
\- Multiplayer session management.\
\- Configurable stages and gameplay options.\
\- Shared scoreboards and final winner summaries.\
\
\### Real-Time Synchronization\
\- Firebase Cloud Firestore for multiplayer game state.\
\- Firebase Realtime Database for player presence.\
\- Disconnect detection and cleanup.\
\- Dedicated synchronization services for player and game state management.\
\
\### Authentication and Profiles\
\- Email and password authentication through Firebase Authentication.\
\- Player account management.\
\- Avatar upload integration through Cloudinary.\
\
\### Interactive Gameplay\
\- Six distinct game stages.\
\- Multiple rounds with score aggregation.\
\- Optional gameplay modes.\
\- Speech-to-text-based forbidden word detection.\
\
\### Localization\
\- Multilingual localization infrastructure.\
\- Runtime text loading through JSON resources.\
\- Currently configured with 133 language keys, including English.\
\
\### Development Sandbox\
\- Fake service implementations for local development.\
\- Offline UI and navigation testing.\
\- Deterministic gameplay flows without initializing Firebase.\
\
\## Gameplay and Stage System\
\
A typical Playbit multiplayer session follows this flow:\
\
1\. \*\*Authentication:\*\* Players sign up or log in.\
2\. \*\*Room Creation:\*\* One player creates a private room.\
3\. \*\*Invitation:\*\* Other players join using the room code.\
4\. \*\*Configuration:\*\* The host configures game stages and available options.\
5\. \*\*Synchronization:\*\* Players wait until the session is ready.\
6\. \*\*Gameplay:\*\* Participants compete across multiple rounds.\
7\. \*\*Results:\*\* The application calculates scores and displays the final winner.\
\
\### Available Game Stages\
\
\| Stage | Game |\
\|---|---|\
\| Level 1 | Trivia Blitz |\
\| Level 2 | Wheel & Cups |\
\| Level 3 | Brain Teaser |\
\| Level 4 | Social Guess |\
\| Level 5 | Whack-a-Mole |\
\| Level 6 | Prisoner's Dilemma |\
\
\### Optional Gameplay Modes\
\
\*\*Drinking Mode\*\*\
\
Introduces optional player penalties based on individual round outcomes.\
\
\*\*Forbidden Words Mode\*\*\
\
Uses speech-to-text functionality to detect restricted words and apply gameplay penalties.\
\
\## Architecture\
\
Playbit follows a layered MVVM-style architecture to separate presentation, application orchestration, and backend interactions.\
\
\### Application Layers\
\
\`\`\`text\
Flutter Application\
&#x20;       |\
&#x20;       v\
+---------------------------+\
\|       Presentation        |\
\|  Screens / Flutter Widgets|\
+---------------------------+\
&#x20;       |\
&#x20;       v\
+---------------------------+\
\|        ViewModel          |\
\|                           |\
\| Room & Player Management  |\
\| Game State Orchestration  |\
\| Stage Management          |\
\| Session Synchronization   |\
+---------------------------+\
&#x20;       |\
&#x20;       v\
+---------------------------+\
\|      Models / Services    |\
\|                           |\
\| Authentication            |\
\| Firebase Integration      |\
\| Game Logic                |\
\| Presence Management       |\
\| Data Models               |\
+---------------------------+\
&#x20;       |\
&#x20;       v\
+---------------------------+\
\|       Backend Services    |\
\|                           |\
\| Firebase Authentication  |\
\| Cloud Firestore           |\
\| Firebase Realtime Database|\
\| Cloudinary                |\
+---------------------------+\
\`\`\`\
\
\### Backend Responsibilities\
\
\| Service | Responsibility |\
\|---|---|\
\| Firebase Authentication | User registration and authentication |\
\| Cloud Firestore | Room documents, players, levels, rounds, and scores |\
\| Firebase Realtime Database | Player presence and disconnect signaling |\
\| Cloudinary | Avatar image uploads |\
\
Game synchronization and state progression are coordinated through dedicated services, including \`sync_players\`, \`presence\`, and stage managers under:\
\
\`model_view/room/game/Levels/\`\
\
\## Technology Stack\
\
\| Category | Technologies |\
\|---|---|\
\| Mobile Development | Flutter, Dart |\
\| Application Architecture | MVVM-style architecture |\
\| Authentication | Firebase Authentication |\
\| Database | Cloud Firestore |\
\| Real-Time Presence | Firebase Realtime Database |\
\| Media Uploads | Cloudinary |\
\| Localization | JSON-based translation resources |\
\| Speech Recognition | Speech-to-text integration |\
\| Development Tools | Android Studio, VS Code |\
\| Helper Scripts | Python |\
\
\## Repository Layout\
\
\`\`\`text\
playbit/\
|\
\|-- .github/\
\|   |-- ISSUE_TEMPLATE/\
\|   |-- pull_request_template.md\
|\
\|-- docs/\
\|   |-- example_01.png\
\|   |-- example_02.png\
\|   |-- example_03.png\
\|   |-- example.mp4\
|\
\|-- playbit/\
\|   |-- lib/\
\|   |   |-- Screens/\
\|   |   |-- model_view/\
\|   |   |-- models/\
\|   |   |-- debug/\
\|   |   |-- main.dart\
\|   |   |-- constants.dart\
\|   |\
\|   |-- assets/\
\|   |   |-- texts/\
\|   |   |-- audio/\
\|   |   |-- sprites/\
\|   |   |-- images/\
\|   |\
\|   |-- test/\
\|   |-- pubspec.yaml\
\|   |-- .env.example\
|\
\|-- appendices/\
\|   |-- readme.md\
\|   |-- helper_scripts/\
\|   |-- experimental_game_level_hight/\
|\
\|-- README.md\
\|-- CONTRIBUTING.md\
\|-- SECURITY.md\
\|-- CODE_OF_CONDUCT.md\
\|-- CHANGELOG.md\
\|-- LICENSE\
\`\`\`\
\
\## Getting Started\
\
\### Prerequisites\
\
Before running Playbit, ensure you have:\
\
\- Flutter SDK compatible with \`sdk: ^3.8.1\`.\
\- Dart SDK (included with Flutter).\
\- Android Studio or VS Code with Flutter and Dart extensions.\
\- Android emulator/device or iOS simulator/device.\
\- Python 3.8+ (only required for helper scripts).\
\
\### Clone the Repository\
\
\`\`\`bash\
git clone https\://github.com/y-haviv/playbit-multiplayer-game.git\
\
cd playbit-multiplayer-game/playbit\
\`\`\`\
\
\### Install Dependencies\
\
\`\`\`bash\
flutter pub get\
\`\`\`\
\
\### Run the Application\
\
\*\*Production-style mode:\*\*\
\
\`\`\`bash\
flutter run --dart-define=DEBUG_MODE=false\
\`\`\`\
\
Uses real Firebase and backend service implementations.\
\
\*\*Sandbox mode:\*\*\
\
\`\`\`bash\
flutter run --dart-define=DEBUG_MODE=true\
\`\`\`\
\
Uses fake services and debug helpers for local development and testing.\
\
If \`DEBUG_MODE\` is omitted, the application defaults to \`false\`.\
\
\### Build the Application\
\
\*\*Android APK\*\*\
\
\`\`\`bash\
flutter build apk --release\
\`\`\`\
\
\*\*Android App Bundle\*\*\
\
\`\`\`bash\
flutter build appbundle --release\
\`\`\`\
\
\*\*Web\*\*\
\
\`\`\`bash\
flutter build web --release\
\`\`\`\
\
\*\*iOS\*\*\
\
\`\`\`bash\
flutter build ios --release\
\`\`\`\
\
iOS builds require macOS and Xcode.\
\
\## Configuration and Secrets\
\
Playbit excludes sensitive configuration files from version control.\
\
\### Firebase Native Configuration\
\
Add the following files locally:\
\
\*\*Android\*\*\
\
\`\`\`text\
playbit/android/app/google-services.json\
\`\`\`\
\
\*\*iOS\*\*\
\
\`\`\`text\
playbit/ios/Runner/GoogleService-Info.plist\
\`\`\`\
\
These files are already included in \`.gitignore\`.\
\
\### Environment Configuration\
\
Navigate to the application directory:\
\
\`\`\`bash\
cd playbit\
\`\`\`\
\
Create your environment file:\
\
\`\`\`bash\
cp .env.example .env\
\`\`\`\
\
\*\*Windows PowerShell:\*\*\
\
\`\`\`powershell\
Copy-Item .env.example .env\
\`\`\`\
\
Configure the required environment variables:\
\
\`\`\`env\
FIREBASE_API_KEY=\
FIREBASE_AUTH_DOMAIN=\
FIREBASE_PROJECT_ID=\
FIREBASE_STORAGE_BUCKET=\
FIREBASE_MESSAGING_SENDER_ID=\
FIREBASE_APP_ID=\
FIREBASE_DATABASE_URL=\
\
CLOUDINARY_CLOUD_NAME=\
CLOUDINARY_UPLOAD_PRESET=\
\`\`\`\
\
Use your own Firebase and Cloudinary project credentials.\
\
Never commit production credentials, private keys, or sensitive configuration files.\
\
\## Run Modes (Production vs Sandbox)\
\
\### Production Mode — \`DEBUG_MODE=false\`\
\
\- Initializes real Firebase services.\
\- Uses Firebase Authentication.\
\- Uses Cloud Firestore and Realtime Database.\
\- Uses real user and game service implementations.\
\- Intended for multiplayer integration and backend validation.\
\
\### Sandbox Mode — \`DEBUG_MODE=true\`\
\
\- Uses fake authentication implementations.\
\- Uses fake room and game synchronization services.\
\- Supports local navigation and UI development.\
\- Enables deterministic gameplay testing.\
\- Does not initialize Firebase in \`main.dart\`.\
\
\## Localization and Content Pipeline\
\
Runtime localization is loaded from:\
\
\`\`\`text\
playbit/assets/texts/static_text.json\
\`\`\`\
\
\### Game Content Resources\
\
\`\`\`text\
playbit/assets/texts/lv01_questions.json\
playbit/assets/texts/lv02_wheel.json\
playbit/assets/texts/lv03.json\
playbit/assets/texts/lv04.json\
\`\`\`\
\
\### Helper Scripts\
\
Additional content-generation and translation utilities are available in:\
\
\`\`\`text\
appendices/helper_scripts/\
\`\`\`\
\
Install the required Python dependencies:\
\
\`\`\`bash\
cd appendices/helper_scripts\
\
pip install -r requirements.txt\
\`\`\`\
\
Configure the environment:\
\
\`\`\`bash\
cp .env.example .env\
\`\`\`\
\
\### CLI Examples\
\
\*\*Fetch trivia questions:\*\*\
\
\`\`\`bash\
python main.py fetch --source trivia --out output.json --amount 25\
\`\`\`\
\
\*\*Generate AI-powered questions:\*\*\
\
\`\`\`bash\
python main.py fetch --source ai --out output.json --amount 10\
\`\`\`\
\
Requires an \`OPENAI_API_KEY\`.\
\
\*\*Translate existing JSON content:\*\*\
\
\`\`\`bash\
python main.py translate --file path/to/file.json\
\`\`\`\
\
\## Testing and Quality Checks\
\
Run the following commands before submitting changes.\
\
\*\*Static analysis:\*\*\
\
\`\`\`bash\
flutter analyze\
\`\`\`\
\
\*\*Run tests:\*\*\
\
\`\`\`bash\
flutter test\
\`\`\`\
\
\*\*Format code:\*\*\
\
\`\`\`bash\
flutter format lib test\
\`\`\`\
\
Current automated test coverage is minimal. The existing \`playbit/test/widget_test.dart\` is still a template-style starter test.\
\
Contributions that improve unit, widget, and integration test coverage are welcome.\
\
\## Contributing\
\
Contributions are welcome, including:\
\
\- New gameplay features.\
\- UI/UX improvements.\
\- Bug fixes and performance improvements.\
\- Architecture improvements.\
\- Test coverage.\
\- Localization and documentation.\
\
Before contributing, please review:\
\
\- [CONTRIBUTING.md]\(CONTRIBUTING.md)\
\- Issue templates in \`.github/ISSUE_TEMPLATE/\`\
\- Pull request checklist in \`.github/pull_request_template.md\`\
\
For significant changes, open an issue first to discuss the proposed implementation.\
\
\## Security\
\
Security is an important part of Playbit.\
\
Please do not disclose vulnerabilities through public GitHub issues or discussions.\
\
Read [SECURITY.md]\(SECURITY.md) for vulnerability reporting instructions and responsible disclosure guidelines.\
\
\## License\
\
Playbit is distributed under the \*\*GNU General Public License v3.0 (GPL-3.0)\*\*.\
\
See [LICENSE]\(LICENSE) for the complete license text.\
\
\## Additional Documentation\
\
\- [CHANGELOG.md]\(CHANGELOG.md)\
\- [CODE_OF_CONDUCT.md]\(CODE_OF_CONDUCT.md)\
\- [Application README]\(playbit/README.md)\
\- [Library README]\(playbit/lib/README.md)\
\- [Appendices Documentation]\(appendices/readme.md)\
\- [Helper Scripts Documentation]\(appendices/helper_scripts/README.md)\
\- [Experimental Gameplay Documentation]\(appendices/experimental_game_level_hight/README.md)\
\
\---\
\
\<div align="center">\
\
\*\*Playbit — Play Together. Connect Better.\*\*\
\
Built with Flutter and Firebase.\
\
\</div>\
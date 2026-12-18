\# Playbit — Cross-Platform Social Party Game\
\
Playbit is a multiplayer social party game built with Flutter and Dart. It allows groups of friends to create private rooms, join multiplayer sessions, and compete across a collection of short, interactive mini-games.\
\
This document provides a technical overview of the application architecture, code organization, game mechanics, feature implementation, backend integration, and developer workflows.\
\
\---\
\
\## Table of Contents\
\
1\. [Overview]\(#overview)\
2\. [Application Architecture]\(#application-architecture)\
3\. [Game Flow and Stages]\(#game-flow-and-stages)\
4\. [User System and Authentication]\(#user-system-and-authentication)\
5\. [Game Modes and Rules]\(#game-modes-and-rules)\
6\. [Code Structure and Organization]\(#code-structure-and-organization)\
7\. [Key Features and Implementation]\(#key-features-and-implementation)\
8\. [Backend Integration]\(#backend-integration)\
9\. [Localization System]\(#localization-system)\
10\. [Development Sandbox and Testing]\(#development-sandbox-and-testing)\
11\. [Building and Running]\(#building-and-running)\
12\. [Troubleshooting]\(#troubleshooting)\
13\. [Next Steps for Development]\(#next-steps-for-development)\
\
\---\
\
\## Overview\
\
Playbit enables groups of friends to join private multiplayer rooms and compete through a series of short, fast-paced mini-games.\
\
The application focuses on social interaction, real-time synchronization, modular game stages, and a responsive experience across Android, iOS, and Web.\
\
\### Key Characteristics\
\
\- Cross-platform Flutter application targeting Android, iOS, and Web.\
\- Real-time multiplayer functionality using Firebase.\
\- MVVM-inspired architecture with separation of presentation and application logic.\
\- Modular game-stage organization.\
\- Private room creation and joining through unique room codes.\
\- Player presence and synchronization.\
\- Localization infrastructure supporting more than 100 language keys.\
\- Development sandbox with fake services for local testing.\
\
\---\
\
\## Application Architecture\
\
\### MVVM Pattern\
\
Playbit follows the Model–View–ViewModel (MVVM) architectural pattern to organize application responsibilities and separate UI components from application logic.\
\
\`\`\`text\
┌───────────────────────────────────────────────────────┐\
│                    VIEW LAYER                          │\
│                                                       │\
│  Screens and Flutter Widgets                          │\
│  - Displays application UI                            │\
│  - Handles user interactions                          │\
│  - Observes application state                          │\
└───────────────────────┬───────────────────────────────┘\
&#x20;                       │\
&#x20;                       │ Observes state / sends events\
&#x20;                       ▼\
┌───────────────────────────────────────────────────────┐\
│                 VIEWMODEL LAYER                        │\
│                                                       │\
│  model_view/                                          │\
│  - Manages screen and game state                      │\
│  - Coordinates application operations                 │\
│  - Handles feature-level business logic               │\
│  - Coordinates backend communication                  │\
└───────────────────────┬───────────────────────────────┘\
&#x20;                       │\
&#x20;                       │ Uses\
&#x20;                       ▼\
┌───────────────────────────────────────────────────────┐\
│                    MODEL LAYER                         │\
│                                                       │\
│  models/                                              │\
│  - Data models and DTOs                               │\
│  - Data structures                                    │\
│  - Backend-facing operations                          │\
│  - Local data handling                                │\
└───────────────────────┬───────────────────────────────┘\
&#x20;                       │\
&#x20;                       ▼\
┌───────────────────────────────────────────────────────┐\
│              EXTERNAL SERVICES                         │\
│                                                       │\
│  Firebase Authentication                             │\
│  Cloud Firestore                                      │\
│  Firebase Realtime Database                           │\
│  Cloudinary                                           │\
└───────────────────────────────────────────────────────┘\
\`\`\`\
\
\### Architectural Benefits\
\
\- \*\*Separation of Concerns\*\* — UI components remain separate from game and application logic.\
\- \*\*Maintainability\*\* — Features can be modified without unnecessarily affecting unrelated screens.\
\- \*\*Reusability\*\* — ViewModels and data structures can be reused across application components.\
\- \*\*Testability\*\* — Application logic can be tested independently from UI components.\
\- \*\*Extensibility\*\* — New game stages and features can follow existing organizational patterns.\
\
\---\
\
\## Game Flow and Stages\
\
\### Typical User Session\
\
A typical Playbit session follows this flow:\
\
\`\`\`text\
1\. Authentication\
&#x20;  ├── Sign up using email and password\
&#x20;  └── Sign in or restore an existing session\
\
2\. Room Management\
&#x20;  ├── Create a private room\
&#x20;  └── Join an existing room using its code\
\
3\. Game Configuration\
&#x20;  ├── Configure the number of rounds\
&#x20;  ├── Enable or disable optional game modes\
&#x20;  └── Wait for players to get ready\
\
4\. Gameplay\
&#x20;  ├── Stage 1: Trivia Blitz\
&#x20;  ├── Stage 2: Wheel & Cups\
&#x20;  ├── Stage 3: Brain Teaser\
&#x20;  ├── Stage 4: Social Guess\
&#x20;  ├── Stage 5: Whack-a-Mole\
&#x20;  └── Stage 6: Prisoner's Dilemma\
\
5\. Results\
&#x20;  ├── Display final scoreboard\
&#x20;  ├── Announce the winner\
&#x20;  └── Play again or leave the room\
\`\`\`\
\
\### Game Stages\
\
\#### 1. Trivia Blitz\
\
\- \*\*Mechanics:\*\* Multiple-choice trivia questions.\
\- \*\*Duration:\*\* Approximately 60 seconds per question, configurable.\
\- \*\*Scoring:\*\* Points are awarded based on answer correctness and response speed.\
\- \*\*Implementation Areas:\*\* Trivia-related screens and game ViewModels.\
\- \*\*Gameplay Flow:\*\*\
&#x20; 1\. Display a question with four answer options.\
&#x20; 2\. Player selects an answer.\
&#x20; 3\. Display correctness feedback.\
&#x20; 4\. Update the player's score.\
\
\#### 2. Wheel & Cups\
\
\- \*\*Mechanics:\*\* A spinning wheel with randomized outcomes.\
\- \*\*Duration:\*\* Approximately 30–45 seconds per round.\
\- \*\*Scoring:\*\* Outcomes determine applicable points, bonuses, or penalties.\
\- \*\*Implementation Areas:\*\* Wheel-related screens and game data structures.\
\- \*\*Gameplay Flow:\*\*\
&#x20; 1\. Display and animate the wheel.\
&#x20; 2\. Determine the stopping segment.\
&#x20; 3\. Calculate the corresponding outcome.\
&#x20; 4\. Apply the result to the player's score.\
\
\#### 3. Brain Teaser\
\
\- \*\*Mechanics:\*\* Time-limited logic, mathematical, and pattern-recognition challenges.\
\- \*\*Duration:\*\* Approximately 45–90 seconds per puzzle.\
\- \*\*Scoring:\*\* Correct answers earn points, with optional speed bonuses.\
\- \*\*Implementation Areas:\*\* Puzzle screens and game data structures.\
\- \*\*Gameplay Flow:\*\*\
&#x20; 1\. Display a puzzle.\
&#x20; 2\. Player submits an answer.\
&#x20; 3\. Validate the submitted answer.\
&#x20; 4\. Update the score.\
\
\#### 4. Social Guess\
\
\- \*\*Mechanics:\*\* Players predict other players' answers or rankings.\
\- \*\*Duration:\*\* Two phases: an answer phase and a prediction phase.\
\- \*\*Scoring:\*\* Points are based on how accurately players predict other participants' responses.\
\- \*\*Implementation Areas:\*\* Social game screens and prediction logic.\
\- \*\*Gameplay Flow:\*\*\
&#x20; 1\. Display a question, such as "How many push-ups can you do?"\
&#x20; 2\. Players submit their answers privately.\
&#x20; 3\. Once answers are collected, players predict other participants' answers.\
&#x20; 4\. Calculate scores based on prediction accuracy.\
\
\#### 5. Whack-a-Mole\
\
\- \*\*Mechanics:\*\* Tap-based reaction challenges inspired by Whack-a-Mole.\
\- \*\*Duration:\*\* Approximately 30 seconds of active gameplay.\
\- \*\*Scoring:\*\* Points depend on successful taps and reaction accuracy.\
\- \*\*Implementation Areas:\*\* Reaction-stage screens and sprite/animation assets.\
\- \*\*Gameplay Flow:\*\*\
&#x20; 1\. Targets appear at different screen positions.\
&#x20; 2\. Players tap targets before they disappear.\
&#x20; 3\. Successful and missed interactions are evaluated.\
&#x20; 4\. Update the player's score.\
\
\#### 6. Prisoner's Dilemma\
\
\- \*\*Mechanics:\*\* A strategic multiplayer game inspired by the classic Prisoner's Dilemma.\
\- \*\*Duration:\*\* Multiple rounds, approximately 30 seconds each.\
\- \*\*Scoring:\*\* Individual and group outcomes depend on the combined player decisions.\
\- \*\*Implementation Areas:\*\* Decision-stage screens and game logic.\
\- \*\*Gameplay Flow:\*\*\
&#x20; 1\. Players choose to cooperate or defect.\
&#x20; 2\. Apply the configured payoff rules.\
&#x20; 3\. Calculate individual and collective outcomes.\
&#x20; 4\. Update player scores.\
\
\---\
\
\## User System and Authentication\
\
\### Registration and Login\
\
\*\*Implementation area:\*\* \`Screens/authorization/\`\
\
The authentication flow supports:\
\
\- \*\*Email Authentication\*\* — Registration and sign-in using email and password.\
\- \*\*Password Recovery\*\* — Password reset through the registered email address.\
\- \*\*Session Persistence\*\* — Restoration of authenticated sessions across application launches.\
\
Firebase Authentication handles the authentication workflow.\
\
\### User Profiles\
\
\*\*Implementation areas:\*\*\
\- \`model_view/user_data_view_model.dart\`\
\- \`models/\`\
\
Profile information includes:\
\
\- Username or display name.\
\- Age.\
\- Language preference.\
\- Avatar selection.\
\- Audio preferences.\
\- Display preferences.\
\- Other user-specific settings.\
\
\### Profile Image Management\
\
Cloudinary is used for avatar image uploads. The resulting image URL can be associated with the player's profile data.\
\
\### Session and Reconnection\
\
The application supports session-related functionality such as:\
\
\- Persistent authentication.\
\- Handling player disconnections.\
\- Reconnecting to multiplayer sessions.\
\- Restoring relevant room state when supported by the current session implementation.\
\- Logging out and returning to the authentication flow.\
\
\---\
\
\## Game Modes and Rules\
\
\### Drinking Mode\
\
An optional game mode that applies additional penalties or rewards across game stages.\
\
\*\*Mechanics:\*\*\
\- Configurable as a global game mode.\
\- Certain game outcomes can assign drinking-related penalties.\
\- Related counters can be displayed alongside player scores.\
\
\*\*Implementation responsibilities:\*\*\
\- A configuration flag controls whether the mode is enabled.\
\- Game logic evaluates the configured rules.\
\- UI components display relevant penalties or counters.\
\
\*\*Implementation area:\*\* \`model_view/\` and game-stage logic.\
\
\### Forbidden Words Mode\
\
A game mode that uses speech recognition to detect predefined forbidden words.\
\
\*\*Mechanics:\*\*\
\- Players receive a list of forbidden words before gameplay.\
\- Speech recognition processes spoken input.\
\- Recognized text is compared with the forbidden-word list.\
\- A matching word can trigger a configured penalty.\
\
\*\*Implementation responsibilities:\*\*\
\- Speech-to-text integration.\
\- Forbidden-word matching.\
\- Game-rule evaluation.\
\- Penalty handling.\
\
\*\*Implementation areas:\*\* \`model_view/\` and \`models/\`.\
\
\---\
\
\## Code Structure and Organization\
\
\### Directory Layout\
\
The following structure describes the main application organization:\
\
\`\`\`text\
playbit/\
├── lib/\
│   ├── main.dart\
│   ├── constants.dart\
│   │\
│   ├── model_view/\
│   │   ├── user_data_view_model.dart\
│   │   ├── authorization/\
│   │   └── room/\
│   │       └── game/\
│   │           └── Levels/\
│   │\
│   ├── models/\
│   │   ├── authorization/\
│   │   ├── data/\
│   │   └── structures/\
│   │\
│   ├── Screens/\
│   │   ├── authorization/\
│   │   ├── main_components/\
│   │   ├── room/\
│   │   └── menu/\
│   │\
│   ├── assets/\
│   │   └── texts/\
│   │       ├── static_text.json\
│   │       ├── lv01_questions.json\
│   │       ├── lv02_wheel.json\
│   │       ├── lv03.json\
│   │       └── lv04.json\
│   │\
│   ├── debug/\
│   │   ├── fake_models/\
│   │   ├── fake_screens/\
│   │   ├── fake_view_model/\
│   │   └── helpers/\
│   │\
│   └── web/\
│\
├── android/\
├── ios/\
├── web/\
├── test/\
├── pubspec.yaml\
└── analysis_options.yaml\
\`\`\`\
\
\### Key Files and Their Responsibilities\
\
\#### \`lib/main.dart\`\
\
Application entry point responsible for:\
\
\- Initializing the application.\
\- Setting up Firebase when real services are enabled.\
\- Configuring the root application widget.\
\- Setting up initial navigation and application configuration.\
\
\#### \`lib/constants.dart\`\
\
Contains shared constants and application configuration values where applicable.\
\
\#### \`lib/model_view/user_data_view_model.dart\`\
\
Responsible for user-related application state, such as:\
\
\- Current user information.\
\- Authentication-related state.\
\- Profile updates.\
\- User preferences.\
\
\#### \`lib/model_view/room/\`\
\
Contains room-related and game-related ViewModels.\
\
Examples of responsibilities include:\
\
\- Managing room state.\
\- Synchronizing player information.\
\- Coordinating game stages.\
\- Managing round progression.\
\- Handling game-specific state.\
\
\#### \`lib/models/\`\
\
Contains data models and backend-facing structures.\
\
Examples include:\
\
\- Player information.\
\- Trivia questions.\
\- Game rounds.\
\- Scores.\
\- Room-related data.\
\
\#### \`lib/Screens/room/\`\
\
Contains the UI screens associated with multiplayer rooms and individual game stages.\
\
\#### \`lib/debug/\`\
\
Provides fake implementations and development utilities for testing application flows without relying on live backend services.\
\
\---\
\
\## Key Features and Implementation\
\
\### Real-Time Multiplayer\
\
Playbit uses Firebase Realtime Database for player presence and real-time synchronization, with Cloud Firestore used for application and game data.\
\
\*\*General synchronization flow:\*\*\
\
1\. Players join a shared multiplayer room.\
2\. Clients observe relevant room and game-state updates.\
3\. A player submits an action.\
4\. The corresponding application logic updates shared state.\
5\. Other connected clients receive relevant updates.\
6\. The game progresses when its configured conditions are satisfied.\
\
\*\*Example: Trivia Round\*\*\
\
\`\`\`text\
Game State\
&#x20;  |\
&#x20;  v\
Player A selects an answer\
&#x20;  |\
&#x20;  v\
Answer is submitted\
&#x20;  |\
&#x20;  v\
Shared game state is updated\
&#x20;  |\
&#x20;  v\
Other players receive relevant updates\
&#x20;  |\
&#x20;  v\
Round completion is evaluated\
&#x20;  |\
&#x20;  v\
Game advances to the next question\
\`\`\`\
\
\### Animations and UI\
\
The application uses Flutter's animation capabilities to support interactive gameplay.\
\
Examples include:\
\
\- Wheel rotation animations.\
\- Game-stage transitions.\
\- Score update animations.\
\- Interactive game elements.\
\
Relevant Flutter APIs include:\
\
\- \`AnimationController\`\
\- \`Tween\`\
\- \`CustomPainter\`\
\
Game-related visual assets are organized within the application's asset directories.\
\
\---\
\
\## Backend Integration\
\
\### Firebase Services\
\
Playbit integrates the following Firebase services:\
\
\| Service | Responsibility |\
\|---|---|\
\| Firebase Authentication | Email/password authentication |\
\| Cloud Firestore | Application and game data |\
\| Firebase Realtime Database | Player presence and real-time synchronization |\
\
\### Configuration\
\
Firebase native configuration files are required for platform-specific builds.\
\
\*\*Android:\*\*\
\
\`\`\`text\
playbit/android/app/google-services.json\
\`\`\`\
\
\*\*iOS:\*\*\
\
\`\`\`text\
playbit/ios/Runner/GoogleService-Info.plist\
\`\`\`\
\
These configuration files should not be committed to public source control.\
\
\### Third-Party Integrations\
\
\#### Trivia API\
\
The trivia functionality uses external question sources.\
\
General responsibilities include:\
\
\- Retrieving trivia questions.\
\- Parsing question responses.\
\- Mapping question data into application models.\
\- Providing questions to the trivia gameplay flow.\
\
\#### Cloudinary\
\
Used for uploading player avatar images and managing their associated image URLs.\
\
\#### Speech-to-Text\
\
The Forbidden Words mode explores speech recognition for detecting predefined words during gameplay.\
\
The implementation depends on the configured speech-recognition integration and supported platform capabilities.\
\
\---\
\
\## Localization System\
\
Playbit includes localization infrastructure for managing UI text and game content across multiple languages.\
\
\### Content Files\
\
Localized and game-related content is organized under:\
\
\`\`\`text\
playbit/lib/assets/texts/\
├── static_text.json\
├── lv01_questions.json\
├── lv02_wheel.json\
├── lv03.json\
└── lv04.json\
\`\`\`\
\
\### Example Localization Entry\
\
\`\`\`json\
{\
&#x20; "app_name": "Playbit",\
&#x20; "login": "Login",\
&#x20; "username": "Username",\
&#x20; "password": "Password",\
&#x20; "stage_trivia": "Trivia",\
&#x20; "stage_wheel": "Wheel"\
}\
\`\`\`\
\
\### Localization Workflow\
\
The localization workflow includes:\
\
\- Maintaining application text in JSON format.\
\- Managing language-specific content.\
\- Loading the appropriate text resources.\
\- Updating application text based on the selected language.\
\- Using Python helper scripts for translation and content management.\
\
The localization infrastructure currently includes more than 100 language keys.\
\
\### Adding or Updating Languages\
\
1\. Review the existing localization structure.\
2\. Add or update the required language content.\
3\. Update the supported-language configuration where necessary.\
4\. Use the helper scripts when automated translation is appropriate.\
5\. Validate the resulting JSON files and application text.\
\
\---\
\
\## Development Sandbox and Testing\
\
\### Debug Sandbox\
\
Playbit includes a development sandbox that allows parts of the application to be explored without depending on live Firebase services.\
\
\*\*Location:\*\* \`lib/debug/\`\
\
\### Purpose\
\
\- Test UI flows independently of backend availability.\
\- Use fake data during development.\
\- Iterate on gameplay screens.\
\- Validate selected application states.\
\- Simplify local development and debugging.\
\
The application supports a debug configuration through the \`DEBUG_MODE\` environment definition.\
\
Run with real services:\
\
\`\`\`bash\
flutter run --dart-define=DEBUG_MODE=false\
\`\`\`\
\
Run with fake services:\
\
\`\`\`bash\
flutter run --dart-define=DEBUG_MODE=true\
\`\`\`\
\
\### Testing\
\
Recommended development checks:\
\
\`\`\`bash\
flutter analyze\
flutter test\
\`\`\`\
\
For formatting:\
\
\`\`\`bash\
dart format lib test\
\`\`\`\
\
\### Suggested Test Coverage\
\
\- Unit tests for ViewModels and game calculations.\
\- Widget tests for important screens.\
\- Tests for room and player state transitions.\
\- Tests for scoring and game-stage logic.\
\- Integration tests for complete multiplayer workflows.\
\
\---\
\
\## Building and Running\
\
\### Prerequisites\
\
\- Flutter SDK compatible with the project's Dart SDK constraints.\
\- Dart SDK.\
\- Android Studio or Visual Studio Code.\
\- Android SDK for Android builds.\
\- Xcode for iOS builds on macOS.\
\- Firebase configuration for real-service execution.\
\
\### Clone the Repository\
\
\`\`\`bash\
git clone https\://github.com/y-haviv/playbit-multiplayer-game.git\
cd playbit-multiplayer-game/playbit\
\`\`\`\
\
If your local application directory has a different name, adjust the final directory path accordingly.\
\
\### Install Dependencies\
\
\`\`\`bash\
flutter pub get\
\`\`\`\
\
\### Run the Application\
\
\`\`\`bash\
flutter run\
\`\`\`\
\
Run using the debug sandbox:\
\
\`\`\`bash\
flutter run --dart-define=DEBUG_MODE=true\
\`\`\`\
\
Run using real services:\
\
\`\`\`bash\
flutter run --dart-define=DEBUG_MODE=false\
\`\`\`\
\
\### Check Connected Devices\
\
\`\`\`bash\
flutter devices\
\`\`\`\
\
\### Build for Android\
\
APK:\
\
\`\`\`bash\
flutter build apk --release\
\`\`\`\
\
Android App Bundle:\
\
\`\`\`bash\
flutter build appbundle --release\
\`\`\`\
\
\### Build for iOS\
\
\`\`\`bash\
flutter build ios --release\
\`\`\`\
\
\### Build for Web\
\
\`\`\`bash\
flutter build web --release\
\`\`\`\
\
\---\
\
\## Troubleshooting\
\
\### Firebase Configuration Issues\
\
\*\*Possible symptom:\*\* Authentication or Firebase initialization fails.\
\
\*\*Things to check:\*\*\
\
1\. Verify that the correct Android or iOS Firebase configuration file is present.\
2\. Confirm that the Firebase project configuration matches the application.\
3\. Check that required Firebase services are enabled.\
4\. Use debug mode with fake services when working without Firebase.\
\
\### Device or Emulator Not Detected\
\
\*\*Possible symptom:\*\*\
\
\`\`\`text\
No connected devices.\
\`\`\`\
\
\*\*Things to check:\*\*\
\
1\. Start an Android emulator.\
2\. Connect a physical device with USB debugging enabled.\
3\. Run:\
\
\`\`\`bash\
flutter doctor\
flutter devices\
\`\`\`\
\
\### Build Errors\
\
Common troubleshooting steps:\
\
\- \*\*Dart errors:\*\* Run \`flutter analyze\`.\
\- \*\*Dependency issues:\*\* Run \`flutter pub get\`.\
\- \*\*Stale build artifacts:\*\* Run \`flutter clean\` followed by \`flutter pub get\`.\
\- \*\*Platform-specific errors:\*\* Review the relevant Android or iOS build logs.\
\
\### Performance Issues\
\
Recommended debugging steps:\
\
\- Use \`flutter run --profile\` to inspect performance.\
\- Use Flutter DevTools to analyze CPU and rendering behavior.\
\- Review expensive widget rebuilds.\
\- Reduce unnecessary animations or repeated computations.\
\- Test on physical devices with different hardware capabilities.\
\
\### Networking and Firebase Issues\
\
\- Verify device internet connectivity.\
\- Check Firebase configuration and service availability.\
\- Review application logs for connection errors.\
\- Inspect relevant requests and state updates using debugging tools.\
\
\---\
\
\## Next Steps for Development\
\
Potential areas for continued improvement include:\
\
1\. \*\*Expand Test Coverage\*\* — Add unit, widget, and integration tests for important application flows.\
2\. \*\*Extend Game Stages\*\* — Introduce new game types using the existing stage organization.\
3\. \*\*Improve Performance\*\* — Profile rendering, synchronization, and application state updates.\
4\. \*\*Introduce CI/CD\*\* — Configure automated analysis and testing through GitHub Actions.\
5\. \*\*Improve User Experience\*\* — Refine loading states, error handling, reconnection flows, and gameplay feedback.\
6\. \*\*Expand Localization\*\* — Improve translation validation and language-content management.\
\
\---\
\
\## Conclusion\
\
Playbit combines Flutter-based cross-platform development, Firebase integration, real-time multiplayer functionality, and modular mini-game experiences.\
\
This documentation is intended to help developers understand the application's architecture, explore its implementation, and contribute to future improvements.\
\
For additional information, refer to the main repository README, contribution guidelines, security policy, and relevant source-code documentation.\


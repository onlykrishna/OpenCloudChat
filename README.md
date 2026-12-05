# OpenCloudChat — Flutter + OpenChatKit + Cloud Functions

A **Flutter** AI chat application integrating **Firebase Auth**, **Cloud Firestore**, **TypeScript Cloud Functions**, **Hive** local caching, and `flutter_chat_ui` with GetX state management.

## Overview

OpenCloudChat routes chat prompts securely through Firebase Cloud Functions (`functions/src/index.ts`) to OpenChatKit/LLM endpoints while syncing sessions and messages across Cloud Firestore and offline Hive boxes.

## Key Features

- **Serverless AI Proxy:** TypeScript Firebase Cloud Functions isolate API keys and model calls from the mobile client.
- **Rich Chat Interface:** Markdown rendering (`flutter_markdown`), loading shimmer states, Lottie animations, and session history (`chat_session.dart`, `message.dart`).
- **Offline Caching:** Local Hive boxes (`hive_boxes.dart`) paired with Firestore synchronization.
- **Authentication:** Dedicated Firebase Auth module with GetX bindings and route guards.

## Tech Stack

- **Mobile:** Flutter, Dart, GetX, `flutter_chat_ui`, `flutter_markdown`, Hive, Dio
- **Backend:** Firebase Auth, Cloud Firestore, Firebase Cloud Functions (TypeScript), Firebase Analytics

## Setup & Installation

```bash
flutter pub get
cd functions && npm install && cd ..
# Configure Firebase project & firebase_options.dart
flutter run
```

## Recommended Improvements

- Avoid committing `lib/firebase_options.dart` with live project credentials if deploying publicly, or document setup steps for contributors.
- Add a root `.gitignore` and screenshots of the chat interface.

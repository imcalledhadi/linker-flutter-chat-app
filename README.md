# Linker - Where Distance Vanish 💬

A cross-platform real-time mobile chat application built with **Flutter**, **Dart**, and **Firebase** (Authentication & Cloud Firestore), developed as a Software Engineering Concepts (SEC) semester project at **COMSATS University Islamabad**.

![Linker Banner](docs/screenshot.png)

## ✨ Features

- **Email-Based Registration & Authentication:** Quick account creation and sign-in powered by Firebase Authentication (`auth_service.dart`, `auth_gate.dart`).
- **Real-Time Messaging:** Instant one-on-one messaging synced via Cloud Firestore (`chat_service.dart`).
- **Registered Users Directory:** Home screen lists registered users for one-tap conversation initiation (`HomePage.dart`).
- **Modular Architecture:** Clean separation of pages (`Pages/`), reusable UI widgets (`components/chat_bubble.dart`, `my_button.dart`, `my_text_field.dart`), data models (`model/message.dart`), and backend services (`services/`).

## 🛠️ Tech Stack & Exact Versions

- **Dart SDK:** `>=3.5.2 <4.0.0` (Flutter)
- **App Version:** `1.0.0+1`
- **Dependencies:** `firebase_core ^1.24.0`, `firebase_auth ^3.11.2`, `cloud_firestore ^3.1.16`, `cupertino_icons ^1.0.8`, `flutter_lints ^4.0.0`

## 📂 Project Structure

```text
lib/
├── main.dart
├── firebase_options.dart
├── my_button.dart
├── my_text_field.dart
├── Pages/
│   ├── HomePage.dart
│   ├── chat_page.dart
│   ├── login_page.dart
│   └── register_page.dart
├── components/
│   └── chat_bubble.dart
├── model/
│   └── message.dart
└── services/
    ├── auth_gate.dart
    ├── auth_service.dart
    ├── chat_service.dart
    └── login_or_register.dart
docs/
├── Linker-Presentation.pdf
└── screenshot.png
```

## 🚀 Getting Started

1. Ensure Flutter SDK is installed (`flutter doctor`).
2. Configure your own Firebase project (`flutterfire configure`) or replace `lib/firebase_options.dart` and `android/app/google-services.json`.
3. Install dependencies and run:
   ```bash
   flutter pub get
   flutter run
   ```

> **Note:** A pre-built Android APK (`Linker.apk`) is attached in the [Releases](https://github.com/imcalledhadi/linker-flutter-chat-app/releases) section.

## 👥 Authors

- **Muhammad Abdul Hadi** (`FA23-BCE-056`) - [Portfolio](https://abdulhadi-portfolio.web.app/) · [GitHub](https://github.com/imcalledhadi) · [LinkedIn](https://www.linkedin.com/in/imcalledhadi/)
- **Muhammad Affan** (`FA23-BCE-057`)

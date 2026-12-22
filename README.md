# Dream Diary

**A cross-platform Flutter app for recording dreams, filtering them by category and emotion, and seeing patterns over time.**

🔗 Live web build: **[diary-dream-my-app-1.web.app](https://diary-dream-my-app-1.web.app)**

![Dream Diary dashboard](docs/screenshots/dashboard.png)

## Features

- **Accounts.** Sign up and log in with email and password or Google, email verification, password reset and "Remember me" (Firebase Authentication).
- **Dream entries.** Title, description, category (Lucid Dream, Nightmare, Abstract, …), emotional state, rating and tags. Entries can be saved as drafts and finished later.
- **Dashboard.** All dreams newest first, with filters by date range, category and emotional state.
- **Analytics.** Statistics for the last week, month or year: most frequent categories and the share of positive, neutral and negative dreams.
- **Export.** Download all dreams as a JSON file.
- **Light and dark themes.**
- **Error monitoring** with Sentry.

## Tech stack

| Layer | Tools |
|---|---|
| App | Flutter, Dart, Material Design, Provider for state |
| Backend | Firebase Authentication, Cloud Firestore (`users`, `dreams`) |
| Hosting | Firebase Hosting (web build) |
| Monitoring | Sentry |
| Platforms | Web, Android, iOS, macOS, Windows, Linux (one codebase) |

## Project structure

```
lib/
  main.dart                 app entry, theme, Sentry init
  models/                   Dream model
  providers/                DreamProvider: loading, filtering, drafts
  services/                 auth and Firestore repositories
  constants/                UI strings
  widgets/                  shared UI components
  *_screen.dart             login, sign-up, verification, home, add / edit / detail, drafts, analytics
```

## Run locally

Requirements: Flutter SDK (Dart 3.9+) and a Firebase project with Authentication and Firestore enabled.

```bash
git clone https://github.com/anastasiashpilka/dream_diary_app.git
cd dream_diary_app
flutter pub get
flutterfire configure        # connect your own Firebase project
flutter run -d chrome        # or any connected device
```

Deploy the web build:

```bash
flutter build web
firebase deploy --only hosting
```

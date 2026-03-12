# ♻️ Recycle App

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Flutter](https://img.shields.io/badge/Flutter-3.7+-02569B?logo=flutter&logoColor=white)](https://flutter.dev)
[![Firebase](https://img.shields.io/badge/Firebase-Backend-FFCA28?logo=firebase&logoColor=black)](https://firebase.google.com)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

A **Flutter-based mobile and web application** that simplifies and encourages recycling. Users submit recyclable items, admins manage collection and approval, and users earn redeemable points — all powered by Firebase.

## 📽️ Demo

[![Recycle App Demo](https://img.youtube.com/vi/N53CP5FF_cQ/0.jpg)](https://youtu.be/N53CP5FF_cQ)

> Click the image to watch a video demo on YouTube.

---

## 📑 Table of Contents

- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
  - [Firebase Setup](#firebase-setup)
  - [Running the App](#running-the-app)
- [Firestore Database Schema](#-firestore-database-schema)
- [Contributing](#-contributing)
- [Reporting Issues](#-reporting-issues)
- [License](#-license)
- [Contact](#-contact)

---

## ✨ Features

### User

| Feature | Description |
|---------|-------------|
| **Google Sign-In** | Secure authentication via Google accounts |
| **Home Dashboard** | Browse recycling categories — Plastic, Paper, Battery, Glass |
| **Submit Request** | Upload an image, enter address, quantity, and phone number |
| **Points System** | Earn points when an admin approves a recycling request |
| **Redeem Points** | Convert points to BDT via bKash withdrawal |
| **Profile** | View profile info, points balance, and manage account |

### Admin

| Feature | Description |
|---------|-------------|
| **Manual Login** | Username/password authentication |
| **Approval Requests** | Review, approve, or reject user recycling submissions |
| **Redeem Requests** | Process user point redemption requests |
| **History** | View all approved requests and redemptions |

---

## 🔧 Tech Stack

| Technology | Purpose |
|------------|---------|
| [Flutter](https://flutter.dev) | Cross-platform UI framework (mobile + web) |
| [Dart](https://dart.dev) | Programming language (SDK ≥ 3.7.0) |
| [Firebase Auth](https://firebase.google.com/docs/auth) | User authentication (Google Sign-In) |
| [Cloud Firestore](https://firebase.google.com/docs/firestore) | NoSQL real-time database |
| [Firebase Storage](https://firebase.google.com/docs/storage) | Image uploads |
| [google_sign_in](https://pub.dev/packages/google_sign_in) | Google OAuth integration |
| [image_picker](https://pub.dev/packages/image_picker) | Camera/gallery image selection |
| [shared_preferences](https://pub.dev/packages/shared_preferences) | Local key-value storage |
| [curved_navigation_bar](https://pub.dev/packages/curved_navigation_bar) | Bottom navigation UI |
| [intl](https://pub.dev/packages/intl) | Date/time formatting |

---

## 📁 Project Structure

```
recycleapp-web/
├── lib/
│   ├── main.dart                  # App entry point & Firebase init
│   ├── Admin/
│   │   ├── admin_login.dart       # Admin login page
│   │   ├── home_admin.dart        # Admin dashboard
│   │   ├── admin_approval.dart    # Approve/reject recycling requests
│   │   └── admin_reedem.dart      # Approve/reject redemption requests
│   ├── pages/
│   │   ├── onboarding.dart        # Welcome screen
│   │   ├── login.dart             # Login (User / Admin)
│   │   ├── bottomnav.dart         # Bottom navigation container
│   │   ├── home.dart              # User home dashboard
│   │   ├── upload_item.dart       # Submit recycling request form
│   │   ├── points.dart            # Points balance & redemption
│   │   └── profile.dart           # User profile & settings
│   └── services/
│       ├── auth.dart              # Firebase Auth & Google Sign-In
│       ├── database.dart          # Firestore CRUD operations
│       ├── shared_pref.dart       # SharedPreferences helper
│       └── widget_support.dart    # Reusable text styles
├── images/                        # App image assets
├── web/                           # Web-specific config (index.html, manifest)
├── android/                       # Android platform config
├── test/                          # Widget tests
├── pubspec.yaml                   # Dependencies & project metadata
├── analysis_options.yaml          # Dart lint rules
└── LICENSE                        # MIT License
```

---

## 🚀 Getting Started

### Prerequisites

- [Flutter SDK](https://docs.flutter.dev/get-started/install) (≥ 3.7.0)
- [Firebase CLI](https://firebase.google.com/docs/cli) (`npm install -g firebase-tools`)
- A [Firebase project](https://console.firebase.google.com/) with **Authentication**, **Firestore**, and **Storage** enabled
- (Android) A debug SHA-1 key for Google Sign-In

<details>
<summary><strong>Generate Android debug SHA-1 key</strong></summary>

```bash
# Generate debug keystore (if not present)
keytool -genkeypair -v -keystore ~/.android/debug.keystore \
  -alias androiddebugkey -storepass android -keypass android \
  -keyalg RSA -keysize 2048 -validity 10000

# List SHA-1 fingerprint
keytool -list -v -alias androiddebugkey \
  -keystore ~/.android/debug.keystore \
  -storepass android -keypass android
```

Add the SHA-1 fingerprint to your Firebase project under **Project Settings → Your Apps → Android**.
</details>

### Installation

```bash
# 1. Fork the repository (see Contributing below), then clone your fork
git clone https://github.com/<your-username>/recycleapp-web.git
cd recycleapp-web

# 2. Install Flutter dependencies
flutter pub get
```

### Firebase Setup

1. **Create a Firebase project** at [console.firebase.google.com](https://console.firebase.google.com/).
2. **Enable services:**
   - **Authentication** → Sign-in method → Google
   - **Firestore Database** → Create database (start in Test mode for development)
   - **Storage** → Get started
3. **Add platform apps:**

   | Platform | Steps |
   |----------|-------|
   | Android | Register app → Download `google-services.json` → Place in `android/app/` |
   | iOS | Register app → Download `GoogleService-Info.plist` → Place in `ios/Runner/` |
   | Web | Register app → Copy config into `lib/main.dart` Firebase options |

4. **Update Firebase config** in `lib/main.dart` with your project's credentials.

<details>
<summary><strong>Firestore security rules (development)</strong></summary>

```js
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} {
      allow read, write: if request.auth != null;
    }
  }
}
```

> ⚠️ **Do not use these rules in production.** See the [Firebase security rules guide](https://firebase.google.com/docs/firestore/security/get-started) for production-ready rules.
</details>

### Running the App

```bash
# Android / iOS
flutter run

# Web
flutter run -d chrome

# Analyze code
flutter analyze

# Run tests
flutter test
```

---

## 🗄️ Firestore Database Schema

| Collection | Document ID | Key Fields | Notes |
|------------|------------|------------|-------|
| `users` | Firebase UID | `name`, `email`, `image`, `Points`, `UserId` | Registered users |
| `users/{uid}/Items` | Auto | `Category`, `Image`, `Address`, `Quantity`, `PhoneNumber`, `Status` | User recycling submissions |
| `Requests` | Auto | *(mirrors Items)* | Admin-facing copy of submissions |
| `users/{uid}/Reedem` | Auto | `Points`, `BkashNumber`, `Status`, `Date` | User redemption requests |
| `Reedem` | Auto | *(mirrors user Reedem)* | Admin-facing copy of redemptions |
| `admin` | Admin ID | `id`, `password` | Admin credentials |

**Entity relationships:**

- **User → Items**: One-to-Many (a user submits multiple recycling requests)
- **User → Reedem**: One-to-Many (a user redeems points multiple times)
- **Admin → Requests / Reedem**: One-to-Many (admin approves or rejects)

---

## 🤝 Contributing

Contributions are welcome! Whether you fix a bug, improve documentation, or add a new feature — every contribution helps.

### How to Contribute

1. **Fork** the repository
2. **Create a branch** for your change:
   ```bash
   git checkout -b feature/your-feature-name
   ```
3. **Make your changes** and ensure:
   - Code follows existing style (run `flutter analyze` with zero issues)
   - Existing tests pass (`flutter test`)
   - New features include tests where practical
4. **Commit** with a clear message:
   ```bash
   git commit -m "feat: add feature description"
   ```
5. **Push** to your fork and **open a Pull Request** against `main`

### Contribution Ideas

Here are some ways you can help improve the project:

- 🐛 **Bug fixes** — Check [open issues](https://github.com/0mehedihasan/recycleapp-web/issues) for reported bugs
- 🧪 **Tests** — Add unit, widget, or integration tests (test coverage is currently minimal)
- 🌐 **Internationalization** — Add multi-language support
- 🎨 **UI/UX improvements** — Refine layouts, animations, or accessibility
- 📱 **iOS support** — Test and fix any iOS-specific issues
- 📷 **Firebase Storage integration** — Complete image upload to cloud storage
- 🔒 **Security** — Improve Firestore rules, move credentials to environment config
- 📖 **Documentation** — Improve inline code docs or this README

### Commit Message Convention

This project follows a simple convention for commit messages:

| Prefix | Purpose |
|--------|---------|
| `feat:` | New feature |
| `fix:` | Bug fix |
| `docs:` | Documentation changes |
| `style:` | Code style / formatting (no logic change) |
| `refactor:` | Code restructuring (no feature change) |
| `test:` | Adding or updating tests |
| `chore:` | Build, CI, or tooling changes |

---

## 🐛 Reporting Issues

Found a bug or have a feature request? Please [open an issue](https://github.com/0mehedihasan/recycleapp-web/issues/new) and include:

- A clear title and description
- Steps to reproduce (for bugs)
- Expected vs actual behavior
- Screenshots or logs if applicable
- Your environment (Flutter version, OS, device)

---

## 📜 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---

## 📧 Contact

**Md Mehedi Hasan**
📩 [mdmehedihasansr@gmail.com](mailto:mdmehedihasansr@gmail.com)
🔗 [github.com/0mehedihasan](https://github.com/0mehedihasan)

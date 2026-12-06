<div align="center">

# 🏛️ Dalel | دليل

**A Historical Exploration App Built with Flutter**

Explore historical periods, discover famous figures, learn about ancient wars, and browse historical books and souvenirs through a bilingual mobile application.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/images/dalel-dark.svg">
  <img alt="Dalel App Showcase" src="assets/images/dalel-light.svg" width="100%">
</picture>

![Flutter](https://img.shields.io/badge/Flutter-Mobile%20Development-02569B?logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-SDK%20%5E3.10.8-0175C2?logo=dart&logoColor=white)
![State Management](https://img.shields.io/badge/State%20Management-Cubit-blue)
![Backend](https://img.shields.io/badge/Backend-Firebase-orange?logo=firebase&logoColor=white)
![Localization](https://img.shields.io/badge/Localization-Arabic%20%7C%20English-green)

</div>

## ✨ Features

- **User Authentication:** Register and sign in using email and password.
- **Email Verification:** Send verification emails during account registration and check verification status during login.
- **Password Recovery:** Request password reset emails.
- **Historical Periods:** Explore historical periods, including Ancient Egypt and the Islamic Era.
- **Historical Figures:** Discover historical personalities such as Saladin, Napoleon, and Richard the Lionheart.
- **Ancient Wars:** Browse information about historical battles and wars.
- **Historical Books:** Explore a collection of historical books.
- **Historical Souvenirs:** Browse historical-themed souvenirs.
- **Content Details:** View descriptions and images for historical topics.
- **User Profile:** Retrieve and display account information stored in Firestore.
- **Bilingual Interface:** Arabic and English localization resources with RTL support for Arabic.
- **Light & Dark Themes:** Two application themes with system-based theme selection.
- **Bottom Navigation:** Navigate between the main application sections.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Flutter & Dart | Cross-platform application development |
| Flutter Bloc / Cubit | State management |
| Firebase Core | Firebase initialization |
| Firebase Authentication | User registration and authentication |
| Cloud Firestore | User profile data storage |
| Shared Preferences | Local key-value storage |
| GetIt | Service locator |
| GoRouter | Application navigation |
| Easy Localization | Arabic and English localization |
| Flutter SVG | SVG asset rendering |
| Carousel Slider | Image carousel |
| Persistent Bottom Nav Bar | Bottom navigation |

## 🏗️ Project Structure

The project uses a feature-oriented structure to organize application screens, state management, data models, and shared components.

```text
lib/
├── app/
│   ├── app.dart
│   ├── boot.dart
│   └── dev.dart
│
├── core/
│   ├── components/
│   ├── databases/
│   │   ├── cache/
│   │   └── firebase_strings.dart
│   ├── functions/
│   ├── model/
│   ├── router/
│   ├── themes/
│   └── utils/
│
├── feature/
│   ├── auth/
│   │   ├── data/
│   │   └── presentation/
│   ├── cart/
│   │   ├── data/
│   │   └── presentation/
│   ├── home/
│   │   ├── data/
│   │   └── presentation/
│   ├── on_boarding/
│   ├── profile/
│   │   ├── data/
│   │   └── presentation/
│   ├── search/
│   └── splash/
│
├── firebase_options.dart
└── main.dart
```

## 🔥 Firebase Integration

Dalel uses Firebase services for account authentication and user profile storage.

### Firebase Authentication

- Create accounts using email and password.
- Sign in and sign out.
- Send email verification messages.
- Check email verification status during login.
- Send password reset emails.
- Handle authentication errors.

### Cloud Firestore

User profile information is stored in the `users` collection.

The stored account data includes:

- First name.
- Last name.
- Email address.

The application retrieves this information to display the user's profile.

## 💾 Local Data Storage

The application uses **SharedPreferences** through a custom `CacheHelper` class.

The helper provides methods for:

- Saving String, Boolean, Integer, and Double values.
- Retrieving stored values.
- Removing individual entries.
- Checking whether a key exists.
- Clearing stored preferences.

## 🌍 Localization & Themes

- Arabic and English translation resources.
- Localization powered by `easy_localization`.
- RTL layout support for Arabic.
- Light and dark application themes.
- Theme selection follows the device system setting.

## 🚀 Getting Started

### Prerequisites

- Flutter SDK.
- Dart SDK `^3.10.8`.
- Android Studio or VS Code.
- A Firebase project.

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/elsankary02/dalel_app.git
   ```

2. Navigate to the project directory:

   ```bash
   cd dalel_app
   ```

3. Install dependencies:

   ```bash
   flutter pub get
   ```

4. Configure Firebase for your own project:

   - Create a Firebase project.
   - Enable Email/Password authentication.
   - Create a Cloud Firestore database.
   - Configure the application using FlutterFire CLI.
   - Update the Firebase configuration files.

5. Run the application:

   ```bash
   flutter run
   ```

## 👨‍💻 Developer

**Mohamed Ibrahim**

Flutter Developer

- GitHub: [@elsankary02](https://github.com/elsankary02)

---

<div align="center">

**Built with Flutter 💙**

</div>

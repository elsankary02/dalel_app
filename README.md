
<div align="center">

# 🏛️ Dalel | دليل

**A Historical Exploration App Built with Flutter**

Discover historical civilizations, explore famous historical figures, learn about ancient wars, and browse historical books and souvenirs through an engaging mobile experience.

![Flutter](https://img.shields.io/badge/Flutter-Dart%20%5E3.10.8-02569B?logo=flutter&logoColor=white)
![State Management](https://img.shields.io/badge/State%20Management-Cubit-blue)
![Backend](https://img.shields.io/badge/Backend-Firebase-orange?logo=firebase&logoColor=white)
![Localization](https://img.shields.io/badge/Localization-Arabic%20%7C%20English-green)

</div>

---

## 📱 App Showcase

<div align="center">

![Dalel App Showcase](assets/images/dalel-showcase.png)

</div>

## ✨ Features

- **User Authentication:** Create accounts and log in using email and password.
- **Email Verification:** Send email verification messages during registration.
- **Password Recovery:** Reset forgotten passwords through email.
- **Historical Periods:** Explore different historical eras and civilizations.
- **Historical Figures:** Discover famous historical personalities and their stories.
- **Ancient Wars:** Explore historical battles and wars.
- **Historical Books:** Browse a collection of historical books.
- **Historical Souvenirs:** Explore historical-themed souvenirs.
- **Detailed Information:** View descriptions and information about historical content.
- **User Profile:** View personal account information.
- **Local Preferences:** Store selected application preferences using SharedPreferences.
- **Multi-Language Support:** Arabic and English localization.
- **Light & Dark Themes:** Support both themes and follow the device system settings.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Flutter & Dart | Cross-platform app development |
| Flutter Bloc / Cubit | State management |
| Firebase Core | Firebase initialization |
| Firebase Authentication | User authentication |
| Cloud Firestore | User data storage |
| Shared Preferences | Local key-value storage |
| GetIt | Dependency management |
| GoRouter | Navigation and routing |
| Easy Localization | Arabic and English localization |
| Flutter SVG | SVG asset rendering |
| Cached Network Image | Network image caching |
| Carousel Slider | Carousel components |
| Readmore | Expandable text content |
| Persistent Bottom Nav Bar | Bottom navigation |

## 🏗️ Project Structure

The project follows a feature-oriented structure, separating application features, presentation components, state management, and shared utilities.

```text
lib/
├── app/
│   ├── app.dart
│   └── boot.dart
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

Dalel integrates Firebase services to handle user authentication and account data.

### Firebase Authentication

- User registration with email and password.
- Login and logout.
- Password reset emails.
- Email verification during registration.
- Authentication state handling.

### Cloud Firestore

- Store user profile information.
- Save first name, last name, and email.
- Retrieve user account data.

## 💾 Local Data Management

The application uses **SharedPreferences** through a custom `CacheHelper` class for local key-value storage.

It provides methods to:

- Save application preferences.
- Retrieve stored values.
- Remove specific entries.
- Check whether a key exists.
- Clear stored preferences.

## 🌍 Localization & Themes

- Arabic and English language support.
- Localization powered by `easy_localization`.
- Right-to-left (RTL) layout support for Arabic.
- Light and dark themes.
- Theme mode follows the device system settings.

## 🚀 Getting Started

### Prerequisites

- Flutter SDK
- Dart SDK `^3.10.8`
- Android Studio or VS Code
- A Firebase project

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

4. Configure Firebase:

   - Create a Firebase project.
   - Enable Email/Password Authentication.
   - Create a Cloud Firestore database.
   - Configure your Android and iOS Firebase applications.
   - Generate your Firebase configuration files.

5. Run the application:

   ```bash
   flutter run
   ```

## 👨‍💻 Developer

**Mohamed Ibrahim**

Flutter Developer

- GitHub: [@elsankary02](https://github.com/elsankary02)
- LinkedIn: [Mohamed Ibrahim](https://www.linkedin.com/in/mohamed-ibrahim-3734b2330/)

---

<div align="center">

**Built with Flutter 💙**

</div>

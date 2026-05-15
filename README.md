# Namma Skill 🚀

**Namma Skill** is a modern, high-performance Android application designed for skill center management and course discovery. Built with Jetpack Compose and Firebase, it provides a seamless platform for users to find educational opportunities and for administrators to manage centers effectively.

## ✨ New Updates
- **Modern UI Redesign:** Recently migrated to a vibrant Blue/Indigo Material 3 theme for a more professional and clean look.
- **Enhanced UX:** Improved navigation flow and polished authentication screens.

## 🚀 Key Features

- **📍 Skill Center Locator:** Discover nearby skill centers using an interactive MapLibre map.
- **📚 Course Discovery:** Browse and enroll in a wide variety of skill-based courses.
- **🔐 Role-Based Access:** Dedicated interfaces for **Users** (students) and **Admins** (center managers).
- **⚡ Real-time Data:** Powered by **Firebase** for instant updates across devices.
- **💾 Offline Support:** Local caching with **Room Database** ensures the app works even without internet.
- **🔔 Smart Notifications:** Stay updated with real-time alerts for new courses and centers.

## 🛠️ Tech Stack

- **UI:** [Jetpack Compose](https://developer.android.com/jetpack/compose) - Modern declarative UI.
- **Architecture:** MVVM with Clean Architecture principles.
- **Dependency Injection:** [Hilt](https://developer.android.com/training/dependency-injection/hilt-android).
- **Database:** [Room](https://developer.android.com/training/data-storage/room) for local persistence.
- **Backend:** [Firebase](https://firebase.google.com/) (Auth, Firestore, Realtime DB, Storage).
- **Networking:** [Retrofit](https://square.github.io/retrofit/) & [Gson](https://github.com/google/gson).
- **Maps:** [MapLibre](https://maplibre.org/) for open-source mapping.
- **Image Loading:** [Coil](https://coil-kt.github.io/coil/compose/).

## 🏗️ Project Structure

- `data`: Repositories, DAOs, and remote data sources (Firebase/Retrofit).
- `domain`: Core business logic and data models.
- `ui`: Composable screens, ViewModels, and the new Blue theme.
- `di`: Dependency injection modules.

## 🏁 Getting Started

1. **Clone the repository:**
   ```bash
   git clone https://github.com/rupeshca007/NammaSkill.git
   ```
2. **Setup Firebase:**
   - Place your `google-services.json` in the `app/` directory.
   - Enable **Email/Password** Authentication in the Firebase Console.
3. **Build & Run:**
   - Open in Android Studio.
   - Start an emulator or connect a device via **Device Manager**.
   - Click the green **Run** button.

## 📄 License

This project is licensed under the MIT License.

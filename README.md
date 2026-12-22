<div align="center">

<img src="docs/app-icon.png" width="140" alt="Multi-Language Support App icon" />

# 🌐 Multi-Language Support App

### Module 1 · Hands-on 2 — Mobile Application Development using Android

**One app, four languages.** English, తెలుగు (Telugu), हिन्दी (Hindi) and Español (Spanish) — powered by Android string resources and resource qualifiers, exactly the way real internationalized apps are built.

![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)
![Android Studio](https://img.shields.io/badge/Android%20Studio-3DDC84?style=for-the-badge&logo=androidstudio&logoColor=white)
![Material 3](https://img.shields.io/badge/Material%203-757575?style=for-the-badge&logo=materialdesign&logoColor=white)
![Android 7.0+](https://img.shields.io/badge/Android-7.0%2B-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![Languages](https://img.shields.io/badge/Languages-4-9333EA?style=for-the-badge)

</div>

---

## 🎬 Demo

<div align="center">

<img src="docs/demo.gif" width="300" alt="Animated demo: the whole UI switching between English, Telugu, Hindi and Spanish" />

**▶️ [Watch the full demo video (12 seconds)](docs/demo.mp4)**

<sub>Preview generated from the app's UI design.</sub>

</div>

| English | తెలుగు (Telugu) | हिन्दी (Hindi) |
|:---:|:---:|:---:|
| <img src="docs/screenshots/01-english.png" width="240" /> | <img src="docs/screenshots/02-telugu.png" width="240" /> | <img src="docs/screenshots/03-hindi.png" width="240" /> |

---

## 📖 About

This is **Hands-on 2** from **Module 1: Introduction to Android Development (CO1)** — an introduction to **internationalization (i18n)**. The app supports multiple languages based on the device's locale settings and dynamically displays text in the appropriate language, using **string resources** and **resource qualifiers** so Android automatically selects the correct translations.

Every word on screen — title, greeting, welcome message, buttons, feature list and even the quote — comes from string resources. Nothing is hard-coded in the layout or Kotlin code.

## ✨ Highlights

- 🌐 **4 languages** — English, Telugu, Hindi and Spanish, each with a complete set of 16 translated strings
- 📱 **Device-locale support** — set the phone language to Telugu and the app opens in Telugu automatically, with no code deciding it
- 🔄 **In-app language switcher** — tap a language and the entire UI transforms instantly
- 💾 **Choice is remembered** — the selected language is saved in `SharedPreferences` and restored on the next launch
- 🎨 **Polished animated UI** — animated gradient header, floating glow orbs, staggered card entrance and press-shrink buttons
- 🧩 **Zero hard-coded text** — the layout references `@string/...` everywhere, the i18n best practice

## 🗂️ How the languages are organized

| Folder | Language | Qualifier |
|---|---|---|
| `res/values/` | English (default / fallback) | — |
| `res/values-te/` | తెలుగు Telugu | `-te` |
| `res/values-hi/` | हिन्दी Hindi | `-hi` |
| `res/values-es/` | Español Spanish | `-es` |

Each folder contains a `strings.xml` with the **same string names** (`greeting_text`, `welcome_text`, `button_text`, …) and translated values. Android matches the device locale against the folder qualifiers and loads the right file; if the device language is not supported, it falls back to the default `values/` folder.

> **Adding a new language** takes no code change: create a folder like `res/values-fr/`, copy `strings.xml`, translate the values, and Android picks it up automatically.

## 🔁 How switching works

1. The user taps a language button (English / తెలుగు / हिन्दी / Español).
2. `MainActivity` saves the language code (`en`, `te`, `hi`, `es`) in `SharedPreferences`.
3. The activity calls `recreate()`, and `attachBaseContext()` wraps the context with the saved `Locale`.
4. Every `@string` resource is reloaded from the matching `values-xx` folder — the whole screen changes language at once.

If no language has been chosen in the app, nothing is forced: the **device locale** decides, which is the behaviour the assignment asks for.

## 🛠️ Tech Stack

| | |
|---|---|
| **Language** | Kotlin |
| **IDE** | Android Studio |
| **UI** | XML layouts, AppCompat, Material 3 |
| **Min SDK** | API 24 (Android 7.0) |
| **Target / Compile SDK** | API 37 |
| **Package** | `module1.handson2.multilanguagesupportapp` |

## 📁 Project Structure

```
multi-language-support-app/
├── app/src/main/
│   ├── java/module1/handson2/multilanguagesupportapp/
│   │   └── MainActivity.kt        # locale switching + UI styling/animations
│   └── res/
│       ├── layout/activity_main.xml
│       ├── values/strings.xml     # English (default)
│       ├── values-te/strings.xml  # Telugu
│       ├── values-hi/strings.xml  # Hindi
│       └── values-es/strings.xml  # Spanish
└── docs/                          # demo video, GIF, screenshots, app icon
```

## ▶️ How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/Vishalyanamala27/multi-language-support-app.git
   ```
2. Open the folder in **Android Studio** and let Gradle sync finish.
3. Connect an Android device (or start an emulator) and press **Run ▶**.
4. Tap **తెలుగు / हिन्दी / Español** inside the app — or change the phone's system language and reopen the app to see device-locale selection.

## 🎓 Concepts Demonstrated

- Internationalization (i18n) and localization (l10n)
- String resources and the `@string` reference system
- Resource qualifiers (`values-te`, `values-hi`, `values-es`) and automatic resource selection
- Device locale vs. in-app locale override (`attachBaseContext`, `Configuration.setLocale`)
- Persisting user preference with `SharedPreferences`
- Activity recreation for runtime configuration change

## 💡 Viva Points

- **i18n vs l10n:** internationalization is designing the app so it *can* support many languages; localization is providing the actual translations for one language.
- **Qualifier:** the suffix in a resource folder name (e.g. `-te`) that tells Android which configuration the resources are for.
- **Fallback:** an unsupported device language uses the default `values/` folder, so the app never shows missing text.
- **Why not hard-code text?** Hard-coded text cannot be translated, reused, or selected per locale — string resources keep text separate from code and layout.

---

<div align="center">

**Built by [Vishal](https://github.com/Vishalyanamala27)** · Module 1 · Hands-on 2

⭐ Star this repo if you found it helpful!

</div>

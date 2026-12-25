<h1 align="center">💬 PopupDesign</h1>

<p align="center">
  <strong>A small Android demo</strong> of a custom-styled popup dialog.
</p>

<p align="center">
  <img alt="Java" src="https://img.shields.io/badge/Java-ED8B00?logo=openjdk&logoColor=white">
  <img alt="Android" src="https://img.shields.io/badge/Android-3DDC84?logo=android&logoColor=white">
  <img alt="Min SDK" src="https://img.shields.io/badge/minSdk-18-blue">
</p>

> Demo / learning project (2024). It is not production code.

## Features

- Main screen with a single "show popup" button.
- The button opens an `android.app.Dialog` with a custom layout (`custompopup.xml`) on a transparent window background.
- The popup is a static profile-card mock-up: circular close button, photo, name and location, three coloured stat tiles (Followers, Cities, Posts) and a "Follow Me" button.
- Tapping the close button dismisses the dialog.

## Tech Stack

| Area | Choice |
| --- | --- |
| Language | Java |
| Android | minSdk 18, targetSdk / compileSdk 29, Android Gradle Plugin 3.4.2 |
| UI | `androidx.appcompat:appcompat:1.0.2`, `androidx.constraintlayout:constraintlayout:1.1.3` |
| Third-party libraries | None |

## Getting Started

1. Clone the repo and open it in Android Studio, then let Gradle sync.
2. Run the `app` configuration on a device or emulator. No API keys are needed.

## Project Structure

```
app/src/main/java/com/example/popupdesign/MainActivity.java  shows/dismisses the dialog
app/src/main/res/layout/activity_main.xml                    main screen
app/src/main/res/layout/custompopup.xml                      popup layout
```

## Known limitations

- All popup content is hard-coded sample data.
- The "Follow Me" button has no action wired up.
- Older build setup: Android Gradle Plugin 3.4.2 and `jcenter()` repositories.
- Demo project: not production code.

---

Built by **[Salil Samdarshy](https://github.com/salil1993)**

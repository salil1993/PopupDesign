# PopupDesign

A small Android demo of a custom-styled popup dialog.

> Demo / learning project (2024). It is not production code.

## Features

- Main screen with a single "show popup" button.
- The button opens an `android.app.Dialog` with a custom layout (`custompopup.xml`) on a transparent window background.
- The popup is a static profile-card mock-up: circular close button, photo, name and location, three coloured stat tiles (Followers, Cities, Posts) and a "Follow Me" button. All content is hard-coded sample data.
- Tapping the close button dismisses the dialog. The "Follow Me" button has no action wired up.

## Tech stack

- Language: Java
- minSdk 18, targetSdk / compileSdk 29, Android Gradle Plugin 3.4.2
- `androidx.appcompat:appcompat:1.0.2`, `androidx.constraintlayout:constraintlayout:1.1.3`
- No third-party libraries

## Build and run

1. Open the project in Android Studio and let Gradle sync.
2. Run the `app` configuration on a device or emulator. No API keys are needed.

## Project structure

```
app/src/main/java/com/example/popupdesign/MainActivity.java  shows/dismisses the dialog
app/src/main/res/layout/activity_main.xml                    main screen
app/src/main/res/layout/custompopup.xml                      popup layout
```

## Author

Salil Samdarshy - https://github.com/salil1993

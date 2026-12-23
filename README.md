# Health Metrics Dashboard – Android UI

A native Android application that demonstrates a **personal health dashboard interface** built with Java and XML. The screen presents a greeting and sample health indicators in a card-based layout, including an overall health score, calories, weight, water intake, and daily steps.

This repository is a UI/layout exercise. The current application loads a static dashboard screen; it does not collect, calculate, synchronize, or store real health data.

## Screen Overview

The main dashboard contains:

- A date header and profile image.
- A personalized greeting.
- An overall health score card with a short description and a “Read More” label.
- A Metrics section with four summary cards:
  - **Calories** — sample value of 500 Cal.
  - **Weight** — sample value of 58 kg.
  - **Water** — sample value of 750 ml.
  - **Steps** — sample value of 9,890.
- Illustrative icons and graphics for the health metrics.
- A purple and blue color palette with card-based visual grouping.

All displayed names, dates, scores, measurements, and update labels are hard-coded sample content in the XML layout.

## Technology Stack

- **Java** — Android activity
- **XML** — UI layout and application resources
- **Android SDK** — compile SDK 31, minimum SDK 21, target SDK 31
- **AndroidX AppCompat 1.4.0**
- **Material Components 1.4.0**
- **ConstraintLayout 2.1.2** (declared dependency)
- **AndroidX CardView** — metric cards
- **Gradle** — project build system
- **Android Gradle Plugin 7.0.3**

The project uses Java 8 source and target compatibility. No backend, database, health platform integration, or external API is configured.

## Project Structure

```text
layout4/
├── app/
│   ├── build.gradle
│   ├── proguard-rules.pro
│   └── src/main/
│       ├── AndroidManifest.xml
│       ├── java/com/example/layout4/
│       │   └── MainActivity.java
│       └── res/
│           ├── drawable/       # Dashboard illustrations and icons
│           ├── layout/
│           │   └── activity_main.xml
│           ├── mipmap-*/       # Launcher icons
│           └── values/         # Colors, strings, and styles
├── build.gradle
├── settings.gradle
├── gradle.properties
├── gradlew
└── gradlew.bat
```

## Getting Started

### Requirements

- Android Studio
- JDK 11 (suitable for Android Gradle Plugin 7.0.x)
- Android SDK Platform 31
- An Android emulator or physical Android device

### 1. Clone the repository

```bash
git clone https://github.com/Ren2212/layout4.git
cd layout4
```

### 2. Open in Android Studio

1. Open the cloned `layout4` folder in Android Studio.
2. Allow Gradle to sync and download the declared dependencies.
3. Select an emulator or connect an Android device with USB debugging enabled.
4. Run the `app` configuration.

### 3. Build from the command line

On macOS/Linux:

```bash
./gradlew assembleDebug
```

On Windows:

```powershell
.\gradlew.bat assembleDebug
```

The debug APK is normally generated at `app/build/outputs/apk/debug/app-debug.apk`.

## How It Works

The application starts in `MainActivity.java`. Its `onCreate()` method calls `setContentView(R.layout.activity_main)`, which inflates the dashboard defined in `app/src/main/res/layout/activity_main.xml`.

The layout is composed of nested LinearLayouts, TextViews, ImageViews, Buttons, and AndroidX CardViews. The activity does not currently contain business logic or event handlers; the displayed dashboard values and labels are static XML content.

## Current Limitations

- **Static sample data:** health scores, calories, weight, water intake, steps, dates, and update times are hard-coded.
- **No health tracking:** the app does not read data from device sensors, Health Connect, Google Fit, or another health service.
- **No persistence:** there is no database or local storage for user measurements.
- **No account system:** the profile image and greeting are decorative; there is no user authentication or profile management.
- **No interactive actions:** labels such as “Read More” and the metric cards are not connected to navigation or detail screens.
- **Fixed layout assumptions:** some large margins, fixed dimensions, and nested LinearLayouts may not adapt well to smaller displays, different font scales, or landscape orientation.
- **Accessibility:** decorative images and text-based controls may need content descriptions, semantic labels, and improved focus behavior.

## Possible Improvements

- Replace sample values with user-entered measurements or data from a supported health platform.
- Add a data model and local persistence for health metrics.
- Create detail screens with historical charts and trends.
- Make the metric cards interactive and add navigation.
- Use responsive layouts and resource qualifiers for different screen sizes.
- Improve accessibility with meaningful content descriptions and scalable text.
- Add loading, empty, and error states if health data is connected.
- Add unit and UI tests.
- Update the Android Gradle Plugin, SDK targets, and dependencies to currently supported versions.

## Privacy and Health Data

The current project displays static demonstration values and does not process personal health information. If real health tracking is added, explain clearly what data is collected, request only necessary permissions, protect stored data, and provide appropriate privacy disclosures.

## License

No license is currently specified in the repository. Unless a license is added, the project remains subject to the applicable default copyright rules.

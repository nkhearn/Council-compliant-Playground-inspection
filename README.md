# PlaySafe Audit

**PlaySafe Audit** is an Android playground inspection application for creating council-compliant inspection reports. It supports offline-first checklist workflows, dynamic risk assessment, and PDF/JSON report export.

## Features

- Routine playground safety inspections
- Offline-first data storage
- Council-compliant report structure
- Dynamic risk assessment compilation
- PDF report generation
- JSON report export
- Android support from API 24 onward
- Jetpack Compose user interface
- Room local database storage
- Optional Gemini AI integration

## Requirements

- Android Studio
- JDK 11 or newer
- Android SDK 36
- A device or emulator running Android 7.0 (API 24) or newer

## Getting Started

1. Clone the repository:

   ```bash
   git clone https://github.com/nkhearn/Council-compliant-Playground-inspection.git
   cd Council-compliant-Playground-inspection
   ```

2. Open the project in Android Studio.

3. Allow Gradle to synchronize the project.

4. Select a device or emulator.

5. Run the `app` configuration.

## Building

### Debug APK

Linux or macOS:

```bash
./gradlew assembleDebug
```

Windows:

```bat
gradlew.bat assembleDebug
```

The debug APK will be created at:

```text
app/build/outputs/apk/debug/
```

### Release Build

Configure your signing credentials as environment variables:

```bash
export KEYSTORE_PATH=/path/to/my-upload-key.jks
export STORE_PASSWORD=your-store-password
export KEY_ALIAS=upload
export KEY_PASSWORD=your-key-password
```

Then build:

```bash
./gradlew assembleRelease
```

## Gemini Configuration

Gemini integration is optional and uses the Gradle Secrets plugin.

1. Copy the environment template:

   ```bash
   cp .env.example .env
   ```

2. Add a valid Gemini API key:

   ```properties
   GEMINI_API_KEY=YOUR_GEMINI_API_KEY
   ```

3. Keep `.env` out of source control. Never commit API keys or credentials.

A key can also be configured through the Secrets panel in the Android Studio AI Studio environment.

## Project Structure

```text
app/
├── src/
│   ├── main/
│   │   ├── java/                    # Application source code
│   │   ├── res/                     # Resources and UI assets
│   │   └── AndroidManifest.xml
│   ├── test/                        # Local unit tests
│   └── androidTest/                 # Instrumented tests
├── build.gradle.kts                 # App dependencies and build settings
└── proguard-rules.pro

gradle/                              # Gradle configuration
build.gradle.kts                     # Project build configuration
settings.gradle.kts
.env.example                         # Environment variable template
metadata.json                        # App metadata
```

## Technology Stack

- Kotlin
- Android SDK
- Jetpack Compose
- Material 3
- AndroidX Navigation
- Room
- DataStore Preferences
- Moshi
- Kotlin Coroutines
- Gradle Kotlin DSL
- KSP
- Firebase services support
- Optional Gemini AI integration
- JUnit, AndroidX Test, Espresso, and Robolectric

## Testing

Run local unit tests:

```bash
./gradlew test
```

Run connected Android tests:

```bash
./gradlew connectedAndroidTest
```

## Reports

PlaySafe Audit is intended to help inspectors collect findings and generate structured reports. Generated reports are exported as PDF or JSON where available in the application.

Inspection report templates, standards, and legal requirements can vary by jurisdiction. Review exported reports for accuracy and verify them against the applicable council or authority requirements before submission.

## Security

- Do not commit API keys, signing passwords, keystores, or credentials.
- Use environment variables or Android Studio secrets for sensitive values.
- Restrict access to completed inspection and personal-location data.
- Test release builds carefully before distributing them.

## License

No license file is currently included in this repository. All rights remain with the repository owner unless a license is added.

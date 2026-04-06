# Rohan Singh

An Android application for on-device waste classification using TensorFlow Lite, with additional user flows for onboarding, complaint submission, and contact actions.

## Overview

This project is based on the TensorFlow Lite Android image classification sample and has been rebranded to **Rohan Singh**.  
It uses the mobile camera feed to classify visible objects and is structured as a standard Android app module.

## Features

- Real-time image classification from camera input
- Multiple TensorFlow Lite model options (MobileNet and EfficientNet variants)
- Onboarding screens and app navigation flow
- Complaint and contact-related UI screens
- Configurable inference device options in the original classifier flow (CPU/GPU/NNAPI)

## Tech Stack

- **Language:** Java
- **Build System:** Gradle
- **Platform:** Android
- **ML Runtime:** TensorFlow Lite models in `app/src/main/assets`
- **Min SDK / Target SDK:** 23 / 36

## Project Structure

```text
rohan-singh/
├── app/
│   ├── src/main/java/org/tensorflow/lite/examples/classification/
│   ├── src/main/res/
│   └── src/main/assets/
├── gradle/
├── build.gradle
└── settings.gradle
```

## Getting Started

### Prerequisites

- Android Studio (latest stable recommended)
- JDK 17
- Android SDK with API 36

### Run Locally

1. Clone the repository:
   ```bash
   git clone https://github.com/RohanSingh448/rohan-singh.git
   cd rohan-singh
   ```
2. Open the project in Android Studio.
3. Let Gradle sync and download dependencies.
4. Run the `app` configuration on a physical Android device or emulator.

## Build from Command Line

```bash
./gradlew assembleDebug
```

The APK will be generated under:

```text
app/build/outputs/apk/debug/
```

## Notes

- Some app resources and classes originate from the TensorFlow Lite image classification sample.
- `app/google-services.json` currently references an existing Firebase project configuration.

## Contributing

Contributions are welcome.

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Open a pull request

## License

This repository does not currently declare a license file. Add a `LICENSE` file if you want explicit reuse terms.

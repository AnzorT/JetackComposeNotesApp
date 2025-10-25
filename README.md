# JetPack Compose Notes App

A modern Android notes application built with Jetpack Compose, following Material Design 3 principles.

## Features

- 🎨 Modern Material Design 3 UI
- 📱 Built with Jetpack Compose
- 🌙 Dark/Light theme support
- 📝 Note-taking functionality (coming soon)

## Screenshots

*Screenshots will be added as the app develops*

## Tech Stack

- **UI Framework**: Jetpack Compose
- **Language**: Kotlin
- **Architecture**: MVVM (planned)
- **Material Design**: Material 3
- **Minimum SDK**: 24 (Android 7.0)
- **Target SDK**: 35
- **Compile SDK**: 36

## Getting Started

### Prerequisites

- Android Studio Hedgehog or later
- JDK 11 or later
- Android SDK with API level 36

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/JetPackComposeNotesApp.git
   ```

2. Open the project in Android Studio

3. Sync the project with Gradle files

4. Run the app on an emulator or physical device

### Building the Project

```bash
./gradlew build
```

### Running Tests

```bash
./gradlew test
```

## Project Structure

```
app/
├── src/main/java/com/example/jetpackcomposenotesapp/
│   ├── MainActivity.kt
│   └── ui/
│       └── theme/
│           ├── Color.kt
│           ├── Theme.kt
│           └── Type.kt
├── build.gradle.kts
└── proguard-rules.pro
```

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

- Material Design 3 guidelines
- Jetpack Compose documentation
- Android development community

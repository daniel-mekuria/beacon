# beacon

A Flutter file-sharing app with cross-platform support (iOS, Android, Web, desktop). Uses Riverpod for state management and follows a clean, scalable architecture.

## Overview

Beacon is a file-sharing application built with Flutter that lets users share files across devices on the same network or via peer-to-peer connections. It demonstrates a production-grade Flutter architecture with proper state management, testing, and platform integration.

## Structure

```
lib/           - Application source code
  ├── features/     - Feature-based modules
  ├── core/         - Core utilities and services
  └── shared/       - Shared widgets and components
android/       - Android platform code
ios/           - iOS platform code
macos/         - macOS platform code
linux/         - Linux platform code
windows/       - Windows platform code
web/           - Web platform code
test/          - Unit and widget tests
assets/        - Static assets
```

## Features

- **Cross-platform** — runs on iOS, Android, Web, macOS, Linux, Windows
- **Riverpod architecture** — reactive state management with `riverpod_simple_architecture`
- **P2P file transfer** — share files directly between devices
- **QR code sharing** — quick pairing via QR codes
- **File preview** — in-app preview for images, documents, and media
- **Transfer history** — track all sent and received files
- **Dark mode** — automatic theme switching

## Getting Started

### Prerequisites

- Flutter 3.16+
- Dart 3.2+

### Install dependencies

```bash
flutter pub get
```

### Run

```bash
# Run on connected device
flutter run

# Run on web
flutter run -d chrome

# Build for production
flutter build apk --release   # Android
flutter build ios --release   # iOS
flutter build web --release   # Web
```

### Configuration

```yaml
# flutter_native_splash.yaml
color: "#FFFFFF"
image: assets/splash.png
android_12:
  image: assets/splash_android12.png
```

```yaml
# icons_launcher.yaml
image_path: assets/icon.png
platforms:
  android: true
  ios: true
```

## Architecture

The app follows a feature-first architecture with Riverpod for dependency injection and state management. See `riverpod_simple_architecture.md` for the full architecture guide.

```
UI Layer (Widgets)
    ↓
State Layer (Riverpod Providers)
    ↓
Domain Layer (Repositories & Use Cases)
    ↓
Data Layer (Data Sources & APIs)
```

## Testing

```bash
flutter test                    # run all tests
flutter test --coverage         # run with coverage
flutter test integration_test/  # integration tests
```

## License

MIT

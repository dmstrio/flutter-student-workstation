<div align="center">

# Flutter Student Workstation

### Personal Productivity & Academic Companion App

An all-in-one student workstation that brings personal portfolios, task management, course materials, publications, and reminders into a single mobile application.

[![Flutter](https://img.shields.io/badge/Flutter-3.27%2B-02569B?style=for-the-badge&logo=flutter&logoColor=white)](https://flutter.dev/)
[![Dart](https://img.shields.io/badge/Dart-3.7%2B-0175C2?style=for-the-badge&logo=dart&logoColor=white)](https://dart.dev/)
[![Android](https://img.shields.io/badge/Android-Mobile-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://developer.android.com/)
[![OpenStreetMap](https://img.shields.io/badge/OpenStreetMap-Maps-7EBC6F?style=for-the-badge&logo=openstreetmap&logoColor=white)](https://www.openstreetmap.org/)

[Overview](#overview) · [Features](#features) · [App Flow](#application-flow) · [Tech Stack](#tech-stack) · [Installation](#getting-started) · [Developer](#developer)

</div>

<!-- Optional: upload a privacy-safe app mockup to docs/preview.png, then uncomment:
<p align="center">
  <img src="docs/preview.png" alt="Flutter Student Workstation mobile app preview" width="650" />
</p>
-->

---

## Overview

**Flutter Student Workstation** is a mobile application designed to support students in organizing academic activities and showcasing their personal profiles through a centralized workspace.

Originally developed as a sixth-semester Mobile Programming course project at Universitas Pamulang in 2025, the application demonstrates Flutter UI development, interactive state management, mobile device integrations, and practical productivity features.

The current version is a local demonstration app rather than a cloud-based learning management system. Its interface and feature modules are intended to illustrate mobile programming concepts in a student-oriented use case.

## Features

The main interface consists of six bottom-navigation modules.

| Module | Description |
| --- | --- |
| **Profile** | Displays a personal portfolio, academic information, skills, projects, and sample visitor statistics. Includes profile-photo selection and a map view. |
| **To-Do List** | Add academic tasks, select deadlines, mark tasks as completed, and delete items. Includes an overdue-task check. |
| **Course** | Organize subjects into meetings and learning modules. Select local learning files through the device file picker. |
| **Publikasi** | Create local article or news entries with a title, category, description, and content; view their details and optionally send an SMS summary on a compatible Android device. |
| **Alarm** | Demonstrates confirmation dialogs, toast notifications, and a five-second in-app reminder timer. |
| **Network** | Opens a web address in an external browser through the URL launcher. |

### Additional Features

- Animated login screen using Lottie.
- Local demonstration login and OTP-verification flow.
- Registration screen prototype.
- Profile photo selection from the camera or gallery.
- Line-chart visualization of sample monthly visit statistics.
- OpenStreetMap integration using a fixed sample location.
- Nested course structure with locally selected file references.

## Application Flow

```mermaid
flowchart TD
    A[Animated login screen] --> B[Demo credential validation]
    A --> C[Registration UI prototype]
    B --> D[Simulated OTP verification]
    D --> E[Student workstation]
    E --> F[Profile]
    E --> G[To-Do List]
    E --> H[Courses]
    E --> I[Publications]
    E --> J[Reminders]
    E --> K[Network and Browser]
```

## Tech Stack

| Technology | Purpose |
| --- | --- |
| **Flutter** | Mobile application UI framework |
| **Dart** | Application programming language |
| **Material widgets** | Forms, cards, dialogs, and screen layouts |
| **Salomon Bottom Bar** | Navigation between main modules |
| **Lottie** | Animated login experience |
| **Image Picker** | Camera and gallery image selection |
| **FL Chart** | Visual statistics using line charts |
| **Flutter Map & LatLong2** | Interactive map and geographic coordinates |
| **OpenStreetMap** | Online map tiles |
| **File Picker** | Local learning-material file selection |
| **Fluttertoast** | Toast feedback and reminder demonstration |
| **Another Telephony** | Android SMS integration |
| **URL Launcher** | Opening links in an external browser |

## Project Structure

```text
flutter-student-workstation/
├── lib/
│   ├── main.dart                  # App entry point, routes, and main navigation
│   ├── login_controller/
│   │   ├── login_page.dart        # Animated demo login
│   │   ├── otp_page.dart          # Simulated OTP verification
│   │   └── register_page.dart     # Registration UI prototype
│   ├── models/
│   │   ├── course.dart
│   │   ├── meeting.dart
│   │   ├── learning_module.dart
│   │   └── konten.dart            # Article and news model
│   └── pages/
│       ├── profile_page.dart      # Portfolio, chart, image, and map
│       ├── checkbox_page.dart     # To-do list and deadlines
│       ├── course_list_page.dart  # Course and learning-module management
│       ├── tab_view_page.dart     # Publication and SMS functionality
│       ├── detail_page.dart       # Publication details
│       ├── alert_toast_page.dart  # Alerts and reminder timer
│       ├── network_page.dart     # Separate browser-opening widget
│       └── mainpage.dart          # Additional navigation implementation
├── assets/
│   ├── animation/                 # Login animation
│   └── dimas.jpg                  # Local profile image
├── android/                      # Android platform configuration
├── ios/                          # iOS platform configuration
├── web/                          # Web platform scaffold
├── linux/                        # Linux platform scaffold
├── macos/                        # macOS platform scaffold
├── windows/                      # Windows platform scaffold
├── test/
├── pubspec.yaml                  # Packages, assets, and SDK constraints
├── pubspec.lock                  # Locked dependency versions
└── README.md
```

### Application Data Model

```mermaid
classDiagram
    class Course {
        String name
        List~Meeting~ meetings
    }

    class Meeting {
        String title
        List~LearningModule~ modules
    }

    class LearningModule {
        String title
        String? filePath
    }

    class Konten {
        String jenis
        String judul
        String kategori
        String deskripsi
        String isi
    }

    Course "1" *-- "0..*" Meeting
    Meeting "1" *-- "0..*" LearningModule
```

## Getting Started

### Prerequisites

- Flutter SDK compatible with the lockfile (Flutter 3.27.4 or later and Dart 3.7.x or compatible Dart 3.x).
- Android Studio or Visual Studio Code with the Flutter/Dart extensions.
- Android SDK and NDK 27.0.12077973, as configured by the repository.
- Android emulator or a physical Android device (API level 23 or later).
- Internet access for dependency installation and online map tiles.

Android is the recommended target for demonstrating the SMS feature. Other platform scaffolds are present, but full feature compatibility has not been established.

### 1. Clone the repository

After renaming the repository to `flutter-student-workstation`:

```bash
git clone https://github.com/dmstrio/flutter-student-workstation.git
cd flutter-student-workstation
```

If the repository retains its original name, use its current clone URL and directory instead.

### 2. Check the development environment

```bash
flutter doctor
```

Resolve any Android toolchain issues reported by Flutter.

### 3. Obtain dependencies

```bash
flutter pub get
```

### 4. Run the application

Start an Android emulator or connect a physical Android device.

```bash
flutter devices
flutter run
```

For a local training demo, replace the hardcoded login values with non-personal demonstration credentials before running or distributing the application. The OTP screen displays its simulated code in a dialog.

No external backend, authentication service, or database configuration is required by the current source code.

> The project requests phone/SMS permissions when opening the publication module. SMS sending requires an appropriate Android device, granted permissions, and a supported mobile connection; standard carrier charges may apply. Use test recipients only when demonstrating the feature.

## Code Quality & Testing

```bash
flutter analyze
flutter test
```

The included widget test is still the default Flutter counter smoke test and does not yet match the application's login screen. It should be updated to test the actual interface. Passing analysis, tests, and builds have not been verified for this source snapshot.

## Current Scope & Future Improvements

| Area | Current scope / next improvement |
| --- | --- |
| Authentication | Login and OTP are local simulations; replace hardcoded credentials with safe test data or a proper authentication backend. Registration is a UI prototype and does not create accounts. |
| Persistence | Tasks, course data, publications, and selected profile images are managed in widget state; no persistent database or cloud sync is implemented. Data may reset when a page is recreated or the application restarts. |
| File handling | Modules can reference selected local files. Preview, download, and share options currently demonstrate toast feedback rather than performing actual file operations. |
| Reminders | Five-second in-app timer; no background alarm scheduling or persistent system notifications. |
| Dependencies | Packages used at runtime are currently listed under `dev_dependencies`; move app runtime packages into `dependencies` for clearer package management. |
| Platform support | Verify platform permissions and plugin compatibility before targeting iOS, web, or desktop. Review release build configuration before distribution. |
| Privacy | Replace personal profile content, exact location coordinates, and hardcoded login data with sanitized demo information before publishing a public portfolio or screenshots. |

## Learning Outcomes

This project demonstrates practical experience with:

- Building Flutter interfaces and reusable widgets.
- Managing local interactive state with stateful widgets and `setState`.
- Designing screen navigation and form-based workflows.
- Modeling data through Dart classes and nested relationships.
- Integrating native device capabilities and third-party Flutter packages.
- Developing a multi-feature mobile application for a real-world student use case.

## Developer

**Dimas Satrio** · [@dmstrio](https://github.com/dmstrio)

Mobile Programming — Semester 6  
Universitas Pamulang · 2025

---

<div align="center">

**Learn. Organize. Build.**

An academic mobile development project and developer portfolio.

</div>

# BalanceByte

A health and fitness mobile application built with Flutter that helps users track nutrition, discover recipes, monitor health metrics, and engage with a wellness community.

## Features

- **Authentication** — Email/password sign-up & login, social sign-in (Google, Facebook, Apple) via Firebase, email verification with OTP, password recovery
- **User Profile Setup** — Multi-step onboarding wizard for collecting health preferences
- **Home Dashboard** — Overview of key health metrics and quick access to features
- **Recipes** — Browse, search, and save favorite recipes with detailed ingredients and step-by-step instructions
- **Health Tips** — Curated health and wellness tips feed
- **Analytics & Tracking** — BMI calculator, calorie tracking, food group breakdown, hydration monitoring, macro element tracking, weight progress charts, performance metrics
- **Health App Integration** — Connect to Apple Health / Google Fit for data synchronization
- **Community** — Social stories, followers/following system, camera-based story creation *(in progress)*
- **Scanner** — Food/health barcode scanning *(planned)*

## Tech Stack

| Category | Technology |
|----------|-----------|
| Framework | Flutter 3.x (Dart >=3.2.2 <4.0.0) |
| State Management | flutter_bloc (Cubit), Provider |
| Networking | Dio with interceptors (token, retry, logging) |
| Authentication | Firebase Auth, Google Sign-In, Facebook Auth, Apple Sign-In |
| Local Storage | Hive, SharedPreferences, flutter_secure_storage |
| Navigation | auto_route (type-safe, declarative) |
| UI | flutter_screenutil (375x812 base), flutter_svg, Atomic Design |
| Charts | fl_chart, Syncfusion Flutter Charts |
| Health | health package (Apple Health / Google Fit) |
| Code Generation | freezed, auto_route_generator, flutter_gen, build_runner |
| Localization | intl, intl_utils |

## Architecture Overview

The app follows **Clean Architecture** with three main layers:

```
Presentation (UI + Cubits)
        |
   Domain (Interfaces + Entities)
        |
   Data (Repositories + DataSources)
        |
   Infrastructure (Network + Storage)
```

- **Presentation** — Screens, Layouts, Cubits, and reusable widgets organized via Atomic Design
- **Domain** — Repository interfaces and entities (e.g., `Result<T>`) defining business contracts
- **Data** — Repository implementations, API clients, local storage, and data models
- **Infrastructure** — Dio HTTP client, Firebase services, Hive/SecureStorage

See [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) for a detailed breakdown.

## Getting Started

### Prerequisites

- Flutter SDK (>=3.2.2)
- Dart SDK (>=3.2.2 <4.0.0)
- Firebase CLI (for Firebase configuration)
- CocoaPods (for iOS builds)
- Android Studio or Xcode

### Installation

```bash
# Clone the repository
git clone <repository-url>
cd balancebyte

# Install dependencies
flutter pub get
```

### Environment Configuration

The app supports three environments configured via `--dart-define`:

| Environment | Flag |
|------------|------|
| Development | `--dart-define=ENV=dev` |
| UAT (default) | `--dart-define=ENV=uat` |
| Production | `--dart-define=ENV=prod` |

Environment URLs are configured in `lib/configs/app_config.dart`.

### Code Generation

Run these commands after cloning or when modifying generated files:

```bash
# 1. Install flutter_gen globally
dart pub global activate flutter_gen

# 2. Generate asset constants
fluttergen -c pubspec.yaml

# 3. Generate freezed models, auto_route, and other annotations
dart run build_runner build --delete-conflicting-outputs

# 4. Generate localization files
flutter pub run intl_utils:generate
```

### Run the App

```bash
# Development
flutter run --dart-define=ENV=dev

# UAT (default)
flutter run

# Production
flutter run --dart-define=ENV=prod
```

## Project Structure

```
lib/
├── main.dart                    # App entry point (Hive + Firebase init)
├── app_entry.dart               # Root widget (MultiProvider, theme, locale, router)
├── solution_injection.dart      # Dependency injection setup
│
├── configs/                     # Environment & app configuration
│   ├── app_config.dart          # Environment URLs and values
│   └── environment/             # Environment helpers and variables
│
├── core/                        # Core infrastructure
│   ├── theme/                   # Theme system (ThemeFactory, palettes)
│   ├── logger.dart
│   └── failure.dart
│
├── data/                        # Data layer
│   ├── datasource/
│   │   ├── local/               # Hive, SecureStorage, SharedPreferences
│   │   └── network/             # Dio APIs, interceptors, services
│   ├── model/                   # Data transfer objects
│   └── repositories/            # Repository implementations
│
├── domain/                      # Domain layer
│   ├── entities/                # Core entities (Result<T>)
│   └── repositories/            # Repository interfaces
│
├── presentation/                # UI layer
│   ├── auth/                    # Authentication screens + AuthCubit
│   ├── home_screen/             # Dashboard
│   ├── recipes_screen/          # Recipe browsing
│   ├── tips_screen/             # Health tips
│   ├── analytics/               # BMI, calories, hydration, macros, weight
│   ├── forum/                   # Community features
│   └── ...                      # Other screens
│
├── widgets/                     # Shared widgets (Atomic Design)
│   ├── atoms/                   # Basic elements (badges, spacing, pins)
│   ├── molecules/               # Composites (buttons, cards, form fields)
│   ├── organisms/               # Complex composites (lists, drawers, appbars)
│   ├── charts/                  # Chart widgets (bar, line, donut, radar)
│   └── pages/                   # Page-level components (camera, preview)
│
├── navigation/                  # auto_route configuration
├── extensions/                  # Dart extensions (String, Num, Color, etc.)
├── utils/                       # Helpers (image, date, health permissions)
├── generated/                   # Auto-generated assets & localization
└── l10n/                        # Localization source files
```

## Documentation

- [Architecture Guide](docs/ARCHITECTURE.md) — Detailed architecture, data flow, and patterns
- [Developer Onboarding](docs/ONBOARDING.md) — Setup guide, conventions, and how to add features

## Contributing

1. Create a feature branch from `master`
2. Follow the existing coding conventions (see [Onboarding Guide](docs/ONBOARDING.md))
3. Run code generation after modifying models or routes
4. Submit a pull request with a clear description of changes

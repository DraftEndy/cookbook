# Developer Onboarding Guide

Welcome to BalanceByte! This guide will get you set up and productive quickly.

## Environment Setup

### Prerequisites

| Tool | Version | Notes |
|------|---------|-------|
| Flutter SDK | >=3.2.2 | Install via [flutter.dev](https://flutter.dev/docs/get-started/install) |
| Dart SDK | >=3.2.2 <4.0.0 | Included with Flutter |
| Firebase CLI | Latest | `npm install -g firebase-tools` |
| CocoaPods | Latest | macOS only: `sudo gem install cocoapods` |
| Android Studio | Latest | For Android emulator and SDK tools |
| Xcode | Latest | macOS only, for iOS builds |

### IDE Setup

**VS Code** (recommended):
- Install extensions: Flutter, Dart, Bloc
- Enable format on save

**Android Studio**:
- Install plugins: Flutter, Dart, Bloc

### Clone and Install

```bash
git clone <repository-url>
cd balancebyte
flutter pub get
```

### Firebase Configuration

The project includes `firebase_options.dart` for Firebase setup. If you need to reconfigure:

```bash
firebase login
flutterfire configure
```

---

## Running the App

### Debug Mode

```bash
# Default (UAT environment)
flutter run

# With specific environment
flutter run --dart-define=ENV=dev
flutter run --dart-define=ENV=prod
```

### Environment Switching

Environments are configured in `lib/configs/app_config.dart`. Switch environments using the `ENV` dart-define flag:

| Flag | Environment | Hive Prefix |
|------|-------------|-------------|
| `dev` | Development | `dev_` |
| `uat` | UAT (default) | `uat_` |
| `prod` | Production | `prod_` |

You can also control mock mode: `--dart-define=MOCK=none` (options: `none`, `assets`, `hard`).

---

## Code Generation

Several parts of the codebase use code generation. Run these commands when you modify:

### When to Run

| Command | Run When... |
|---------|------------|
| `dart run build_runner build --delete-conflicting-outputs` | Modifying `@freezed` classes, `@AutoRouterConfig`, or any file with `part '*.freezed.dart'` / `part '*.gr.dart'` |
| `fluttergen -c pubspec.yaml` | Adding/removing/renaming assets in `assets/` |
| `flutter pub run intl_utils:generate` | Adding/modifying localization strings in `lib/l10n/` |

### Full Regeneration

If things get out of sync, run everything:

```bash
dart pub global activate flutter_gen
fluttergen -c pubspec.yaml
dart run build_runner build --delete-conflicting-outputs
flutter pub run intl_utils:generate
```

---

## Coding Conventions

### File Naming

| File Type | Pattern | Example |
|-----------|---------|---------|
| Screen | `*_screen.dart` | `log_in_screen.dart` |
| Layout | `*_layout.dart` | `log_in_layout.dart` |
| Cubit | `*_cubit.dart` | `auth_cubit.dart` |
| State | `*_state.dart` | `auth_state.dart` |
| Repository impl | `*_repository.dart` | `auth_repository.dart` |
| Repository interface | `*_repository_interface.dart` | `auth_repository_interface.dart` |
| API impl | `*_api.dart` | `authentication_api.dart` |
| API interface | `*_api_interface.dart` | `authentication_api_interface.dart` |
| Model | `*_model.dart` | `token_model.dart` |

### Screen + Layout Pattern

Every screen follows this two-file pattern:

**Screen** (DI wiring only):
```dart
@RoutePage()
class MyFeatureScreen extends StatelessWidget {
  static const path = '/my_feature';

  @override
  Widget build(BuildContext context) {
    final repository = Provider.of<IMyRepository>(context);
    return BlocProvider<MyFeatureCubit>(
      create: (context) => MyFeatureCubit(repository),
      child: const MyFeatureLayout(),
    );
  }
}
```

**Layout** (UI only):
```dart
class MyFeatureLayout extends StatelessWidget {
  const MyFeatureLayout({super.key});

  @override
  Widget build(BuildContext context) {
    return BlocConsumer<MyFeatureCubit, MyFeatureState>(
      listener: (context, state) {
        // Side effects: navigation, snackbars, etc.
      },
      builder: (context, state) {
        return Scaffold(
          // Build UI based on state
        );
      },
    );
  }
}
```

### Widget Placement

Use Atomic Design to decide where a new widget belongs:

| Level | Directory | When to Use |
|-------|-----------|------------|
| **Atom** | `lib/widgets/atoms/` | Basic element with no custom widget dependencies (a badge, a spacer, a divider) |
| **Molecule** | `lib/widgets/molecules/` | Combines atoms into a single-responsibility component (a form field, a card, a button with icon) |
| **Organism** | `lib/widgets/organisms/` | Combines molecules into a functional section (a list of cards, an app bar, a filter drawer) |

If a widget is only used within a single screen, keep it in that screen's directory instead.

### Extensions

Dart extensions are in `lib/extensions/`. Use them for clean, fluent APIs:
- `string.dart` — String utilities
- `num.dart` — Number formatting
- `build_context.dart` — Context helpers (theme, navigation shortcuts)
- `color.dart` — Color manipulation

Import via `package:balancebyte/extensions/extensions.dart` for all extensions.

---

## How to Add a New Feature

Follow this step-by-step walkthrough to add a complete feature (e.g., "Notifications"):

### Step 1: API Interface

Create `lib/data/datasource/network/api/notifications/notifications_api_interface.dart`:

```dart
abstract class INotificationsApi {
  Future<NetworkResponse<List<NotificationModel>>> getNotifications();
}
```

### Step 2: API Implementation

Create `lib/data/datasource/network/api/notifications/notifications_api.dart`:

```dart
class NotificationsApi implements INotificationsApi {
  final INetworkService _networkService;

  NotificationsApi({required INetworkService networkService})
      : _networkService = networkService;

  @override
  Future<NetworkResponse<List<NotificationModel>>> getNotifications() {
    return _networkService.request(
      NetworkRequest(path: '/notifications', method: HttpMethod.GET),
      onParse: (response) => /* parse response */,
    );
  }
}
```

### Step 3: Repository Interface

Create `lib/domain/repositories/notifications_repository_interface.dart`:

```dart
abstract class INotificationsRepository {
  Future<Result<List<NotificationModel>>> getNotifications();
}
```

### Step 4: Repository Implementation

Create `lib/data/repositories/notifications_repository.dart`:

```dart
class NotificationsRepository implements INotificationsRepository {
  final INotificationsApi _api;

  NotificationsRepository({required INotificationsApi api}) : _api = api;

  @override
  Future<Result<List<NotificationModel>>> getNotifications() async {
    final data = await _api.getNotifications();
    return data.when(
      onSuccess: Result.success,
      onError: Result.error,
    );
  }
}
```

### Step 5: Register in DI

Add to `lib/solution_injection.dart` in `_dependentServices()`:

```dart
ProxyProvider<INetworkService, INotificationsApi>(
  update: (context, networkService, _) =>
      NotificationsApi(networkService: networkService),
),
ProxyProvider<INotificationsApi, INotificationsRepository>(
  update: (context, api, _) =>
      NotificationsRepository(api: api),
),
```

### Step 6: Create Cubit + State

Create `lib/presentation/notifications_screen/cubit/notifications_state.dart`:

```dart
@freezed
class NotificationsState with _$NotificationsState {
  const factory NotificationsState.initial() = _Initial;
  const factory NotificationsState.loading() = _Loading;
  const factory NotificationsState.loaded(List<NotificationModel> data) = _Loaded;
  const factory NotificationsState.error(String message) = _Error;
}
```

Create `lib/presentation/notifications_screen/cubit/notifications_cubit.dart`:

```dart
class NotificationsCubit extends Cubit<NotificationsState> {
  final INotificationsRepository _repository;

  NotificationsCubit(this._repository) : super(const NotificationsState.initial());

  Future<void> load() async {
    emit(const NotificationsState.loading());
    final result = await _repository.getNotifications();
    result.when(
      success: (data) => emit(NotificationsState.loaded(data)),
      error: (e) => emit(NotificationsState.error(e.toString())),
    );
  }
}
```

### Step 7: Create Screen + Layout

Create the screen and layout following the Screen + Layout pattern above.

### Step 8: Add Route

Add to `lib/navigation/app_router.dart`:

```dart
AutoRoute(
  page: NotificationsRoute.page,
  path: NotificationsScreen.path,
),
```

### Step 9: Run Code Generation

```bash
dart run build_runner build --delete-conflicting-outputs
```

---

## How to Add a New Screen (UI Only)

If you just need a new screen without a backend feature:

1. Create `lib/presentation/<feature>/<feature>_screen.dart` with `@RoutePage()` and `static const path`
2. Create `lib/presentation/<feature>/<feature>_layout.dart` with the UI
3. Add the route in `app_router.dart`
4. Run `dart run build_runner build --delete-conflicting-outputs`

---

## Key Files Reference

| File | What It Does |
|------|-------------|
| `lib/main.dart` | Initializes Hive and Firebase, launches app |
| `lib/app_entry.dart` | Root widget: MultiProvider, ScreenUtil, theme, locale, router |
| `lib/solution_injection.dart` | Full dependency injection graph |
| `lib/navigation/app_router.dart` | All route definitions |
| `lib/configs/app_config.dart` | Environment URLs (DEV/UAT/PROD) |
| `lib/configs/environment/environment_variables.dart` | Dart-define flags |
| `lib/domain/entities/result.dart` | `Result<T>` sealed class for error handling |
| `lib/data/datasource/network/exchange_models/response.dart` | `NetworkResponse<T>` sealed class |
| `lib/data/datasource/network/services/network_service/network_service.dart` | Dio HTTP client setup |
| `lib/data/datasource/network/interceptors/token_interceptor.dart` | Auth token injection |
| `lib/data/repositories/auth_repository.dart` | Reference repository implementation |
| `lib/presentation/auth/cubit/auth_cubit.dart` | Reference Cubit implementation |
| `lib/core/theme/theme_container.dart` | Theme factory and container |

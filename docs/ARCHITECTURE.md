# Architecture Guide

## Clean Architecture Layers

BalanceByte follows Clean Architecture with clear separation of concerns across three layers:

```
┌─────────────────────────────────────────────┐
│            Presentation Layer               │
│  Screens, Layouts, Cubits, Widgets          │
├─────────────────────────────────────────────┤
│              Domain Layer                   │
│  Repository Interfaces, Result<T> Entity    │
├─────────────────────────────────────────────┤
│               Data Layer                    │
│  Repositories, APIs, Storage, Models        │
└─────────────────────────────────────────────┘
```

**Dependency rule:** Each layer only depends on the layer below it. The presentation layer never directly accesses the data layer — it always goes through domain interfaces.

### Presentation Layer (`lib/presentation/`)

Contains UI code organized by feature. Each feature follows a **Screen + Layout** pattern:

- **Screen** — A `StatelessWidget` annotated with `@RoutePage()`. Its only job is to create a `BlocProvider` and render the Layout.
- **Layout** — Contains the actual UI tree using `BlocConsumer` or `BlocBuilder` to react to state changes.
- **Cubit** — Manages state for the feature. Calls repository methods and emits states.
- **State** — A `@freezed` sealed class defining all possible states.

### Domain Layer (`lib/domain/`)

Defines the business contracts:

- **Repository Interfaces** (`lib/domain/repositories/`) — Abstract classes (e.g., `IAuthRepository`) that declare what operations are available.
- **Entities** (`lib/domain/entities/`) — Core domain types. The most important is `Result<T>`:

```dart
// lib/domain/entities/result.dart
@freezed
class Result<T> with _$Result<T> {
  const factory Result.success(T data) = Success<T>;
  const factory Result.error(Object error) = Error;
}
```

### Data Layer (`lib/data/`)

Implements the domain contracts:

- **Repositories** (`lib/data/repositories/`) — Concrete implementations that coordinate between APIs and storage.
- **DataSources** (`lib/data/datasource/`) — Split into `local/` (Hive, SecureStorage, SharedPreferences) and `network/` (Dio APIs, Firebase services).
- **Models** (`lib/data/model/`) — DTOs for serialization/deserialization.

---

## Dependency Injection

DI is managed through Provider in `lib/solution_injection.dart`. The `SolutionInjection` class builds a hierarchical dependency graph:

```
Independent Services (no dependencies)
├── AppConfig
├── HiveHelper
├── SharedStorage
└── FlutterSecureStorage
    │
    ▼
Dependent Services (built via ProxyProvider)
├── ISecureStorage ← FlutterSecureStorage
├── EnvironmentHelper ← AppConfig
├── EnvironmentService ← AppConfig + EnvironmentHelper
├── ISolutionStorage ← EnvironmentService + HiveHelper
├── INetworkService ← EnvironmentService (+ interceptors)
├── IAuthenticationApi ← INetworkService
├── IUserApi ← INetworkService
├── IFirebaseAuthService ← INetworkService
├── IUserRepository ← IUserApi
├── ISolutionRepository ← ISolutionStorage
└── IAuthRepository ← ISecureStorage + IAuthenticationApi + IFirebaseAuthService
```

All services are injected at the app root in `AppEntry` via `MultiProvider`, making them available throughout the widget tree with `Provider.of<T>(context)`.

---

## State Management

The app uses **Cubit** (from flutter_bloc) for screen-level state management.

### Pattern

1. **State** — Defined as a `@freezed` sealed class with named constructors for each state variant:

```dart
// lib/presentation/auth/cubit/auth_state.dart
@freezed
class AuthState with _$AuthState {
  const factory AuthState.initial() = _Initial;
  const factory AuthState.loading() = _Loading;
  const factory AuthState.authenticated() = _Authenticated;
  const factory AuthState.error(String message) = _Error;
  // ...
}
```

2. **Cubit** — Extends `Cubit<State>`, receives repository via constructor, and emits states:

```dart
// lib/presentation/auth/cubit/auth_cubit.dart
class AuthCubit extends Cubit<AuthState> {
  final IAuthRepository authRepository;
  AuthCubit(this.authRepository) : super(const AuthState.initial());

  Future<void> login({required String login, required String password}) async {
    emit(const AuthState.loading());
    final result = await authRepository.login(login: login, password: password);
    result.when(
      success: (token) {
        authRepository.saveToken(token);
        emit(const AuthState.authenticated());
      },
      error: (error) => emit(AuthState.error(error.toString())),
    );
  }
}
```

3. **Screen** — Creates the `BlocProvider`:

```dart
// lib/presentation/auth/log_in_screen/log_in_screen.dart
@RoutePage()
class LogInScreen extends StatelessWidget {
  static const path = '/log_in_screen';

  @override
  Widget build(BuildContext context) {
    final authRepository = Provider.of<IAuthRepository>(context);
    return BlocProvider<AuthCubit>(
      create: (context) => AuthCubit(authRepository),
      child: const LogInLayout(),
    );
  }
}
```

4. **Layout** — Consumes state via `BlocConsumer`:

```dart
BlocConsumer<AuthCubit, AuthState>(
  listener: (context, state) {
    // Handle side effects (navigation, snackbars)
  },
  builder: (context, state) {
    // Build UI based on state
  },
)
```

### Additional State Mechanisms

- **ValueProvider** — Used for reactive theme mode and locale switching in `AppEntry`.
- **Provider** — Used for DI and simple state that doesn't need stream-based reactivity.

---

## Navigation

Navigation uses **auto_route** for type-safe, declarative routing.

### Configuration

Routes are defined in `lib/navigation/app_router.dart`:

```dart
@AutoRouterConfig(replaceInRouteName: 'Screen,Route')
class AppRouter extends _$AppRouter {
  @override
  List<AutoRoute> get routes => <AutoRoute>[
    AutoRoute(page: OnboardingRoute.page, path: OnboardingScreen.path, initial: true),
    AutoRoute(page: LogInRoute.page, path: LogInScreen.path),
    // ...
  ];
}
```

### Route Structure

```
OnboardingScreen (initial)
SignUpScreen
LogInScreen
EmailConfirmationScreen
PasswordRecoveryScreen
ResetPasswordScreen
UserProfileSetupScreen
ConnectHealthAppScreen
LogInSuccessScreen
EmailSuccessScreen
HomeScreen
├── MainScreen (bottom nav)
│   ├── AccountScreen
│   │   └── ReportsAnalyticsScreen
│   └── RecipesScreen
│       ├── FavouriteRecipesScreen
│       └── SingleRecipeScreen
└── TipsScreen
```

### Conventions

- Each screen defines a `static const path` used in route configuration.
- Route names are auto-generated by replacing `Screen` suffix with `Route` (e.g., `LogInScreen` -> `LogInRoute`).
- After adding or modifying routes, run `dart run build_runner build --delete-conflicting-outputs` to regenerate `app_router.gr.dart`.

---

## Network Layer

### Dio HTTP Client

The network layer is built on Dio, configured in `lib/data/datasource/network/services/network_service/network_service.dart`:

- **Base URL** — Set from environment config (`EnvironmentService.config.portalUrl`)
- **Timeouts** — 50 seconds default for connect, receive, and send
- **Retry** — Automatic retry via `dio_smart_retry` (3 retries with 500ms incremental delay)

### Interceptors

Interceptors are added in `solution_injection.dart`:

1. **LogInterceptor** — Logs all requests/responses for debugging
2. **TokenInterceptor** (`lib/data/datasource/network/interceptors/token_interceptor.dart`) — Injects `Authorization: Bearer <token>` header from SecureStorage on every request. Handles 401/403 responses for token refresh.
3. **RetryInterceptor** — Auto-retries failed requests

### Request/Response Flow

```
Cubit
  → Repository method
    → API client method
      → NetworkService.request<T>()
        → Dio (with interceptors)
          → HTTP Response
        → Parse via onParse callback
      → NetworkResponse<T> (SuccessResponse | ErrorResponse)
    → .when() bridges to Result<T>
  → Result<T> (Success | Error)
→ emit(state)
```

### NetworkResponse

The network layer uses its own sealed response type (`lib/data/datasource/network/exchange_models/response.dart`):

```dart
sealed class NetworkResponse<T> {
  Result<T> when({
    required Result<T> Function(T data) onSuccess,
    required Result<T> Function(Object error) onError,
  });
}
```

Repositories bridge `NetworkResponse` to `Result` using `.when()`:

```dart
final data = await _authenticationApi.login(login: login, password: password);
return data.when(
  onSuccess: Result.success,
  onError: Result.error,
);
```

---

## Error Handling

The app uses a **railway-oriented** error handling pattern with two layers:

### Network Layer: `NetworkResponse<T>`

- `SuccessResponse<T>` — Contains parsed data
- `ErrorResponse<T>` — Contains a `NetworkError` with `statusCode`, `baseUrl`, `path`

### Domain Layer: `Result<T>`

- `Result.success(T data)` — Wraps successful data
- `Result.error(Object error)` — Wraps any error object

### Flow

```
API call → try/catch DioException → NetworkResponse
    → Repository .when() → Result<T>
        → Cubit .when() → emit state
```

This ensures errors are never thrown but always handled explicitly through sealed class pattern matching.

---

## Local Storage

The app uses three storage mechanisms, each for a specific purpose:

| Storage | Implementation | Purpose | Location |
|---------|---------------|---------|----------|
| **Hive** | `SolutionStorage` | App data (theme, locale, preferences) | `lib/data/datasource/local/solution_storage.dart` |
| **SecureStorage** | `SecureStorage` | Auth tokens (access token, refresh token) | `lib/data/datasource/local/secure_storage.dart` |
| **SharedPreferences** | `SharedStorage` | Simple key-value flags | `lib/data/datasource/local/shared_storage.dart` |

Each storage has an interface in `lib/data/datasource/local/facade/` for testability.

---

## Theme System

The theme system supports vendor-based theming with light/dark mode capability:

```
ThemeFactory (abstract)
  └── ThemeContainer
        └── SolutionTheme (abstract)
              └── VendorThemeOneLight (concrete)
                    ├── SolutionColorTheme
                    ├── SolutionSizeTheme
                    ├── SolutionAssetsTheme
                    └── SolutionDataTheme
```

- `ThemeFactory` (`lib/core/theme/theme_container.dart`) provides the current theme via static getters.
- `ValueProvider<ThemeMode>` in `AppEntry` enables reactive theme switching.
- `flutter_screenutil` is initialized with a 375x812 design size for responsive scaling.

---

## Authentication Flow

```
User taps "Sign in with Google"
    │
    ▼
AuthCubit.loginWithGoogle()
    │ emit(AuthState.loading())
    ▼
AuthRepository.loginWithGoogle()
    │
    ├── FirebaseAuthService.signInWithGoogle()
    │       → Firebase Auth → returns Firebase token
    │
    ├── SecureStorage.saveToken(firebaseToken)
    │
    ├── AuthenticationApi.exchangeFirebaseTokenForAppToken()
    │       → Dio POST → returns app TokenModel
    │
    └── SecureStorage.removeToken() (cleans Firebase token)
    │
    ▼
NetworkResponse<TokenModel>.when()
    → Result.success(token)
    │
    ▼
AuthCubit
    ├── authRepository.saveToken(token)
    │       → SecureStorage.saveToken(accessToken)
    │       → SecureStorage.saveRefreshToken(refreshToken)
    │
    └── emit(AuthState.authenticated())
    │
    ▼
UI navigates to HomeScreen
```

For email/password login, the flow is simpler — directly calls `AuthenticationApi.login()` without Firebase.

---

## Widget Architecture (Atomic Design)

Widgets in `lib/widgets/` follow Atomic Design methodology:

### Atoms (`lib/widgets/atoms/`)

The smallest, most basic UI elements. They have no dependencies on other custom widgets.

- `spacing.dart` — Standard spacing widgets
- `nutritional_badge.dart` — Badge for nutritional info
- `pin_field.dart` — Single OTP input field
- `handle_bar.dart` — Bottom sheet drag handle
- `story_image.dart` — Circular story avatar
- `custom_container.dart` — Base styled container

### Molecules (`lib/widgets/molecules/`)

Combinations of atoms that form single-responsibility UI components.

- `custom_button.dart` — Styled buttons
- `custom_form_field.dart` — Input fields with labels and validation
- `custom_dropdown_menu.dart` — Dropdown selectors
- `recipe_item.dart` — Recipe card
- `nutrition_balance_card.dart` — Nutritional data display
- `hydration_balance_card.dart` — Hydration metrics card
- `photo_upload_widget.dart` — Image selection UI

### Organisms (`lib/widgets/organisms/`)

Complex composites that combine multiple molecules into functional UI sections.

- `custom_appbar.dart` — App bar with navigation
- `recipe_list.dart` — Scrollable recipe collection
- `filter_drawer.dart` — Side drawer with filter options
- `user_stories_list.dart` — Horizontal story carousel
- `social_media_buttons.dart` — Social sign-in button group
- `profile_completion.dart` — Profile progress indicator
- `horizontal_meal_list.dart` — Horizontal scrolling meal cards

### Charts (`lib/widgets/charts/`)

Data visualization components using fl_chart and Syncfusion:

- `bar_chart.dart`, `line_chart.dart`, `donut_chart.dart`, `radar_chart.dart`

### Pages (`lib/widgets/pages/`)

Page-level widget components for specific features:

- `camera_view.dart` — Camera preview for story capture
- `preview_view.dart` — Image preview before posting

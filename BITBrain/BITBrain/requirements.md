# BITBrain ("Smart Spark") — Project Requirements & Orientation

> Read this first when you have forgotten what the project is about.
> Last reviewed against the source: 2026-12-30 (branch `feature/SS-031-add-local-notifications-feature`).

---

## 1. What is this app?

**Smart Spark** (Xcode project/target name: `BITBrain`) is an iOS **ChatGPT client** where the **user brings their own OpenAI API key**.

- The user creates an account (email + password) → account and profile live in **Supabase**.
- The user pastes their own **OpenAI API key** to "activate" the chat.
- The user chats with OpenAI (currently `gpt-3.5-turbo`) in a full-screen chat.
- Extras: profile with avatar, feature-request board (WishKit), tutorial, rate/share, privacy policy, weekly local reminder.

The developer does **not** pay for OpenAI usage: every user supplies their own key.

---

## 2. Tech stack

| Area | Technology |
|---|---|
| UI | SwiftUI (`ObservableObject` / `@Published`; `@Observable` used only in `AuthenticationManager`) |
| Backend | **Supabase** Swift SDK: Auth, Postgres table `profiles`, Storage bucket `photos` |
| AI | **OpenAI** Swift package (MacPaw) — chat completions |
| Feedback board | **WishKit** (`wishkit-ios`) |
| Local storage | `UserDefaults` (cached user + OpenAI key) |
| Notifications | `UserNotifications` (local, calendar trigger) |
| Reviews | StoreKit (`SKStoreReviewController`) |
| Dependencies | Swift Package Manager **and** CocoaPods (Podfile present) |
| Tests | XCTest + ViewInspector, hand-written mocks |

---

## 3. Core business logic

### 3.1 Authentication & session
1. App launches into **Splash** (`SplashScreenView`). It asks Supabase for the current user (`getAuthenticatedUser`).
2. Logged in → `AppRoot.home`. Not logged in → `AppRoot.authentication` (Login).
3. **Register**: `auth.signUp` → fetch authenticated user id → build `UserModel` → cache in `UserDefaults` → insert row in `profiles`.
4. **Login**: `auth.signIn` → fetch user id → load `profiles` row → cache in `UserDefaults`.
5. **Logout**: `auth.signOut` + clear `UserDefaults` → root goes back to `.splash` (which re-checks auth).
6. **Delete account**: deletes the `profiles` row, clears `UserDefaults`, root → `.splash`. *(Known gap: auth user and stored image are not deleted — see §8.)*

### 3.2 Chat activation (the "API key" flow)
- `HomeView` shows **Active/Inactive** based on whether `AppState.apiKeyValue` is empty.
- Inactive → tapping opens `CustomSheetView` to enter the OpenAI key. On confirm the key is saved (`AppState.saveApiKey`) and the chat opens.
- Active → tapping opens `ActiveChatView` (full screen).
- **Deactivate** (button in chat) clears the key.
- *(Known gap: key validation is a placeholder — only checks length > 150 — it does not call OpenAI.)*

### 3.3 Chatting
- `ChatController.sendMessage` appends the user message, then `getBotReply` calls OpenAI with **only the latest message** (no history), model `gpt3_5Turbo`.
- Reply is appended to `messages`; `ActiveChatView` renders them via `MessageCellView`.
- Messages are **in memory only** (not persisted). Failures are only `print`ed.

### 3.4 Profile & avatar
- Profile data comes from the cached `UserModel` in `UserDefaults`.
- Avatar: pick with `PhotosPicker` → upload PNG to Supabase Storage `photos/private/<uuid>.png` → store the returned path in `profiles.profile_image` and in `UserDefaults` → downloaded back via `downloadImage(path:)`.

### 3.5 Weekly "keep Supabase alive" reminder
- Reason: free-tier Supabase projects get **paused after inactivity**.
- `LocalNotificationService` schedules a repeating notification **every Monday at 10:00** asking the user to update their profile image.
- Triggered from `HomeView.onAppear`. If permission is denied, an alert offers to open iOS Settings.
- Notification id: `supabaseReminder` (re-scheduling replaces the existing one).
- `AppDelegate` is the `UNUserNotificationCenterDelegate`: shows banner + sound in foreground; tap handling is a stub (no deep link yet).

### 3.6 Feedback / feature requests
- Settings → "Feature Requests" opens `ThreadArchiveView`, which wraps `WishKit.FeedbackListView` (configured in `WhishKitManager`). *(The file/type name is a leftover from an older "thread archive" idea.)*

### 3.7 Other
- **Tutorial** (`TutorialView`, `TutorialCardView`, `TutorialData`) opened from the info button on Home.
- **Rate this App**: in-app review prompt or App Store write-review URL (`ReviewManager`).
- **Privacy Policy**: `WebView` wrapper.
- **Share**: Settings grid item.

---

## 4. Architecture

**MVVM + Coordinators**, SwiftUI, with a root-state switcher.

```
BITBrainApp  (@main, AppDelegate adaptor)
 └─ AppRootManager.currentRoot
     ├─ .splash          → SplashScreenView(+ViewModel)
     ├─ .authentication  → LoginView ←── AuthCoordinator   (path: [.register])
     │                                    └─ RegistrationView
     └─ .home            → ContentView → CustomTabBarView (TabView)
                              ├─ HomeView ──fullScreenCover──▶ ActiveChatView
                              │      ├─ CustomSheetView (API key entry)
                              │      └─ TutorialView
                              └─ SettingsView ←── SettingsCoordinator
                                     ├─ ProfileView
                                     ├─ ThreadArchiveView (WishKit)
                                     └─ PrivacyPolicyView
```

### Layers / responsibilities
| Layer | Files | Role |
|---|---|---|
| Views | `Screens/**/…View.swift`, `CustomViews/**` | UI only |
| ViewModels | `LoginViewModel`, `RegistrationViewModel`, `ProfileViewModel`, `SettingsViewModel`, `SplashScreenViewModel`, `*NavigationViewModel` | Screen logic; dependencies injected via `init` with default values |
| Coordinators | `AuthCoordinator`, `SettingsCoordinator` + `Coordinator`/`Destinations` protocols | Own the navigation `path`; `redirect(_:)` maps destination → view; applied with `.applyNavigation(coordinator:)` |
| Root router | `AppRootManager` (+ `AppRootManaging` protocol) | Switches between splash / auth / home |
| Services | `AuthenticationManager` (Supabase), `LocalNotificationService` | Network and system services, behind protocols |
| State | `AppState` (API key + `ChatController`), `ChatController` | Chat/API-key state |
| Helpers | `UserDefaultsHelper` (protocol-backed), `AvatarImageHelper`, `StringHelper` | Utilities |
| Models | `UserModel` (maps to `profiles`: `user_name`, `user_email`, `profile_image`), `Message`, `AppChat` | Data types |

### Dependency-injection convention
ViewModels take **protocols** (`AuthenticationManagerProtocol`, `UserDefaultsHelperProtocol`, `NotificationServiceProtocol`) in `init`, defaulting to the real implementation (`AuthenticationManager.shared`, `UserDefaultsHelper()`). Tests pass mocks from `BITBrainTests/MockManagers` and `MockHelpers`.

---

## 5. Data & persistence

| Data | Where | Notes |
|---|---|---|
| Account credentials/session | Supabase Auth | Managed by the SDK |
| User profile | Supabase table `profiles` (`id`, `user_name`, `user_email`, `profile_image`) | |
| Avatar image | Supabase Storage bucket `photos`, path `private/<uuid>.png` | |
| Cached user | `UserDefaults` key `user` (JSON) | Cleared on logout/delete |
| OpenAI API key | `UserDefaults` — **two key names exist**: `openAIAPIToken` (`AppState`) and `openAiAPIToken` (`UserDefaultsHelper`) | Bug, see §8 |
| Chat messages | In memory (`ChatController.messages`) | Lost on app restart |

---

## 6. Testing

- Location: `BITBrainTests/` — coordinators, `AppRootManager`, and view models (Login, Registration, Profile, Settings, Splash).
- Mocks: `MockAuthenticationManager`, `MockUserDefaultsHelper`.
- **Not covered**: `ChatController`, `NotificationService`, Home/Active chat flow, `AppState`.

---

## 7. Strengths (keep these)

- Typed coordinator navigation.
- Protocol-based services and DI in view models; tests exist.
- Well-built notification service (calendar trigger, replaces duplicates).
- Clear folder structure; async/await on the network layer.

---
---
-
## 8. Quick orientation: "where do I look?"

| I want to change… | Open |
|---|---|
| App start / which screen shows first | `Screens/Main/BITBrainApp.swift`, `NavigationSetupModifier/AppRootManager.swift` |
| Login / register logic | `Screens/LoginScreen/`, `Screens/RegistrationScreen/`, `Api/AuthenticationManager.swift` |
| Navigation between screens | `Coordinators/`, `Protocols/Coordinator.swift`, `Protocols/Destinations.swift` |
| Chat behaviour / OpenAI call | `Models/AppChat.swift` (`ChatController`), `Screens/ActiveChatView/` |
| API key entry / activation | `Screens/HomeScreen/HomeView.swift`, `CustomViews/CustomAlertViews/CustomAlert.swift`, `Api/AppState.swift` |
| Profile / avatar | `Screens/ProfileScreen/`, `Helpers/AvatarImageHelper.swift` |
| Reminder notification | `Services/NotificationService.swift`, `Api/AppDelegate.swift`, `HomeView.swift` |
| Feature requests | `Screens/ThreadArchiveScreen/`, `Config/WhishKitManager.swift` |
| Tabs | `CustomViews/TabBarView/CustomTabBarView.swift` |
| Tests / mocks | `BITBrainTests/` |

---

## 9. Conventions to follow

- 4-space indentation; PascalCase types, camelCase members.
- ViewModels receive dependencies through `init` using **protocols**; add a mock in `BITBrainTests` for every new protocol.
- New screens: add a case to the relevant `Destinations` enum and map it in the coordinator's `redirect(_:)`.
- Prefer async/await over completion handlers and Combine.
- Never commit secrets; use `.xcconfig` for keys/URLs.
- Branch naming: `feature/SS-<ticket>-<short-description>`; commit messages prefixed `SS-<ticket>:`.

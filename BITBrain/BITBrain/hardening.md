# BITBrain ("Smart Spark") — Hardening Plan

> Companion to `requirements.md`. That file explains *what the app is*; this file lists *everything that must be fixed* and *the order to do it in*.
> Based on a full source review (2026-12-30), branch `feature/SS-031-add-local-notifications-feature`.

**How to use this file**
- Every issue has an ID (`SEC-1`, `COR-2`, …), the file where it lives, why it matters, and a concrete fix.
- Section 2 is the work plan: phases in recommended order, each with step-by-step tasks and a "done when" check.
- Tick the boxes as you go. Do **one phase per branch/PR** (`feature/SS-<ticket>-<short-description>`, commits prefixed `SS-<ticket>:`).

**Severity:** 🔴 High (security / data loss / wrong behaviour) · 🟠 Medium · 🟡 Low (quality / maintainability)

---

# 1. Issue catalogue

## 1.1 Security

### SEC-1 🔴 Supabase URL and anon key hardcoded in source
- **Where:** `Api/AuthenticationManager.swift` → `extension SupabaseClient { static var client }`
- **Why it matters:** The anon key is *designed* to be public, so this is not a leaked secret by itself, but it is committed to git history, cannot be rotated per environment (debug/release), and **its safety depends entirely on Row Level Security (RLS)** in Supabase. If RLS is weak, anyone with the key can read/write other users' rows.
- **Fix:**
  - Move URL + key to a `Config.xcconfig` (separate Debug/Release), expose via `Info.plist` keys, read through a small `AppConfig` type.
  - Add the xcconfig with real values to `.gitignore`; commit a `Config.example.xcconfig`.
  - In Supabase dashboard: enable RLS on `profiles` and the `photos` bucket; policies: `auth.uid() = id` for select/insert/update/delete on `profiles`; storage policy limited to the user's own folder.
  - Consider rotating the anon key after moving it, since the old one is in git history.

### SEC-2 🔴 OpenAI API key stored in plain `UserDefaults`
- **Where:** `Api/AppState.swift`, `Helpers/UserDefaultsHelper.swift`
- **Why:** `UserDefaults` is an unencrypted plist, included in unencrypted backups. The key is a billable credential belonging to the user.
- **Fix:** Create `KeychainService` (protocol `SecretStoring` + `KeychainSecretStore` using `SecItemAdd/CopyMatching/Update/Delete`, accessibility `kSecAttrAccessibleAfterFirstUnlockThisDeviceOnly`). Store the key there. Migrate once: if the old `UserDefaults` value exists, copy to Keychain, then delete it.

### SEC-3 🔴 Two different UserDefaults keys for the same OpenAI key
- **Where:** `AppState` uses `"openAIAPIToken"`; `UserDefaultsHelper` uses `"openAiAPIToken"` (different casing = different entries).
- **Effect:** `emptyUserDefaults()` on logout/delete removes only one of them. **After logout, the next user on the same device can still have a stored key**, and `HomeView`'s key check and `AppState` can disagree.
- **Fix:** One constant in one place (the new `SecretStoring`). `AppState` reads/writes through it. Logout and delete-account must call `removeOpenAIKey()`.

### SEC-4 🔴 "Delete account" is incomplete and reports false success
- **Where:** `AuthenticationManager.deleteUserFromDatabase`, `ProfileViewModel.deleteAccount`
- **Problems:**
  1. Only the `profiles` row is deleted. The **Supabase auth user remains** (can still log in; email is still registered).
  2. Uploaded avatar images in `photos/private/…` are never deleted.
  3. The `catch` block inside `deleteUserFromDatabase` only `print`s, so the method never throws → `ProfileViewModel` calls `onSuccess()` even when deletion failed.
  4. The notification reminder is not cancelled and the OpenAI key is not cleared (see SEC-3).
  5. App Store Review Guideline 5.1.1(v) requires in-app account deletion to actually delete the account.
- **Fix:** Supabase Edge Function (or SQL `security definer` RPC) `delete_account` that, for the calling user, deletes storage objects, the `profiles` row, then the auth user (needs service-role key **server-side only**). App calls it, rethrows errors, and on success clears Keychain, `UserDefaults`, and cancels the reminder.

### SEC-5 🟠 Avatar path is predictable/unscoped
- **Where:** `saveAndUploadUserProfileImage` uploads to `private/<random-uuid>.png` (shared folder for all users); old images are never removed when replaced.
- **Fix:** Store under `<userId>/avatar.png` with `upsert: true` (also stops storage leaking orphans) and an RLS policy bound to `auth.uid()`.

### SEC-6 🟠 Credentials and user data logged / cached loosely
- **Where:** `print(error.localizedDescription)` across `AuthenticationManager` and view models; full `UserModel` (email) cached in `UserDefaults`.
- **Fix:** Replace `print` with `os.Logger` (privacy: `.private` for any user data); keep only non-sensitive fields in `UserDefaults` or fetch from Supabase on demand.

### SEC-7 🟡 Weak password policy / validation lives only in UI helpers
- **Where:** `PasswordErrorType`, `StringHelper`, `RegistrationViewModel`
- **Fix:** Centralise validation in one `Validator` type with unit tests; keep server-side minimum length configured in Supabase Auth settings.

---

## 1.2 Correctness / behaviour bugs

### COR-1 🔴 API key validation is fake
- **Where:** `CustomAlert.swift` → `CustomSheetView.validateApiKey`
- **Now:** waits 1 second, accepts if `key.count > 150`. Real OpenAI keys (`sk-…`, `sk-proj-…`) are not guaranteed to be that long, so **valid keys can be rejected**, and **any 151-char junk string is accepted**.
- **Fix:** Add `OpenAIKeyValidator` (protocol) that calls a cheap authenticated endpoint (e.g. list models) and maps `401` → invalid key, `429`/quota → "billing/quota", network error → "try again". Show the specific message in the sheet (`errorMessage` currently never displayed).

### COR-2 🔴 Chat has no memory
- **Where:** `Models/AppChat.swift` → `ChatController.getBotReply`
- **Now:** only the *latest* message is sent, so the model can't follow a conversation.
- **Fix:** Map `messages` → `[ChatQuery.ChatCompletionMessageParam]` (`.user` / `.assistant`), optionally prepend a `.system` prompt, and cap history (token/char budget or last N messages).

### COR-3 🔴 Chat errors are silent and the UI can hang
- **Where:** `getBotReply` → `case .failure: print("failure")`; also `guard let choice … else { return }`
- **Effect:** On wrong key, quota exceeded, or no network the user sees nothing; no loading indicator exists at all.
- **Fix:** Add `isSending`, `errorMessage` state; show a typing indicator while waiting; show an inline error bubble with a "Retry" button; disable send while sending and when the text is empty/whitespace (currently empty messages can be sent).

### COR-4 🟠 Model hardcoded and outdated
- **Where:** `getBotReply` → `.gpt3_5Turbo`
- **Fix:** `ChatModel` setting (stored in `UserDefaults`), default to a current model, exposed in Settings. Verify model ids against OpenAI's current list rather than hardcoding.

### COR-5 🟠 Splash race condition
- **Where:** `SplashScreenView.onAppear`
- **Now:** a `Task` sets `isLoggedIn` while a fixed 2.5 s `asyncAfter` reads it. If the auth call takes >2.5 s (slow network), a **logged-in user is sent to Login**.
- **Fix:** One async flow: `async let isLoggedIn = viewModel.isUserLoggedIn()`; `try? await Task.sleep(for: .seconds(1.5))` for minimum display; then `await` the result and set the root once. Also handle "offline": a cached session should still go to `.home`.

### COR-6 🟠 `getAuthenticatedUser()` treats every error as "logged out"
- **Where:** `AuthenticationManager.getAuthenticatedUser`
- **Effect:** A network error looks identical to "no session". Use the SDK's session (`authClient.session`) and distinguish "no session" from "network failure".

### COR-7 🟠 Login/Register navigation uses hardcoded delays
- **Where:** `LoginView` (`asyncAfter(.now() + 1)`), `RegistrationView` (similar)
- **Fix:** Navigate immediately on success (`await`), drop the delay.

### COR-8 🟠 Login saves the profile in a fire-and-forget `Task`
- **Where:** `LoginViewModel.loginUser` → `saveUserDataToDatabase(userId:)` (misleading name; it fetches from DB and caches locally)
- **Effect:** `completion(true)` fires *before* the profile is cached, so the home screen / Profile can open with no cached user. If the profile row is missing, nothing happens silently.
- **Fix:** `await` the profile fetch inside the login flow; define behaviour when the row is missing (create it or show an error).

### COR-9 🟠 Registration can leave a half-created account
- **Where:** `RegistrationViewModel.registerUser`
- **Effect:** `signUp` succeeds, then the `profiles` insert may fail (error only printed) → auth user exists without a profile. If Supabase email confirmation is on, `getAuthenticatedUser()` returns nil and registration is reported as failed although the account was created.
- **Fix:** Create the profile row with a **database trigger** on `auth.users` insert (server-side, atomic) *or* handle failure with retry + user-visible error. Handle the "confirm your email" state explicitly.

### COR-10 🟠 Profile save issues
- **Where:** `ProfileViewModel.saveProfile`
- **Problems:** If upload fails, `imageUrl` is `nil` and the profile is **overwritten with `photoUrl: nil`** (the old avatar reference is lost). The UI sets `isImageChanged = false` regardless of success. `fetchUserData` calls `downloadImage(path: "")` when there is no photo.
- **Fix:** Abort (and show an error) if upload returns nil; keep the old `photoUrl`; only reset `isImageChanged` on success; skip download when `photoUrl` is nil/empty; compress/resize the image before upload.

### COR-11 🟠 Logout does not clean everything
- **Where:** `SettingsViewModel.logout`, `NotificationService`
- **Missing:** cancel the Supabase reminder (`cancelSupabaseReminder()` exists but is never called), clear the in-memory chat history, clear the OpenAI key (SEC-3). Logout also shows the confirmation `Alert` with title/message fallbacks `"Unknown"`.

### COR-12 🟠 Notification reminder fires regardless of login/permission state
- **Where:** `HomeView.onAppear` → `requestPermissionAndSchedule()` on every appearance
- **Fix:** Schedule once after login; re-schedule only if missing (check pending requests); cancel on logout/delete. Implement the `didReceive response` deep link (currently a no-op) to open Profile. Revisit the product reason: keep-alive reminders only help if the user actually *changes* the profile image — consider a server-side cron/ping (e.g. GitHub Action hitting Supabase weekly) or upgrading the Supabase plan instead of relying on users.

### COR-13 🟡 `AlertViewModel.alert` is not `@Published`
- Alert content can be stale when `showAlert` flips. Make the alert a single `@Published var alert: CustomAlert?` and bind with `.alert(item:)`.

### COR-14 🟡 Dead/duplicate logic in `UserDefaultsHelper`
- It is both a `ObservableObject` with `@Published apiToken` (with `didSet` persistence) *and* exposes `get/set/removeOpenAiAPIToken`. Two APIs for the same value. Remove one when moving to Keychain (SEC-2).

---

## 1.3 Architecture / maintainability

### ARC-1 🔴 Three `ChatController` instances; duplicated state
- **Where:** `CustomTabBarView` (`@StateObject chatController`), `AppState` (`let chatController`, created in the same view), `HomeView` (`@StateObject var chatController` parameter, **never used**). `ActiveChatView` creates yet another `@StateObject` from `appState.chatController` but then calls `appState.chatController.sendMessage`.
- **Effect:** Confusing source of truth; only works because the right one happens to be used. `ChatController(apiToken: "")` is created with an empty token and OpenAI client is replaced via `DispatchQueue.main.async`.
- **Fix:** One `ChatViewModel` owned by the tab/app root and injected via `.environment`. Remove the unused parameter and the others.

### ARC-2 🟠 Dead code
- `HomeViewModel` + `AppMessage` (fetchData appends a fake "Hello"); `HomeView.apiKeyValue` and `userDefaultsHelper` usage; `AppChat` struct; commented-out `#Preview`s; `print("back back ...")`.
- **Fix:** Delete; confirm with a build + search for references first.

### ARC-3 🟠 Singleton + client created on every access
- **Where:** `AuthenticationManager.shared`; `SupabaseClient.client` is a *computed* `static var`, so `authClient`, `databaseClient`, `storageClient` are **three separate `SupabaseClient`s**, each with its own session/auth listener.
- **Fix:** Make it `static let` (quick win) → then create one client in the app root, build `AuthenticationManager(client:)`, and inject via `@Environment`/initializer. Default parameter values on view-model inits can then be removed.

### ARC-4 🟠 View models owned incorrectly
- **Where:** `LoginView`, `SettingsView`, `ProfileView`, `SplashScreenView` — `@ObservedObject var viewModel = XViewModel()`.
- **Effect:** `@ObservedObject` does not own the object; when the parent re-renders, the view model is **recreated and state (text fields, loading) can be lost**. `SettingsCoordinator.redirect` also creates a new `SettingsNavigationViewModel` on every call.
- **Fix:** `@StateObject` (or `@State` with `@Observable`), or inject from the parent.

### ARC-5 🟠 Mixed concurrency models
- `DispatchQueue.main.async`, completion handlers (`saveUserToDatabase(completion:)`, `updateUserDataInDatabase(completion:)`, `loginUser(completion:)`), `Task { await MainActor.run }`, and `async` — in the same flows.
- **Fix:** Mark view models `@MainActor`; make service methods `async throws`; view models expose `async` functions; views call them in `Task {}`/`.task {}`. No completions, no `DispatchQueue`.

### ARC-6 🟠 Swallowed errors / `Bool` and `nil` returns
- **Where:** nearly every method in `AuthenticationManager` (`login → Bool`, `register → Bool`, `downloadImage → nil`, `saveAndUpload… → nil`).
- **Effect:** Cannot show "wrong password" vs "no network" vs "email already used". Login always says "wrong email or password".
- **Fix:** `async throws` + `AppError` (see Phase 6), mapped to user-facing messages in the view model.

### ARC-7 🟡 `AuthenticationManager` mixes concerns/imports
- Auth + database + storage in one class; imports `OpenAI` and `SwiftUI` unnecessarily; uses `@Observable` while everything else is `ObservableObject`.
- **Fix:** Split into `AuthService`, `ProfileRepository`, `AvatarStorage` (each a protocol). Remove unused imports.

### ARC-8 🟡 `LocalNotificationService` created in a computed property
- **Where:** `HomeView.notificationService`
- **Fix:** Create once (injected or `@State`), not on each access.

### ARC-9 🟡 Naming leftovers / misleading names
- `HomeView.swift` header "ChatView"; `ActiveChatView.swift` header "RecentThreadsView"; `ThreadArchiveView` actually shows WishKit feature requests; `AuthenticationManager.swift` header "AuthService"; `WhishKitManager` (typo → `WishKitManager`); `UIAplication+Extension` (typo → `UIApplication`); `secundaryButton`; `SettingsViewModel`/`SettingsNavigationViewModel` naming overlap; `SplashScreen/AuthNavigationViewModel.swift` lives in the wrong folder.
- **Fix:** Rename in Xcode (right-click → Rename, so references update) in a dedicated, mechanical commit.

### ARC-10 🟡 Two dependency managers
- CocoaPods (`Podfile`, `Pods/`) **and** Swift Package Manager. Check what the Podfile still provides; migrate to SPM and delete `Pods/` + `.xcworkspace` dependency if possible. Fewer build issues, faster CI.

### ARC-11 🟡 Navigation pattern duplicates
- `AuthNavigationViewModel` and `SettingsNavigationViewModel` are thin wrappers around the coordinators; views could take the coordinator directly. Also `AppRootManager` + `AppRootManaging` is only used in tests. Keep, but document or simplify.

---

## 1.4 UI / UX

### UI-1 🟠 Deprecated / fragile navigation
- `NavigationView` used in `LoginView`, `SettingsView`, `ProfileView`, `ActiveChatView`, `ThreadArchiveView`, **nested inside coordinator stacks** → double nav bars, hidden back buttons, manual `chevron.left` buttons everywhere.
- **Fix:** One `NavigationStack(path: $coordinator.path)` per flow; use the native back button and `navigationDestination(for:)`.

### UI-2 🟠 `UIScreen.main.bounds`
- `HomeView` (button width), `CustomSheetView` (text field width). Breaks on iPad / split view / rotation.
- **Fix:** `.frame(maxWidth: .infinity)` with padding, or `containerRelativeFrame`.

### UI-3 🟠 Chat screen UX
- No auto-scroll to latest message (uses `.id(refreshTrigger)` to force redraw, which also resets scroll position), `self.messages = self.messages` hack, no keyboard handling, no empty state, no loading indicator, no copy/regenerate.
- **Fix:** `ScrollViewReader` + `.onChange(of: messages.last?.id)`, remove the hacks, `.scrollDismissesKeyboard(.interactively)`, empty state, typing indicator.

### UI-4 🟡 Magic numbers
- Tab-bar border `offset(y: -49)`, fixed `frame(height: 180)` cells, `Text("     Close")` padded with spaces, etc.
- **Fix:** Remove the custom border (use `toolbarBackground`/standard tab bar appearance), use layout instead of spaces/offsets.

### UI-5 🟡 No dark mode, no Dynamic Type
- Hardcoded `.white` backgrounds, `.system(size:)` fonts everywhere.
- **Fix:** Semantic colors in the asset catalog (light/dark variants), text styles (`.title2`, `.body`) with `design: .serif` where wanted, test at the largest accessibility size.

### UI-6 🟡 Hardcoded strings, no localization
- **Fix:** Move to a String Catalog (`.xcstrings`); use `LocalizedStringResource` for strings built in code.

### UI-7 🟡 Accessibility gaps
- Icon-only buttons (`info.circle`, `star`, send, back chevrons) lack labels; `accessibilityLabel` exists only in the API-key sheet.
- **Fix:** Add labels/hints; run the VoiceOver audit.

### UI-8 🟡 Force unwraps / crashes
- `HomeView`: `URL(string: UIApplication.openSettingsURLString)!`; `ReviewManager.requestReviewManually`: `fatalError("Expected a valid URL")`; `SupabaseClient.client`: `URL(string:)!`.
- **Fix:** Use `guard let` / constants verified in a unit test; never `fatalError` for a user action.

---

## 1.5 Testing

### TST-1 🟠 No tests for the riskiest code
- Missing: `ChatController`/`ChatViewModel`, `LocalNotificationService`, `AppState`, key store, validators.

### TST-2 🟠 Timing-based tests
- `LoginViewModelTests` and similar rely on `expectation` + `wait(timeout:)` because the view models use `DispatchQueue.main.async` (ARC-5). Flaky by design.
- **Fix:** After `@MainActor async` refactor, tests become `async` and `await` directly.

### TST-3 🟡 Tests that test the mock
- `test_mockLogin` asserts the mock behaves like the mock. Replace with a test of real view-model behaviour.

### TST-4 🟡 XCTest → Swift Testing
- Migrate to `import Testing` (`@Test`, `#expect`) after the concurrency refactor (use the project's `modernize-tests` skill); keep UI tests on XCUIAutomation.

### TST-5 🟡 No CI
- Add a GitHub Action running `xcodebuild test` on PRs, and a build-warnings gate.

---

## 1.6 Release / compliance

### REL-1 🟠 Privacy manifest and data disclosure
- Verify `PrivacyInfo.xcprivacy` declares `UserDefaults` required-reason API usage and collected data (email, user id, photos), matches the App Store privacy labels and the in-app Privacy Policy. WishKit and Supabase SDK manifests should also be present.

### REL-2 🟡 OpenAI usage disclosure
- Messages are sent to OpenAI with the user's own key. State that clearly in the Privacy Policy and during key entry.

### REL-3 🟡 Debug logging in release
- Remove `print` statements (ties to SEC-6).

---

# 2. Work plan (recommended order)

> Order is chosen by: (1) risk to users/data first, (2) fixes that unblock later work, (3) cosmetic changes last.
> Rule of thumb: **after each phase the app must build, tests must pass, and the app must still run.**

## Phase 0 — Safety net (≈ ½ day)
*Do this first so every later change is verifiable.*
- [ ] Merge/close the current branch (`SS-031`), branch off `main`.
- [ ] Run the full test suite; record the baseline (what passes/fails today).
- [ ] Add `.gitignore` entries for future config (`Config.xcconfig`, `*.local.xcconfig`).
- [ ] Manually smoke-test and write down the golden path: Register → Login → Add API key → Chat → Profile photo → Logout → Delete account.
- **Done when:** baseline recorded; you can repeat the golden path in < 3 min.

## Phase 1 — Secrets & data safety (SEC-1, SEC-2, SEC-3, SEC-5, ARC-3 quick win)
1. [ ] **Make the Supabase client a single instance** (`static let` instead of computed `static var`) — 1-line quick win; removes 3× clients.
2. [ ] Create `AppConfig` + `Config.xcconfig` (Debug/Release); move URL + anon key; add `Config.example.xcconfig`; wire `Info.plist` keys; update `AuthenticationManager`.
3. [ ] Supabase dashboard: enable RLS + policies for `profiles` and `photos` bucket (SEC-1, SEC-5). Test with a second account that you cannot read the first account's data.
4. [ ] Create `SecretStoring` protocol + `KeychainSecretStore`; add `MockSecretStore` for tests.
5. [ ] Replace OpenAI key storage in `AppState` and `UserDefaultsHelper` with the store; add one-time migration from both old `UserDefaults` keys; delete the old keys.
6. [ ] Logout and delete-account clear the key (Keychain), cached user, and cancel the reminder (COR-11).
7. [ ] Write tests: store save/read/delete; migration; logout clears everything.
- **Done when:** no URL/key in source; the OpenAI key never appears in `UserDefaults`; after logout, a new login shows chat "Inactive".

## Phase 2 — Account deletion that really deletes (SEC-4, COR-9)
1. [ ] Create the Supabase Edge Function / RPC `delete_account` (deletes storage objects → `profiles` row → auth user). Keep the service-role key **only** on the server.
2. [ ] Add `deleteAccount() async throws` to the service protocol; remove the swallowed `catch`.
3. [ ] `ProfileViewModel.deleteAccount` awaits it; on error show an alert and **do not** clear local state; on success clear Keychain/`UserDefaults`/notifications and go to `.authentication`.
4. [ ] (Optional, recommended) Add a DB trigger that creates the `profiles` row when an auth user is created, to make registration atomic (COR-9).
5. [ ] Tests: success path, failure path (mock throws → UI error, local data kept).
- **Done when:** after deleting, the same email can register again and no rows/objects remain for the old user id.

## Phase 3 — Make chat correct (COR-1, COR-2, COR-3, COR-4, ARC-1, ARC-2)
1. [ ] Delete dead code: `HomeViewModel`, `AppMessage`, unused `HomeView` params/state, extra `ChatController`s (ARC-1/2). Keep **one** chat owner.
2. [ ] Create `ChatService` protocol (wraps the OpenAI package) + `MockChatService`.
3. [ ] New `@MainActor` chat view model: `messages`, `isSending`, `errorMessage`, `send(_:)` (`async`), trims input, ignores empty text.
4. [ ] Send full (capped) history; add optional system prompt.
5. [ ] Replace fake key validation with a real call via `OpenAIKeyValidator`; show specific errors (invalid key / quota / offline) in `CustomSheetView`.
6. [ ] Surface errors in the UI: inline error row + Retry; typing indicator.
7. [ ] Model selection setting (default to a current model).
8. [ ] Tests: history mapping, error → state, key validator status-code mapping, empty message ignored.
- **Done when:** the bot remembers earlier turns; a wrong key shows "Invalid API key"; airplane mode shows a retryable error.

## Phase 4 — Auth & launch flow correctness (COR-5, COR-6, COR-7, COR-8, COR-10, COR-12)
1. [ ] Splash: single async flow (await auth + minimum display time); treat network failure ≠ logged out.
2. [ ] Remove all hardcoded delays in Login/Registration navigation.
3. [ ] Login awaits the profile fetch before navigating; define the "missing profile" behaviour.
4. [ ] Profile save: abort on upload failure, keep old `photoUrl`, reset `isImageChanged` only on success, skip empty-path download, downscale image (~1024 px) before upload; use `<userId>/avatar.png` + `upsert`.
5. [ ] Notifications: schedule once after login, cancel on logout/delete, implement tap → open Profile. Decide whether to replace the reminder with a server-side keep-alive (see COR-12).
6. [ ] Tests for the new flows (splash with slow/failed auth, login sequencing, profile save failure).
- **Done when:** a logged-in user on a slow network still lands on Home; failed avatar upload never wipes the existing avatar.

## Phase 5 — Architecture clean-up (ARC-3, ARC-4, ARC-5, ARC-6, ARC-7, ARC-8, ARC-11)
1. [ ] Create `AppEnvironment`/dependency container at the app root: one `SupabaseClient`, services, key store; inject through `.environment` or initializers. Remove `AuthenticationManager.shared` and all default-value inits.
2. [ ] Split `AuthenticationManager` into `AuthService`, `ProfileRepository`, `AvatarStorage` (protocols + implementations + mocks).
3. [ ] Mark view models `@MainActor`; convert completion-based APIs to `async throws`; remove every `DispatchQueue.main.async`.
4. [ ] Fix view-model ownership (`@StateObject` / injected); stop recreating `SettingsNavigationViewModel` in `redirect`.
5. [ ] Create `LocalNotificationService` once (ARC-8).
6. [ ] Migrate `ObservableObject` → `@Observable` screen by screen (one PR per few screens).
- **Done when:** `grep -R "\.shared\|DispatchQueue" BITBrain/` returns nothing in app code (outside system-API wrappers) and tests no longer need `expectation`s.

## Phase 6 — Typed errors (ARC-6, COR-6)
1. [ ] Define `AppError` (`invalidCredentials`, `emailAlreadyRegistered`, `network`, `unauthorized`, `quotaExceeded`, `invalidAPIKey`, `unknown(underlying:)`), with `LocalizedError` messages.
2. [ ] Services throw; view models map SDK errors → `AppError`.
3. [ ] One alert mechanism: `@Published var error: AppError?` + a shared `.errorAlert($error)` modifier; remove `AlertMessage`/`AlertViewModel` duplication (COR-13).
4. [ ] Replace `print` with `os.Logger` (SEC-6, REL-3).
- **Done when:** wrong password, no network, and duplicate email each show a different, correct message.

## Phase 7 — UI modernisation (UI-1 … UI-8)
1. [ ] `NavigationStack` everywhere with coordinator `path`; delete manual back buttons and nested `NavigationView`s.
2. [ ] Remove `UIScreen.main.bounds`, magic offsets, space-padded labels.
3. [ ] Chat UX: auto-scroll, keyboard dismissal, empty state, remove the `refreshTrigger`/`messages = messages` hacks.
4. [ ] Semantic colors (dark mode) + text styles (Dynamic Type); test at the largest size.
5. [ ] Accessibility labels for all icon buttons.
6. [ ] Remove force unwraps / `fatalError`.
7. [ ] String Catalog; extract strings.
- **Done when:** the app looks correct in dark mode, at AX5 text size, on iPad, and passes a VoiceOver walkthrough.

## Phase 8 — Housekeeping & release (ARC-9, ARC-10, TST-*, REL-*)
1. [ ] Rename mismatched files/types (use Xcode refactor → Rename; one mechanical commit, no logic changes).
2. [ ] Move `AuthNavigationViewModel` to a proper folder; fix typos (`WishKit`, `UIApplication`, `secondary`).
3. [ ] Migrate remaining CocoaPods → SPM, delete `Pods/` if empty.
4. [ ] Migrate tests to Swift Testing; add the missing test targets listed in TST-1; add CI (GitHub Actions).
5. [ ] Review `PrivacyInfo.xcprivacy`, App Store privacy labels, Privacy Policy text (REL-1/2).
6. [ ] Update `requirements.md` (architecture + known-issues sections) to reflect the new state; delete fixed items from this file.
- **Done when:** a clean clone builds with one command, CI is green, and `requirements.md` matches the code.

---

# 3. Quick wins (≤ 30 min each, do any time)

| # | Change | Issue |
|---|---|---|
| 1 | `static var client` → `static let client` | ARC-3 |
| 2 | Call `cancelSupabaseReminder()` on logout | COR-11 |
| 3 | Disable the send button for empty/whitespace text | COR-3 |
| 4 | Delete `HomeViewModel`, unused `HomeView` state/param | ARC-2 |
| 5 | Skip `downloadImage` when `photoUrl` is nil/empty | COR-10 |
| 6 | Show `errorMessage` in `CustomSheetView` | COR-1 |
| 7 | Replace `fatalError`/`!` URLs with `guard let` | UI-8 |
| 8 | `@ObservedObject var vm = …` → `@StateObject` | ARC-4 |
| 9 | Remove `print("back back ...")` and other debug prints | REL-3 |
| 10 | Fix file header comments and typos | ARC-9 |

---

# 4. Tracking table

| ID | Severity | Area | Phase | Status |
|---|---|---|---|---|
| SEC-1 | 🔴 | Hardcoded Supabase config / RLS | 1 | ☐ |
| SEC-2 | 🔴 | OpenAI key in UserDefaults | 1 | ☐ |
| SEC-3 | 🔴 | Two key names, logout doesn't clear | 1 | ☐ |
| SEC-4 | 🔴 | Incomplete account deletion | 2 | ☐ |
| SEC-5 | 🟠 | Avatar path scoping | 1 / 4 | ☐ |
| SEC-6 | 🟠 | Logging / cached user data | 6 | ☐ |
| SEC-7 | 🟡 | Password validation centralisation | 6 | ☐ |
| COR-1 | 🔴 | Fake API key validation | 3 | ☐ |
| COR-2 | 🔴 | No chat history | 3 | ☐ |
| COR-3 | 🔴 | Silent chat errors / no loading | 3 | ☐ |
| COR-4 | 🟠 | Hardcoded/outdated model | 3 | ☐ |
| COR-5 | 🟠 | Splash race | 4 | ☐ |
| COR-6 | 🟠 | Auth errors = logged out | 4 / 6 | ☐ |
| COR-7 | 🟠 | Hardcoded delays | 4 | ☐ |
| COR-8 | 🟠 | Login profile fetch fire-and-forget | 4 | ☐ |
| COR-9 | 🟠 | Half-created account on register | 2 | ☐ |
| COR-10 | 🟠 | Profile save wipes avatar on failure | 4 | ☐ |
| COR-11 | 🟠 | Logout cleanup incomplete | 1 | ☐ |
| COR-12 | 🟠 | Reminder scheduling / keep-alive approach | 4 | ☐ |
| COR-13 | 🟡 | Alert view model not published | 6 | ☐ |
| COR-14 | 🟡 | Duplicate token API in UserDefaultsHelper | 1 | ☐ |
| ARC-1 | 🔴 | Three ChatControllers | 3 | ☐ |
| ARC-2 | 🟠 | Dead code | 3 | ☐ |
| ARC-3 | 🟠 | Singleton / multiple clients | 1 / 5 | ☐ |
| ARC-4 | 🟠 | View-model ownership | 5 | ☐ |
| ARC-5 | 🟠 | Mixed concurrency | 5 | ☐ |
| ARC-6 | 🟠 | Swallowed errors | 6 | ☐ |
| ARC-7 | 🟡 | God-class AuthenticationManager | 5 | ☐ |
| ARC-8 | 🟡 | Notification service per access | 5 | ☐ |
| ARC-9 | 🟡 | Naming leftovers | 8 | ☐ |
| ARC-10 | 🟡 | CocoaPods + SPM | 8 | ☐ |
| ARC-11 | 🟡 | Thin navigation wrappers | 5 | ☐ |
| UI-1 | 🟠 | Deprecated NavigationView | 7 | ☐ |
| UI-2 | 🟠 | UIScreen.main.bounds | 7 | ☐ |
| UI-3 | 🟠 | Chat UX | 7 | ☐ |
| UI-4 | 🟡 | Magic numbers | 7 | ☐ |
| UI-5 | 🟡 | Dark mode / Dynamic Type | 7 | ☐ |
| UI-6 | 🟡 | Localization | 7 | ☐ |
| UI-7 | 🟡 | Accessibility | 7 | ☐ |
| UI-8 | 🟡 | Force unwraps / fatalError | 7 | ☐ |
| TST-1 | 🟠 | Missing tests | 3 / 8 | ☐ |
| TST-2 | 🟠 | Timing-based tests | 5 | ☐ |
| TST-3 | 🟡 | Tests that test the mock | 8 | ☐ |
| TST-4 | 🟡 | Swift Testing migration | 8 | ☐ |
| TST-5 | 🟡 | No CI | 8 | ☐ |
| REL-1 | 🟠 | Privacy manifest / labels | 8 | ☐ |
| REL-2 | 🟡 | OpenAI disclosure | 8 | ☐ |
| REL-3 | 🟡 | Debug logging in release | 6 | ☐ |

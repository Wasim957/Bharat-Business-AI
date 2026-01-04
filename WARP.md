# WARP.md

This file provides guidance to WARP (warp.dev) when working with code in this repository.

## Project Type
- React Native app built with Expo + TypeScript.
- Uses `expo-router` for file-system based routing.
- State management with Zustand, with persistence via AsyncStorage.
- Targets Android and iOS (plus web via Expo), with a simple tab-based UI.

## Commands

All commands assume the working directory is the project root (`bharat-business-ai`).

- Install dependencies (if `node_modules` is missing or outdated):
  - `npm install`

- Start Metro bundler (interactive dev server):
  - `npm start`

- Run on Android (Expo Go / emulator):
  - `npm run android`

- Run on web:
  - `npm run web`

- Run on iOS (requires macOS + Xcode; not available directly on Windows but valid for this project):
  - `npx expo start --ios`

- Basic health check for the Expo project:
  - `npx expo-doctor`

- Reset the project back to a blank Expo Router template (moves or deletes current source, see script for details):
  - `node scripts/reset-project.js`

## High-Level Architecture

### Routing & Screens (`app/`)
- Uses `expo-router` with a root stack and a tab group:
  - `app/_layout.tsx`: defines the root `Stack` navigator with `headerShown: false`.
  - `app/index.tsx`: immediately redirects to the tab group at `/(tabs)`.
  - `app/(tabs)/_layout.tsx`: defines a `Tabs` navigator with five tabs (`index`, `sales`, `udhar`, `customers`, `more`) and shared header / tab-bar styling.
  - `app/(tabs)/index.tsx`: current implementation of the "Dashboard"/home screen (simple placeholder view).
  - `app/auth/login.tsx`: login screen with form UI, validation, and navigation to the tab layout after successful login.
  - `app/modal.tsx`: example modal screen using `expo-router`.

**Routing patterns to follow:**
- New authenticated screens should generally live under the `app/(tabs)/` group (for tabbed content) or as additional stack screens in the root stack if they should not appear in the tab bar.
- Auth-related flows should live under `app/auth/` and use `useAuthStore` for authentication state and `expo-router` for navigation.

### State Management (`store/`)
- Zustand is used for global state with manual AsyncStorage persistence.

- `store/authStore.ts`:
  - Holds `user` and `loading` state.
  - Persists user info to AsyncStorage under key `user`.
  - Public API:
    - `setUser(user | null)`: directly set the current user.
    - `loadUser()`: loads persisted user from AsyncStorage on app startup.
    - `login(phone, password)`: POSTs to `${EXPO_PUBLIC_BACKEND_URL}/api/auth/login` via Axios, persists and sets `user`.
    - `register(...)`: POSTs to `${EXPO_PUBLIC_BACKEND_URL}/api/auth/register`, then persists and sets `user`.
    - `logout()`: clears `user` from AsyncStorage and in-memory state.
  - **Environment dependency:** requires `EXPO_PUBLIC_BACKEND_URL` to be set (e.g. in `app.json` or `.env` via Expo env support) for auth API calls.

- `store/salesStore.ts`:
  - Manages an in-app list of sales records: `{ id, amount, note }`.
  - Persists to AsyncStorage under key `sales-data`.
  - Public API:
    - `loadSales()`: load existing sales on startup.
    - `addSale(amount, note)`: append a sale, persist.
    - `deleteSale(id)`: remove a sale by id, persist.
    - `updateSale(id, amount, note)`: edit a sale, persist.
  - Designed for offline-friendly, local-only storage of sales data.

**State usage patterns:**
- Load persisted state early in app startup using `loadUser()` and `loadSales()` (e.g., in a root layout or splash screen effect).
- Keep all business logic for auth and sales inside the stores; screens should call the store methods rather than talking to AsyncStorage or the network directly.

### API Layer (`service/api.ts`)
- `service/api.ts` centralizes network access for non-auth endpoints:
  - `API_URL`: hard-coded base URL string (`http://10.107.49.90:5000/api`).
  - `apiRequest(endpoint, method, body?)`:
    - Reads `token` from AsyncStorage.
    - Issues a `fetch` to `${API_URL}${endpoint}` with JSON headers and optional `Authorization: Bearer <token>`.
    - Throws a descriptive `Error` if the response is not OK.

**API usage patterns:**
- Prefer using `apiRequest` for non-auth business endpoints so headers, base URL, and error handling remain consistent.
- Keep authentication-specific logic in `authStore` (which currently uses Axios and `EXPO_PUBLIC_BACKEND_URL`); if you consolidate on one HTTP client, update both the store and `api.ts` together.

### Theming and Design System

- `constants/theme.ts`:
  - Defines `Colors.light` and `Colors.dark` palettes used throughout the app.
  - Exports `Fonts` (via `Platform.select`) for platform-aware font families, including a richer mapping for web.

- `hooks/use-color-scheme.ts` and `hooks/use-theme-color.ts`:
  - `use-color-scheme.ts` re-exports React Native's `useColorScheme`.
  - `use-theme-color.ts` provides a helper to derive colors based on current scheme and the `Colors` object.

- `components/themed-text.tsx` and `components/themed-view.tsx`:
  - `ThemedText`: wraps `Text` and applies theme-aware color plus typography variants (`default`, `defaultSemiBold`, `title`, `subtitle`, `link`).
  - `ThemedView`: wraps `View` and applies theme-aware background color.

**Theming patterns:**
- Prefer `ThemedText` and `ThemedView` over raw `Text` and `View` when you want automatic light/dark mode behavior.
- When introducing new components, consider using `useThemeColor` so they respect the central `Colors` object.

## Platform Considerations (Android & iOS)
- The app is written using cross-platform React Native primitives and Expo APIs; no Android- or iOS-only native modules are referenced in the current code.
- `app.json` already contains both Android and iOS configuration sections, and `newArchEnabled: true` is enabled for React Native 0.76.
- For iOS builds and simulators, development must occur on macOS with Xcode installed; on Windows, use Expo Go on a physical iOS device or cloud builds via Expo/EAS.

## When Fixing Errors or Adding Dependencies
- If Metro/TypeScript/lint errors refer to missing packages, install them as dev or runtime dependencies using `npm install` / `npm install --save-dev` in the project root.
- Keep all navigation changes consistent with `expo-router` conventions (file-system based routing) and ensure that new screens have corresponding entries in the tab or stack layout where appropriate.
- When touching persisted state (AsyncStorage), ensure key names remain stable or provide migration logic if you change shapes of stored objects.

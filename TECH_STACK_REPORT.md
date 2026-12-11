# Technology Stack Report

This repository is an **offline-first tailoring shop management application** for Android, iOS, and web. It stores clients, garment orders, lining inventory, prices, bills, and shop settings locally on the device.

## Core application stack

| Technology | Version | Used for |
| --- | --- | --- |
| **Expo** | SDK 58 (`~58.0.21`) | Provides the managed mobile application framework, native modules, asset/configuration handling, local development server, web support, and cloud builds. |
| **React** | 19.3.0 | Builds the application's component-based UI and manages component state. |
| **React Native** | 0.88.1 | Renders the application to native Android/iOS UI components and provides mobile APIs such as `Share`, `Animated`, `Platform`, text inputs, lists, alerts, and stylesheets. |
| **TypeScript** | 6.0.3 | Provides static types across screens, components, domain logic, repositories, and test code. The project uses the Expo TypeScript base configuration with strict mode enabled. |
| **Expo Router** | 58.x | Implements file-based navigation. Files in `src/app` are routes; `src/app/_layout.tsx` provides the root stack and `src/app/(tabs)/_layout.tsx` defines the bottom tab navigator. It also supplies route parameters and focus hooks. |

## UI and user experience

| Technology | Version | Used for |
| --- | --- | --- |
| **React Native core APIs** | Via React Native 0.88.1 | Core layouts, `FlatList`, `TextInput`, `Pressable`, `Modal`, animations, keyboard handling, sharing, alerts, and cross-platform styling. |
| **Expo Linear Gradient** | 58.x | Creates the app's gradient backgrounds and visual theme. Used by `Screen`. |
| **Expo Blur** | 58.x | Implements the frosted-glass `GlassCard` UI. |
| **Expo Status Bar** | 58.x | Controls status-bar appearance. |
| **Expo Vector Icons** | 15.x | Supplies Ionicons used in tab navigation, action menus, dashboard tiles, and order/inventory controls. |
| **React Native Safe Area Context** | 5.10.x | Keeps content clear of device notches, status bars, home indicators, and system navigation areas. |
| **React Native Screens** | 4.30.x | Supplies native screen/container support used by the Expo Router and React Navigation stack underneath the app. |
| **Custom TypeScript theme** | Repository code | `src/theme.ts` centralizes colors, spacing, and shape values. `src/components/Screen.tsx`, `GlassCard.tsx`, `StarField.tsx`, and other components implement the visual design. |

## Navigation, routing, and state

The app uses the native React hooks API (`useState`, `useEffect`, `useCallback`, `useMemo`, `useRef`) and React Context for state:

- **Expo Router** owns navigation and route state.
- **Expo Router `useFocusEffect`** reloads data when a screen becomes active.
- **React Context** (`DatabaseProvider`) supplies the open SQLite database to screens and repositories.
- **Local component state** manages forms, selected tabs, menus, filters, and transient UI state.
- There is no separate remote API client or global state library such as Redux.

## Local data and persistence

| Technology | Version | Used for |
| --- | --- | --- |
| **Expo SQLite** | 58.x | Primary local database. Stores clients, orders, bills, settings, lining exports, and related inventory state in SQLite tables. |
| **SQLCipher** | Enabled through Expo SQLite | Encrypts the local SQLite database with `useSQLCipher: true`. The app refuses to continue with an unencrypted database in release builds when SQLCipher is unavailable. |
| **Expo Secure Store** | 58.x | Stores the random 256-bit database key in Android Keystore or iOS Keychain. It is not intended to hold application data directly. |
| **Expo Crypto** | 58.x | Generates cryptographically random bytes for creating the database key. |

The database layer is implemented in `src/data`:

- `database.ts` opens the encrypted database and creates or retrieves the key.
- `schema.ts` contains additive migrations and SQLite schema definitions.
- Repository modules (`clientsRepo.ts`, `ordersRepo.ts`, `billingRepo.ts`, `liningRepo.ts`, and `settingsRepo.ts`) isolate SQL access.
- `mappers.ts` converts SQLite rows into typed application objects.
- `DatabaseProvider.tsx` initializes the database and makes it available through React Context.
- Parameterized queries and foreign-key constraints are used for data access.

## Internationalization

| Technology | Version | Used for |
| --- | --- | --- |
| **i18next** | 26.5.x | Translation resource loading, language switching, fallback behavior, and bill text formatting helpers. |
| **react-i18next** | 17.1.x | React integration through `useTranslation` and `initReactI18next`. |
| **Expo Localization** | 58.x | Detects the device locale and selects Tamil or English on first launch. |

Translations are defined in `src/i18n/en.ts` and `src/i18n/ta.ts`. The selected language is persisted in SQLite and can be changed from the Profile screen.

## Domain and application logic

The project keeps I/O separate from core logic:

- `src/domain/billing.ts` calculates bill lines and totals, suggests bill counts from orders, formats bill text, and groups inventory exports.
- `src/domain/validation.ts` validates user input.
- `src/domain/date.ts` handles date formatting and date values.
- `src/domain/profile.ts` handles profile-related behavior.
- `src/domain/types.ts` defines typed garment, client, order, bill, inventory, profile, and filter models.

This separation allows unit tests to cover validation, billing, dates, internationalization-related behavior, and repository SQL behavior without a full native UI.

## Testing and code quality

| Technology | Version | Used for |
| --- | --- | --- |
| **Jest** | 30.5.x | Runs the unit test suite and coverage collection. |
| **jest-expo** | 58.x | Jest preset that adapts the test environment to the Expo/React Native stack. |
| **@react-native/jest-preset** | 0.88.x | React Native-specific Jest configuration support. |
| **@types/jest** | 30.x | Provides Jest TypeScript definitions. |
| **@types/react** | 19.3.x | Provides React 19 TypeScript definitions. |
| **ESLint** | 9.x | JavaScript/TypeScript linting. |
| **eslint-config-expo** | 58.x | Expo and React Native-specific ESLint rules/configuration. |
| **TypeScript compiler** | 6.0.x | Performs strict static type checking with `tsc --noEmit`. |

Test files are in `__tests__/` and cover:

- Billing calculations and bill text
- SQLite repository SQL behavior and row mappings
- Date logic
- Internationalization resources
- Input validation

## Build and deployment

| Technology | Used for |
| --- | --- |
| **npm** | Installs dependencies and runs project scripts. The repository includes `package-lock.json` to reproduce the dependency graph. |
| **Expo CLI** | Starts development servers and Metro, runs Android/iOS/web development builds, and runs Expo lint. |
| **EAS CLI** | Cloud builds and future OTA workflow support. |
| **EAS Build** | Builds Android APK or Android App Bundle artifacts. `eas.json` defines `preview` and `production` build profiles. |
| **Android and iOS configuration** | `app.json` configures app identity, bundle/package IDs, icons, splash assets, orientation, dark UI style, plugins, and web favicon. Native projects are generated and therefore ignored from source control. |

## Supporting declared dependencies

These dependencies are declared in `package.json` but are not all actively imported in the current source:

- **Expo Constants** – available for app/configuration metadata, though no active source import was found.
- **Expo Linking** – available for deep links or external URLs; routing currently uses Expo Router rather than direct linking code.

## Data-flow summary

1. **Expo Router** opens a screen and loads route parameters.
2. **React Native components** collect and display user input.
3. **Domain modules** validate input and calculate totals or formatted text.
4. **Repository modules** translate application operations into parameterized SQLite queries.
5. **Expo SQLite + SQLCipher** persist the encrypted data locally.
6. **Expo Secure Store** protects the SQLCipher key.
7. **React Native `Share`** sends bills or inventory text to external apps.
8. **i18next/react-i18next** provide English and Tamil labels.

## Architectural characteristics

- **Offline-first:** no backend server is required.
- **Device-local:** application data remains on the mobile device.
- **Encrypted persistence:** SQLCipher and Secure Store protect the database.
- **Cross-platform:** one React Native/Expo codebase targets Android, iOS, and web.
- **Repository pattern:** UI code depends on typed repository functions rather than embedded SQL.
- **Strict TypeScript:** catches many model and API mismatches at compile time.
- **Migration-based schema evolution:** additive migrations are tracked with SQLite `PRAGMA user_version`.
- **Unit-tested domain/data logic:** billing, validation, date, i18n, mapping, and repository behavior are testable independently of native UI.

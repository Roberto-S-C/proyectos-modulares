# Proyectos Modulares — mobile app

<p align="center">
  <img src="src/assets/images/android-icon-logo-foreground.png" alt="Proyectos Modulares CUCEI" width="200">
</p>

English | [Español](README.es.md)

A React Native (Expo) app for managing the modular projects of the Universidad de Guadalajara (CUCEI). Students create and track their projects, evaluators grade them against configurable modules, and admins manage accounts, modules, files, the calendar and evaluations. Sign-in goes through AWS Cognito with Google, and each role gets its own navigation.

The app talks to the [`proyectos-modulares-api`](https://github.com/Roberto-S-C/proyectos-modulares-api) backend. The API server, the database and the AWS resources (Cognito, Lambdas, S3, CloudFront, ECS) are documented in the [API README](https://github.com/Roberto-S-C/proyectos-modulares-api), including the [architecture overview](https://github.com/Roberto-S-C/proyectos-modulares-api#1-overview).

1. [Installation and configuration](#1-installation-and-configuration)
2. [App architecture](#2-app-architecture)
3. [Learn more](#3-learn-more)

> **Secrets.** No real credentials appear in this document. Every value written as `<LIKE_THIS>` is a placeholder you replace with your own. Never commit `.env` or `google-services.json`. They are gitignored on purpose.

## Tech stack

- [Expo](https://expo.dev) SDK 54 / React Native 0.81 (New Architecture), React 19
- [Expo Router](https://docs.expo.dev/router/introduction) 6 (file-based routing, typed routes)
- TypeScript (strict mode)
- AWS Cognito: OAuth2 + PKCE via `expo-auth-session`, tokens stored in `expo-secure-store`
- Axios for API calls
- React Context for auth state
- `react-hook-form` for forms and validation
- `expo-notifications` for push notifications (Expo Push API + Firebase Cloud Messaging)

## System architecture

![Architecture](documentation/architecture.en.svg)

The mobile app signs users in through Cognito (with Google), calls the API on ECS, uploads files to S3 with presigned URLs and downloads them through CloudFront. Each part is documented in the [API README](https://github.com/Roberto-S-C/proyectos-modulares-api#1-overview).

---

## 1. Installation and configuration

### 1.1 Prerequisites

| Tool | Version | Used for |
|---|---|---|
| Node.js | **v22.16.0** | Running Expo and installing dependencies |
| npm | Bundled with Node 22 | Dependencies |
| Expo CLI | **6.3.12** (`npx expo`) | Running and building the app |
| EAS CLI | ≥ 16.32.0 (from `eas.json`) | Cloud builds and credentials |
| Android Studio / Xcode | Latest stable | Local native builds and emulators (Xcode only on macOS) |
| Running API | — | A deployed or local instance of the [API](https://github.com/Roberto-S-C/proyectos-modulares-api), with its Cognito user pool |

Commands are written for **Windows PowerShell**. A bash equivalent is given where it differs.

### 1.2 Install Node.js v22.16.0

```powershell
node -v   # v22.16.0
npm -v
```

### 1.3 Install Expo (CLI 6.3.12)

The Expo CLI ships inside the project's `expo` package, so you don't need a global install. Run it with `npx`:

```powershell
npx expo --version   # should print 6.3.12 once dependencies are installed
```

Install the **EAS CLI**, which handles builds, credentials and the Expo account, then connect it to the Expo account that owns the project:

```powershell
npm install -g eas-cli          # EAS CLI >= 16.32.0 (required by eas.json)

eas login                       # sign in with the Expo account that owns the project
eas whoami                      # check which account is signed in
eas project:info                # check that the folder is linked to the EAS project in app.json

# Only when linking the app to a different / new EAS project:
eas init --id <EAS_PROJECT_ID>  # or plain `eas init` to create one; writes expo.extra.eas.projectId in app.json
```

Other Expo / EAS commands used in this manual:

| Command | Purpose | Section |
|---|---|---|
| `npx expo start` | Start Metro for the installed development build | 1.8 |
| `npx expo run:android` / `npx expo run:ios` | Compile and install a local development build | 1.8 |
| `npx expo install --fix` | Align dependency versions with the Expo SDK | 1.4 |
| `npx expo prebuild --clean` | Regenerate the native `android/` / `ios/` folders after changing `app.json` | 1.9 |
| `eas build -p android --profile <profile>` | Cloud build (`development`, `preview`, `production`) | 1.8 |
| `eas submit -p android\|ios --profile production` | Upload a store build | 1.8 |
| `eas credentials` | Manage signing keys, the FCM V1 key and the APNs key | 1.6 |

### 1.4 Install the package.json libraries

```powershell
cd <path>\proyectos-modulares
npm install
```

- Use `npm install`, not `npm ci`, unless `package-lock.json` is in sync. If Expo reports version mismatches, fix them with `npx expo install --fix`.
- The app uses native modules (`react-native-pdf`, `react-native-blob-util`, `react-native-zip-archive`, `react-native-date-picker`, `expo-dev-client`), so it **does not run in Expo Go**. It needs a development build (see 1.8).

### 1.5 Environment variables (`.env`)

Create a `.env` file in the project root. Every variable starts with `EXPO_PUBLIC_`, so it's embedded in the app bundle. Don't put secrets here.

```dotenv
EXPO_PUBLIC_AWS_REGION=<AWS_REGION>                              # us-east-1
EXPO_PUBLIC_COGNITO_USER_POOL_ID=<USER_POOL_ID>                  # e.g. us-east-1_XXXXXXXXX
EXPO_PUBLIC_COGNITO_CLIENT_ID=<APP_CLIENT_ID>
EXPO_PUBLIC_AUTHORIZATION_ENDPOINT=https://<COGNITO_DOMAIN>/oauth2/authorize
EXPO_PUBLIC_TOKEN_ENDPOINT=https://<COGNITO_DOMAIN>/oauth2/token
EXPO_PUBLIC_CDN_DOMAIN=<CLOUDFRONT_DOMAIN>                       # e.g. dxxxxxxxxxxxx.cloudfront.net
EXPO_PUBLIC_API_URL=https://<API_DOMAIN>                         # ALB / API domain
```

- The sign-out and revoke URLs are derived from the authorize and token endpoints, so the Cognito domain must be the same for both.
- `.easignore` mirrors `.gitignore` but **does not exclude `.env`**, so EAS cloud builds receive these values.
- For local development against a backend on your PC, set `EXPO_PUBLIC_API_URL=http://<YOUR_LAN_IP>:8080`. Cleartext HTTP is allowed on Android (`usesCleartextTraffic`).

### 1.6 Firebase notifications

Push notifications go **backend → Expo Push API → FCM → device**. Android needs Firebase Cloud Messaging (FCM). On iOS, EAS manages the APNs key.

1. **Create the Firebase project.** In the Firebase console (https://console.firebase.google.com), go to *Add project*. Google Analytics is optional.
2. **Register the Android app.**
   - Go to *Project settings → General → Add app → Android*.
   - Set the package name to **`com.cucei.proyectosmodulares`** (it must match `android.package` in `app.json`).
   - Download **`google-services.json`** and put it in the frontend project root. `app.json` references it as `"googleServicesFile": "./google-services.json"`. It's gitignored.
3. **Upload the FCM V1 credentials to EAS.**
   - Firebase console → *Project settings → Service accounts → Generate new private key*. This downloads a JSON key, which is a secret, so keep it out of the repo.
   - Upload the key to EAS:
     ```powershell
     eas credentials
     # Android → production (or the profile you build) → Google Service Account
     #   → "Manage your Google Service Account Key for Push Notifications (FCM V1)" → upload the JSON
     ```
4. **iOS (optional).** Run `eas credentials` → iOS → *Push Notifications* and let EAS create or upload an APNs key.

The app registers its Expo push token with the backend after sign-in (`PUT /accounts/me/push-token`) and removes it on sign-out (`DELETE /accounts/me/push-token`). Push notifications only work on **physical devices**, not emulators without Google Play services.

### 1.7 Google OAuth

The *Iniciar Sesión con Google* button opens the **Cognito Hosted UI**. Cognito federates with Google, so the app never talks to Google directly. Set it up in this order. Cognito itself is covered in [API README §3.4](https://github.com/Roberto-S-C/proyectos-modulares-api#34-cognito).

1. **Google Cloud project.** In https://console.cloud.google.com, create or select a project.
2. **OAuth consent screen.** Go to *APIs & Services → OAuth consent screen*.
   - User type: *External*.
   - Scopes: `openid`, `.../auth/userinfo.email`, `.../auth/userinfo.profile`.
   - Authorized domain: `amazoncognito.com` (or your custom Cognito domain).
   - Publish the app.
3. **OAuth client.** Go to *APIs & Services → Credentials → Create credentials → OAuth client ID*.
   - Application type: **Web application**.
   - Authorized JavaScript origins: `https://<COGNITO_DOMAIN>`.
   - Authorized redirect URIs: `https://<COGNITO_DOMAIN>/oauth2/idpresponse`.
   - Copy the **Client ID** and **Client secret** into the Cognito Google identity provider ([API README §3.4](https://github.com/Roberto-S-C/proyectos-modulares-api#34-cognito), step 4).
4. **App redirect URIs.** Both are fixed in the code and must be registered in the Cognito app client:
   - Callback URL: `proyectosmodulares://login`
   - Sign-out URL: `proyectosmodulares://logout`

   They come from `"scheme": "proyectosmodulares"` in `app.json`.

### 1.8 Run and build the app

```powershell
# Compile and install a development build on a connected device or emulator
npx expo run:android
npx expo run:ios # (macOS only)
```

Requirements for a local Android build (`npx expo run:android`):
- **Android Studio** with the Android SDK, platform-tools (`adb`) and an emulator image.
- A physical device needs *USB debugging* turned on, and must be on the same Wi-Fi as the PC for Metro.

Reaching a backend running on your PC:
- Set `EXPO_PUBLIC_API_URL=http://<YOUR_LAN_IP>:8080` (1.5) and restart Metro with `npx expo start --clear`, because `.env` values are inlined at bundle time.
- Allow inbound TCP 8080 in Windows Defender Firewall. Over USB you can use `adb reverse tcp:8080 tcp:8080` with `http://localhost:8080` instead.

Cloud builds with EAS. The profiles are defined in `eas.json`:

| Profile | Output | Command |
|---|---|---|
| `development` | Dev client, internal distribution | `eas build -p android --profile development` |
| `preview` | Installable **APK**, internal distribution | `eas build -p android --profile preview` |
| `production` | Store build (AAB / IPA), auto-incremented version | `eas build -p android --profile production` |

Submit to the stores with `eas submit -p android|ios --profile production`.

### 1.9 `app.json` configuration

`app.json` holds the app's identity and native configuration. Most of its values are tied to an external service, so **changing one means changing that service too**. The critical fields:

**Identity**

| Field | Value | Why it matters |
|---|---|---|
| `expo.name` | `Proyectos Modulares CUCEI` | Name shown under the app icon |
| `expo.slug` | `proyectos-modulares` | Must match the slug of the EAS project on expo.dev. A mismatch makes `eas build` fail |
| `expo.version` | `1.0.0` | User-facing version. Build numbers are managed by EAS (`appVersionSource: "remote"` and `autoIncrement` in `eas.json`), so don't add `versionCode` / `buildNumber` here |
| `expo.android.package` | `com.cucei.proyectosmodulares` | Must match the Android app registered in **Firebase** (1.6). It can't change once the app is on Google Play |
| `expo.ios.bundleIdentifier` | `com.cucei.proyectosmodulares` | Same as above for iOS / App Store and the APNs key |
| `expo.extra.eas.projectId` | EAS project id | Links the folder to the EAS project. It's also passed to `getExpoPushTokenAsync` (`src/services/notificationService.ts`), so **push tokens belong to this project**. Changing it invalidates every registered token, and the FCM/APNs credentials must be set up again in the new project |

**Authentication**

| Field | Value | Why it matters |
|---|---|---|
| `expo.scheme` | `proyectosmodulares` | Deep-link scheme. It builds the OAuth redirect URIs `proyectosmodulares://login` and `proyectosmodulares://logout`, which must be registered in the Cognito app client ([API README §3.4](https://github.com/Roberto-S-C/proyectos-modulares-api#34-cognito)). If you rename it, update Cognito too, along with `REDIRECT_URI` / `LOGOUT_REDIRECT_URI` in `src/services/authService.ts` |

**Android**

| Field | Value | Why it matters |
|---|---|---|
| `expo.android.googleServicesFile` | `./google-services.json` | Firebase config for FCM (1.6). The file is gitignored but **not** in `.easignore`, so it must exist locally for both local and EAS builds. Without it, Android push notifications don't work |
| `expo.android.usesCleartextTraffic` | `true` | Allows plain `http://` so the app can reach a local backend (1.5). Also set through the `expo-build-properties` plugin. Consider turning it off for production builds once the API is HTTPS-only |
| `expo.android.permissions` | `READ_EXTERNAL_STORAGE`, `WRITE_EXTERNAL_STORAGE`, `INTERNET` | Needed to upload, download and share project files |
| `expo.android.edgeToEdgeEnabled` | `true` | Layout relies on `react-native-safe-area-context` insets |

**Plugins.** Each one changes the generated native project:

| Plugin | Critical options |
|---|---|
| `expo-router` | File-based routing (`src/app`). `experiments.typedRoutes` generates typed routes |
| `expo-splash-screen` | Splash image `./src/assets/images/splash-logo.png`, background `#e2b520` (light and dark) |
| `expo-secure-store` | Stores the Cognito tokens on the device |
| `react-native-zip-archive` | Native module for zipping and unzipping files |
| `expo-video` | `supportsBackgroundPlayback: true`, `supportsPictureInPicture: false` |
| `expo-build-properties` | `android.usesCleartextTraffic: true`; **`ios.deploymentTarget: "15.5"`** (minimum iOS version) |
| `expo-image-picker` | `photosPermission` text; `microphonePermission: false` |
| `expo-file-system` | `supportsOpeningDocumentsInPlace` and `enableFileSharing` (iOS Files app access) |
| `expo-document-picker` | Picking files to upload |
| `expo-notifications` | Notification `icon` `./src/assets/images/logo.png` (white-on-transparent on Android), `color: "#003566"`, **`defaultChannel: "default"`**. The Android channel the notifications are delivered to |

**Other settings**

| Field | Value | Why it matters |
|---|---|---|
| `expo.newArchEnabled` | `true` | React Native New Architecture. Every native library must support it |
| `expo.experiments.reactCompiler` | `true` | React Compiler on: avoid manual memoization patterns it doesn't support |
| `expo.orientation` | `portrait` | Screens are designed for portrait only |

**After editing `app.json`:**
- `android/` and `ios/` are generated (Continuous Native Generation) and gitignored, so never edit them by hand.
- After changing any native field or plugin, regenerate the native folders and reinstall the development build. A Metro reload isn't enough:
  ```powershell
  npx expo prebuild --clean
  npx expo run:android
  ```
- EAS cloud builds regenerate the native folders on every build. Just run `eas build` again.

### 1.10 Troubleshooting

| Symptom | Likely cause |
|---|---|
| Push notifications never arrive (Android) | `google-services.json` missing from the build, or the FCM V1 key not uploaded to EAS; testing on an emulator; `EXPO_ACCESS_TOKEN` required but missing |
| Google button shows `redirect_mismatch` | Callback `proyectosmodulares://login` not in the app client, or Google's redirect URI isn't `https://<COGNITO_DOMAIN>/oauth2/idpresponse` |

For server-side problems (401/403 responses, accounts not created, file validation), see the [API README troubleshooting](https://github.com/Roberto-S-C/proyectos-modulares-api#42-troubleshooting).

---

## 2. App architecture

### 2.1 Roles

Each account has a single role, read from the `role` claim of the Cognito ID token (added by the API's `getUserRole` Lambda). The role decides the home screen and the visible tabs:

| Role | Home screen | Tabs |
|---|---|---|
| `ADMIN` | `AdminHomeScreen` | Inicio, Proyectos, Notificaciones, Cuentas, Opciones |
| `EVALUADOR` | `EvaluatorHomeScreen` | Inicio, Asesor, Proyectos, Notificaciones, Opciones |
| `ALUMNO` | `StudentHomeScreen` | Inicio, Proyectos, Notificaciones, Opciones |
| `USUARIO` | `UserHomeScreen` | Inicio, Proyectos, Notificaciones, Opciones |

The role → tab mapping lives in `src/types/tabLayout.type.ts`. Tabs outside a role's list are hidden (`href: null`) in `src/app/(app)/(tabs)/_layout.tsx`. Admin-only screens (modules, files, calendar, evaluations) are under `src/app/(app)/admin/` and are opened from the admin home screen.

### 2.2 Project structure

```
src/
  app/                           # Expo Router file-based routes
    _layout.tsx                  # Root: AuthProvider + auth guards
    login.tsx, logout.tsx, splash.tsx
    (app)/
      _layout.tsx                # Authenticated shell
      (tabs)/
        index.tsx                # Role-based home
        projects/                # List, create, and [id]/ (description, files, members, modules)
        advisor/                 # Evaluator: projects they advise
        accounts/                # Admin: manage accounts
        notifications/
        options/                 # Profile, contact
      admin/                     # Admin: modules, files, calendar, evaluations
  components/                    # Custom UI, grouped by feature (Account/, Module/, Project/, ...) plus shared components
  screens/                       # Role-specific screens: home/, AccountDetails/, notifications/
  services/                      # Axios wrappers per resource (auth, account, project, module, evaluation, file,
                                 #   notification, presentationSemester, s3)
  contexts/AuthContext.tsx       # Holds { tokens, user: { id, role } }
  api/client.ts                  # Axios instance: bearer token + refresh-token interceptor
  types/                         # Shared TypeScript types
  utils/                         # Semester, project and module helpers
  constants/Colors.js            # Brand colors
```

### 2.3 Authentication flow

OAuth2 + PKCE against AWS Cognito, implemented in `src/services/authService.ts`:

1. `useGetAuthCode()` opens the Cognito Hosted UI in the browser via `expo-auth-session`. The user signs in with Google.
2. The returned authorization code and PKCE verifier are exchanged for tokens at the Cognito token endpoint.
3. The access, ID and refresh tokens are stored encrypted with `expo-secure-store`.
4. `initAuthState()` decodes the ID token to fill `user.id` (`sub`) and `user.role` (`role` claim).
5. `AuthContext` exposes `{ tokens, user }` and `isAuthenticated` to the rest of the app.
6. `src/api/client.ts` sends the **access token** on every request. On a `401` it exchanges the refresh token for new tokens, updates `AuthContext` and retries the request.
7. Signing out revokes the refresh token, removes the device's push token from the API, and ends the Cognito session (`proyectosmodulares://logout`).

### 2.4 Design system

There's no third-party UI kit: all components are custom, under `src/components/`. Brand colors are defined in `src/constants/Colors.js`:

- Primary: `#003566` (dark blue)
- Secondary: `#e2b520` (gold)
- Selected tab: `#FFC300`

### 2.5 TypeScript and linting

Strict mode is enabled. The `@/*` path alias maps to the repo root, and Expo Router's typed routes are enabled (`experiments.typedRoutes` in `app.json`).

```powershell
npm run lint        # ESLint via `expo lint`
npx tsc --noEmit    # type check
```

There is no test runner configured yet (`src/test/` is empty).

---

## 3. Learn more

- [API README](https://github.com/Roberto-S-C/proyectos-modulares-api): server, database and AWS resources
- [Expo documentation](https://docs.expo.dev/)
- [Expo Router](https://docs.expo.dev/router/introduction)
- [EAS Build](https://docs.expo.dev/build/introduction/)

# Proyectos Modulares — aplicación móvil

<p align="center">
  <img src="src/assets/images/android-icon-logo-foreground.png" alt="Proyectos Modulares CUCEI" width="200">
</p>

[English](README.md) | Español

Aplicación de React Native (Expo) para administrar los proyectos modulares de la Universidad de Guadalajara (CUCEI). Los alumnos crean y dan seguimiento a sus proyectos, los evaluadores los califican con módulos configurables, y los administradores gestionan las cuentas, los módulos, los archivos, el calendario y las evaluaciones. El inicio de sesión se hace con AWS Cognito y Google, y cada rol tiene su propia navegación.

La app se comunica con el backend [`proyectos-modulares-api`](https://github.com/Roberto-S-C/proyectos-modulares-api/blob/main/README.es.md). El servidor de la API, la base de datos y los recursos de AWS (Cognito, Lambdas, S3, CloudFront, ECS) están documentados en el [README de la API](https://github.com/Roberto-S-C/proyectos-modulares-api/blob/main/README.es.md), incluida la [descripción general de la arquitectura](https://github.com/Roberto-S-C/proyectos-modulares-api/blob/main/README.es.md#1-descripción-general).

1. [Instalación y configuración](#1-instalación-y-configuración)
2. [Arquitectura de la app](#2-arquitectura-de-la-app)
3. [Más información](#3-más-información)

> **Secretos.** En este documento no aparece ninguna credencial real. Cada valor escrito como `<LIKE_THIS>` es un marcador que debes reemplazar con tu propio valor. Nunca hagas commit de `.env` ni de `google-services.json`. Están en el `.gitignore` a propósito.

## Stack tecnológico

- [Expo](https://expo.dev) SDK 54 / React Native 0.81 (New Architecture), React 19
- [Expo Router](https://docs.expo.dev/router/introduction) 6 (enrutamiento basado en archivos, rutas tipadas)
- TypeScript (modo estricto)
- AWS Cognito: OAuth2 + PKCE con `expo-auth-session`, tokens guardados en `expo-secure-store`
- Axios para las llamadas a la API
- React Context para el estado de autenticación
- `react-hook-form` para formularios y validaciones
- `expo-notifications` para las notificaciones push (Expo Push API + Firebase Cloud Messaging)

## Arquitectura del sistema

![Arquitectura](documentation/architecture.es.png)

La aplicación móvil inicia la sesión de los usuarios con Cognito (y Google), llama a la API en ECS, sube los archivos a S3 con presigned URLs y los descarga mediante CloudFront. Cada parte está documentada en el [README de la API](https://github.com/Roberto-S-C/proyectos-modulares-api/blob/main/README.es.md#1-descripción-general).

---

## 1. Instalación y configuración

### 1.1 Requisitos previos

| Herramienta | Versión | Uso |
|---|---|---|
| Node.js | **v22.16.0** | Ejecutar Expo e instalar las dependencias |
| npm | Incluido con Node 22 | Dependencias |
| Expo CLI | **6.3.12** (`npx expo`) | Ejecutar y compilar la app |
| EAS CLI | ≥ 16.32.0 (según `eas.json`) | Compilaciones en la nube y credenciales |
| Android Studio / Xcode | Última versión estable | Compilaciones nativas locales y emuladores (Xcode solo en macOS) |
| API en ejecución | — | Una instancia desplegada o local de la [API](https://github.com/Roberto-S-C/proyectos-modulares-api/blob/main/README.es.md), con su user pool de Cognito |

Los comandos están escritos para **Windows PowerShell**. Cuando cambian, se incluye su equivalente en bash.

### 1.2 Instalar Node.js v22.16.0

```powershell
node -v   # v22.16.0
npm -v
```

### 1.3 Instalar Expo (CLI 6.3.12)

La Expo CLI viene incluida en el paquete `expo` del proyecto, así que no necesitas instalarla de forma global. Ejecútala con `npx`:

```powershell
npx expo --version   # debe mostrar 6.3.12 una vez instaladas las dependencias
```

Instala la **EAS CLI**, que se encarga de las compilaciones, las credenciales y la cuenta de Expo, y conéctala con la cuenta de Expo dueña del proyecto:

```powershell
npm install -g eas-cli          # EAS CLI >= 16.32.0 (requerida por eas.json)

eas login                       # inicia sesión con la cuenta de Expo dueña del proyecto
eas whoami                      # muestra con qué cuenta iniciaste sesión
eas project:info                # verifica que la carpeta esté vinculada al proyecto de EAS de app.json

# Solo para vincular la app con un proyecto de EAS distinto o nuevo:
eas init --id <EAS_PROJECT_ID>  # o solo `eas init` para crear uno; escribe expo.extra.eas.projectId en app.json
```

Otros comandos de Expo / EAS que se usan en este manual:

| Comando | Propósito | Sección |
|---|---|---|
| `npx expo start` | Inicia Metro para la development build instalada | 1.8 |
| `npx expo run:android` / `npx expo run:ios` | Compila e instala una development build local | 1.8 |
| `npx expo install --fix` | Alinea las versiones de las dependencias con el Expo SDK | 1.4 |
| `npx expo prebuild --clean` | Regenera las carpetas nativas `android/` / `ios/` después de cambiar `app.json` | 1.9 |
| `eas build -p android --profile <profile>` | Compilación en la nube (`development`, `preview`, `production`) | 1.8 |
| `eas submit -p android\|ios --profile production` | Sube una compilación a la tienda | 1.8 |
| `eas credentials` | Administra las llaves de firma, la llave FCM V1 y la llave APNs | 1.6 |

### 1.4 Instalar las librerías de package.json

```powershell
cd <path>\proyectos-modulares
npm install
```

- Usa `npm install`, no `npm ci`, a menos que `package-lock.json` esté sincronizado. Si Expo reporta versiones incompatibles, corrígelas con `npx expo install --fix`.
- La app usa módulos nativos (`react-native-pdf`, `react-native-blob-util`, `react-native-zip-archive`, `react-native-date-picker`, `expo-dev-client`), así que **no funciona en Expo Go**. Necesita una development build (ver 1.8).

### 1.5 Variables de entorno (`.env`)

Crea un archivo `.env` en la raíz del proyecto. Todas las variables empiezan con `EXPO_PUBLIC_`, por lo que se incluyen dentro del bundle de la app. No pongas secretos aquí.

```dotenv
EXPO_PUBLIC_AWS_REGION=<AWS_REGION>                              # us-east-1
EXPO_PUBLIC_COGNITO_USER_POOL_ID=<USER_POOL_ID>                  # p. ej. us-east-1_XXXXXXXXX
EXPO_PUBLIC_COGNITO_CLIENT_ID=<APP_CLIENT_ID>
EXPO_PUBLIC_AUTHORIZATION_ENDPOINT=https://<COGNITO_DOMAIN>/oauth2/authorize
EXPO_PUBLIC_TOKEN_ENDPOINT=https://<COGNITO_DOMAIN>/oauth2/token
EXPO_PUBLIC_CDN_DOMAIN=<CLOUDFRONT_DOMAIN>                       # p. ej. dxxxxxxxxxxxx.cloudfront.net
EXPO_PUBLIC_API_URL=https://<API_DOMAIN>                         # dominio del ALB / de la API
```

- Las URLs de cierre de sesión y de revocación se derivan de los endpoints de autorización y de token, así que ambos deben usar el mismo dominio de Cognito.
- `.easignore` es una copia de `.gitignore`, pero **no excluye `.env`**, por lo que las compilaciones de EAS en la nube reciben estos valores.
- Para desarrollo local con un backend en tu PC, usa `EXPO_PUBLIC_API_URL=http://<YOUR_LAN_IP>:8080`. Android permite tráfico HTTP sin cifrar (`usesCleartextTraffic`).

### 1.6 Notificaciones con Firebase

Las notificaciones push siguen el camino **backend → Expo Push API → FCM → dispositivo**. Android necesita Firebase Cloud Messaging (FCM). En iOS, EAS administra la llave APNs.

1. **Crear el proyecto de Firebase.** En la consola de Firebase (https://console.firebase.google.com), entra a *Add project*. Google Analytics es opcional.
2. **Registrar la app de Android.**
   - Ve a *Project settings → General → Add app → Android*.
   - Usa como nombre de paquete **`com.cucei.proyectosmodulares`** (debe coincidir con `android.package` de `app.json`).
   - Descarga **`google-services.json`** y colócalo en la raíz del proyecto del frontend. `app.json` lo referencia como `"googleServicesFile": "./google-services.json"`. Está en el `.gitignore`.
3. **Subir las credenciales FCM V1 a EAS.**
   - Consola de Firebase → *Project settings → Service accounts → Generate new private key*. Esto descarga una llave JSON, que es un secreto, así que mantenla fuera del repositorio.
   - Sube la llave a EAS:
     ```powershell
     eas credentials
     # Android → production (o el perfil que compiles) → Google Service Account
     #   → "Manage your Google Service Account Key for Push Notifications (FCM V1)" → sube el JSON
     ```
4. **iOS (opcional).** Ejecuta `eas credentials` → iOS → *Push Notifications* y deja que EAS cree o suba una llave APNs.

La app registra su push token de Expo en el backend después de iniciar sesión (`PUT /accounts/me/push-token`) y lo elimina al cerrar sesión (`DELETE /accounts/me/push-token`). Las notificaciones push solo funcionan en **dispositivos físicos**, no en emuladores sin Google Play services.

### 1.7 Google OAuth

El botón *Iniciar Sesión con Google* abre la **Cognito Hosted UI**. Cognito se federa con Google, así que la app nunca se comunica directamente con Google. Configúralo en este orden. Cognito se explica en [README de la API §3.4](https://github.com/Roberto-S-C/proyectos-modulares-api/blob/main/README.es.md#34-cognito).

1. **Proyecto de Google Cloud.** En https://console.cloud.google.com, crea o selecciona un proyecto.
2. **Pantalla de consentimiento de OAuth.** Ve a *APIs & Services → OAuth consent screen*.
   - Tipo de usuario: *External*.
   - Scopes: `openid`, `.../auth/userinfo.email`, `.../auth/userinfo.profile`.
   - Dominio autorizado: `amazoncognito.com` (o tu dominio personalizado de Cognito).
   - Publica la app.
3. **Cliente de OAuth.** Ve a *APIs & Services → Credentials → Create credentials → OAuth client ID*.
   - Tipo de aplicación: **Web application**.
   - Authorized JavaScript origins: `https://<COGNITO_DOMAIN>`.
   - Authorized redirect URIs: `https://<COGNITO_DOMAIN>/oauth2/idpresponse`.
   - Copia el **Client ID** y el **Client secret** en el proveedor de identidad de Google de Cognito ([README de la API §3.4](https://github.com/Roberto-S-C/proyectos-modulares-api/blob/main/README.es.md#34-cognito), paso 4).
4. **URIs de redirección de la app.** Ambas están fijas en el código y deben registrarse en el app client de Cognito:
   - Callback URL: `proyectosmodulares://login`
   - Sign-out URL: `proyectosmodulares://logout`

   Provienen de `"scheme": "proyectosmodulares"` en `app.json`.

### 1.8 Ejecutar y compilar la app

```powershell
#Compila e instala una development build en un dispositivo conectado o un emulador
npx expo run:android           
npx expo run:ios # (Sólo en macOS)
```

Requisitos para una compilación local de Android (`npx expo run:android`):
- **Android Studio** con el Android SDK, platform-tools (`adb`) y una imagen de emulador.
- Un dispositivo físico necesita tener activada la *depuración por USB* y estar en la misma red Wi-Fi que la PC para conectarse a Metro.

Para conectarte a un backend que se ejecuta en tu PC:
- Usa `EXPO_PUBLIC_API_URL=http://<YOUR_LAN_IP>:8080` (1.5) y reinicia Metro con `npx expo start --clear`, porque los valores de `.env` se incrustan al generar el bundle.
- Permite el tráfico entrante TCP 8080 en el Firewall de Windows Defender. Por USB, puedes usar en su lugar `adb reverse tcp:8080 tcp:8080` con `http://localhost:8080`.

Compilaciones en la nube con EAS. Los perfiles están definidos en `eas.json`:

| Perfil | Resultado | Comando |
|---|---|---|
| `development` | Dev client, distribución interna | `eas build -p android --profile development` |
| `preview` | **APK** instalable, distribución interna | `eas build -p android --profile preview` |
| `production` | Compilación para tienda (AAB / IPA), versión autoincrementada | `eas build -p android --profile production` |

Para subir a las tiendas, usa `eas submit -p android|ios --profile production`.

### 1.9 Configuración de `app.json`

`app.json` contiene la identidad y la configuración nativa de la app. La mayoría de sus valores están ligados a un servicio externo, así que **cambiar uno implica cambiar también ese servicio**. Los campos críticos son:

**Identidad**

| Campo | Valor | Por qué importa |
|---|---|---|
| `expo.name` | `Proyectos Modulares CUCEI` | Nombre que aparece debajo del ícono de la app |
| `expo.slug` | `proyectos-modulares` | Debe coincidir con el slug del proyecto de EAS en expo.dev. Si no coincide, `eas build` falla |
| `expo.version` | `1.0.0` | Versión visible para el usuario. Los números de compilación los administra EAS (`appVersionSource: "remote"` y `autoIncrement` en `eas.json`), así que no agregues `versionCode` / `buildNumber` aquí |
| `expo.android.package` | `com.cucei.proyectosmodulares` | Debe coincidir con la app de Android registrada en **Firebase** (1.6). No puede cambiar una vez que la app está en Google Play |
| `expo.ios.bundleIdentifier` | `com.cucei.proyectosmodulares` | Igual que el anterior, para iOS / App Store y la llave APNs |
| `expo.extra.eas.projectId` | Id del proyecto de EAS | Vincula la carpeta con el proyecto de EAS. También se pasa a `getExpoPushTokenAsync` (`src/services/notificationService.ts`), así que **los push tokens pertenecen a este proyecto**. Cambiarlo invalida todos los tokens registrados, y las credenciales FCM/APNs deben configurarse de nuevo en el proyecto nuevo |

**Autenticación**

| Campo | Valor | Por qué importa |
|---|---|---|
| `expo.scheme` | `proyectosmodulares` | Esquema de deep links. Forma las URIs de redirección de OAuth `proyectosmodulares://login` y `proyectosmodulares://logout`, que deben estar registradas en el app client de Cognito ([README de la API §3.4](https://github.com/Roberto-S-C/proyectos-modulares-api/blob/main/README.es.md#34-cognito)). Si lo cambias, actualiza también Cognito y `REDIRECT_URI` / `LOGOUT_REDIRECT_URI` en `src/services/authService.ts` |

**Android**

| Campo | Valor | Por qué importa |
|---|---|---|
| `expo.android.googleServicesFile` | `./google-services.json` | Configuración de Firebase para FCM (1.6). El archivo está en el `.gitignore` pero **no** en `.easignore`, así que debe existir localmente tanto para compilaciones locales como de EAS. Sin él, las notificaciones push de Android no funcionan |
| `expo.android.usesCleartextTraffic` | `true` | Permite `http://` sin cifrar para que la app se conecte a un backend local (1.5). También se configura con el plugin `expo-build-properties`. Considera desactivarlo en las compilaciones de producción cuando la API solo use HTTPS |
| `expo.android.permissions` | `READ_EXTERNAL_STORAGE`, `WRITE_EXTERNAL_STORAGE`, `INTERNET` | Necesarios para subir, descargar y compartir los archivos de los proyectos |
| `expo.android.edgeToEdgeEnabled` | `true` | El diseño depende de los insets de `react-native-safe-area-context` |

**Plugins.** Cada uno modifica el proyecto nativo generado:

| Plugin | Opciones críticas |
|---|---|
| `expo-router` | Enrutamiento basado en archivos (`src/app`). `experiments.typedRoutes` genera rutas tipadas |
| `expo-splash-screen` | Imagen de splash `./src/assets/images/splash-logo.png`, fondo `#e2b520` (modo claro y oscuro) |
| `expo-secure-store` | Guarda los tokens de Cognito en el dispositivo |
| `react-native-zip-archive` | Módulo nativo para comprimir y descomprimir archivos  |
| `expo-video` | `supportsBackgroundPlayback: true`, `supportsPictureInPicture: false` |
| `expo-build-properties` | `android.usesCleartextTraffic: true`; **`ios.deploymentTarget: "15.5"`** (versión mínima de iOS) |
| `expo-image-picker` | Texto de `photosPermission`; `microphonePermission: false` |
| `expo-file-system` | `supportsOpeningDocumentsInPlace` y `enableFileSharing` (acceso desde la app Archivos de iOS) |
| `expo-document-picker` | Selección de archivos para subir |
| `expo-notifications` | `icon` de notificación `./src/assets/images/logo.png` (blanco sobre transparente en Android), `color: "#003566"`, **`defaultChannel: "default"`**: el canal de Android al que llegan las notificaciones |

**Otras opciones**

| Campo | Valor | Por qué importa |
|---|---|---|
| `expo.newArchEnabled` | `true` | New Architecture de React Native. Todas las librerías nativas deben ser compatibles con ella |
| `expo.experiments.reactCompiler` | `true` | React Compiler activado: evita patrones de memoización manual que no soporta |
| `expo.orientation` | `portrait` | Las pantallas están diseñadas solo para orientación vertical |

**Después de editar `app.json`:**
- `android/` e `ios/` se generan automáticamente (Continuous Native Generation) y están en el `.gitignore`, así que nunca los edites a mano.
- Después de cambiar cualquier campo nativo o plugin, regenera las carpetas nativas y reinstala la development build. Recargar Metro no es suficiente:
  ```powershell
  npx expo prebuild --clean
  npx expo run:android
  ```
- Las compilaciones de EAS en la nube regeneran las carpetas nativas en cada compilación. Solo vuelve a ejecutar `eas build`.

### 1.10 Solución de problemas

| Síntoma | Causa probable |
|---|---|
| Las notificaciones push nunca llegan (Android) | Falta `google-services.json` en la compilación, o no se subió la llave FCM V1 a EAS; se está probando en un emulador; `EXPO_ACCESS_TOKEN` es obligatorio pero no está configurado |
| El botón de Google muestra `redirect_mismatch` | El callback `proyectosmodulares://login` no está en el app client, o la URI de redirección de Google no es `https://<COGNITO_DOMAIN>/oauth2/idpresponse` |

Para problemas del lado del servidor (respuestas 401/403, cuentas que no se crean, validación de archivos), consulta la [solución de problemas del README de la API](https://github.com/Roberto-S-C/proyectos-modulares-api/blob/main/README.es.md#42-solución-de-problemas).

---

## 2. Arquitectura de la app

### 2.1 Roles

Cada cuenta tiene un solo rol, que se lee del claim `role` del ID token de Cognito (lo agrega la Lambda `getUserRole` de la API). El rol define la pantalla de inicio y las pestañas visibles:

| Rol | Pantalla de inicio | Pestañas |
|---|---|---|
| `ADMIN` | `AdminHomeScreen` | Inicio, Proyectos, Notificaciones, Cuentas, Opciones |
| `EVALUADOR` | `EvaluatorHomeScreen` | Inicio, Asesor, Proyectos, Notificaciones, Opciones |
| `ALUMNO` | `StudentHomeScreen` | Inicio, Proyectos, Notificaciones, Opciones |
| `USUARIO` | `UserHomeScreen` | Inicio, Proyectos, Notificaciones, Opciones |

La relación rol → pestañas está en `src/types/tabLayout.type.ts`. Las pestañas que no están en la lista de un rol se ocultan (`href: null`) en `src/app/(app)/(tabs)/_layout.tsx`. Las pantallas exclusivas del administrador (módulos, archivos, calendario, evaluaciones) están en `src/app/(app)/admin/` y se abren desde su pantalla de inicio.

### 2.2 Estructura del proyecto

```
src/
  app/                           # Rutas de Expo Router basadas en archivos
    _layout.tsx                  # Raíz: AuthProvider + guardas de autenticación
    login.tsx, logout.tsx, splash.tsx
    (app)/
      _layout.tsx                # Contenedor de las pantallas autenticadas
      (tabs)/
        index.tsx                # Inicio según el rol
        projects/                # Lista, creación y [id]/ (descripción, archivos, miembros, módulos)
        advisor/                 # Evaluador: proyectos que asesora
        accounts/                # Administrador: gestión de cuentas
        notifications/
        options/                 # Perfil, contacto
      admin/                     # Administrador: módulos, archivos, calendario, evaluaciones
  components/                    # UI propia, agrupada por funcionalidad (Account/, Module/, Project/, ...) y componentes compartidos
  screens/                       # Pantallas por rol: home/, AccountDetails/, notifications/
  services/                      # Wrappers de Axios por recurso (auth, account, project, module, evaluation, file,
                                 #   notification, presentationSemester, s3)
  contexts/AuthContext.tsx       # Guarda { tokens, user: { id, role } }
  api/client.ts                  # Instancia de Axios: bearer token + interceptor de refresh token
  types/                         # Tipos de TypeScript compartidos
  utils/                         # Utilidades de semestres, proyectos y módulos
  constants/Colors.js            # Colores de la marca
```

### 2.3 Flujo de autenticación

OAuth2 + PKCE con AWS Cognito, implementado en `src/services/authService.ts`:

1. `useGetAuthCode()` abre la Cognito Hosted UI en el navegador con `expo-auth-session`. El usuario inicia sesión con Google.
2. El código de autorización y el verificador PKCE se intercambian por tokens en el token endpoint de Cognito.
3. Los tokens de acceso, ID y refresh se guardan cifrados con `expo-secure-store`.
4. `initAuthState()` decodifica el ID token para llenar `user.id` (`sub`) y `user.role` (claim `role`).
5. `AuthContext` expone `{ tokens, user }` e `isAuthenticated` al resto de la app.
6. `src/api/client.ts` envía el **access token** en cada petición. Ante un `401`, intercambia el refresh token por tokens nuevos, actualiza `AuthContext` y reintenta la petición.
7. Al cerrar sesión se revoca el refresh token, se elimina el push token del dispositivo en la API y se termina la sesión de Cognito (`proyectosmodulares://logout`).

### 2.4 Sistema de diseño

No se usa ningún kit de UI de terceros: todos los componentes son propios y están en `src/components/`. Los colores de la marca están definidos en `src/constants/Colors.js`:

- Primario: `#003566` (azul oscuro)
- Secundario: `#e2b520` (dorado)
- Pestaña seleccionada: `#FFC300`

### 2.5 TypeScript y linting

El modo estricto está activado. El alias `@/*` apunta a la raíz del repositorio, y las rutas tipadas de Expo Router están activadas (`experiments.typedRoutes` en `app.json`).

```powershell
npm run lint        # ESLint con `expo lint`
npx tsc --noEmit    # revisión de tipos
```

Todavía no hay un ejecutor de pruebas configurado (`src/test/` está vacío).

---

## 3. Más información

- [README de la API](https://github.com/Roberto-S-C/proyectos-modulares-api/blob/main/README.es.md): servidor, base de datos y recursos de AWS
- [Documentación de Expo](https://docs.expo.dev/)
- [Expo Router](https://docs.expo.dev/router/introduction)
- [EAS Build](https://docs.expo.dev/build/introduction/)

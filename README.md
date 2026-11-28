# Darse Quran Academy — Android

The native Android app for [Darse Quran Academy](https://darsequranacademy.com). Students and visitors can browse
courses, apply and pay fees, follow their classes (updates, attendance, marks, fees), read the blog, fatwas and
library, order books, and manage their account. It talks to the website's `/api/v1` API.

The design is written up in [docs/DESIGN.md](docs/DESIGN.md); bundled fonts and their licences are in
[docs/FONTS.md](docs/FONTS.md).

| Home | Course updates | Pay a fee | Home (dark) |
| :---: | :---: | :---: | :---: |
| ![Home](docs/screenshots/home.png) | ![Course updates](docs/screenshots/course-updates.png) | ![Pay](docs/screenshots/pay.png) | ![Home, dark](docs/screenshots/home-dark.png) |

## What is in the app

- **Home** — greeting, verse or hadith of the day, cards for anything that needs attention (complete your profile,
  verify your e-mail, a fee that is due, a payment under review), my courses, announcements, featured courses,
  blog, fatwas and books.
- **Courses** — my courses and the catalogue (search, paging); course page with fees and teacher; apply; the
  course's Updates, Attendance, Marks and Fees tabs.
- **Pay** — enrollment and monthly fees in three steps: amount (with fee-waiver coupons and month), pay (opens a
  UPI app with the amount filled in, or shows UPI and bank details to copy), confirm (UTR and optional screenshot).
- **Explore** — fatwa (categories, search, ask a question), blog (likes and comments), library, bookstore
  (cart, checkout, orders), announcements, teachers.
- **Account** — notifications, payments and receipts (PDF), fee-waiver requests, reviews, book orders, edit
  profile and photo, change password, light/dark/system appearance, contact, about, delete account.
- Sign in with e-mail and password or Google; register; forgot password; resend the verification e-mail.

## Stack

| | |
| :--- | :--- |
| Language | Kotlin 2.4 (AGP 9 built-in Kotlin) |
| UI | Jetpack Compose, Material 3, one activity, Navigation Compose with type-safe routes |
| State | ViewModel + StateFlow, manual dependency injection (`AppContainer`) |
| Network | Retrofit 3, OkHttp 5, kotlinx.serialization; access token refreshed by an OkHttp `Authenticator` |
| Storage | DataStore (session and theme) |
| Images | Coil 3 |
| Sign-in | Credential Manager (Google ID token) |
| SDK | min 26, target and compile 37 |

```
app/src/main/java/com/darsequran/academy/
├── AcademyApp.kt, AppContainer.kt, MainActivity.kt
├── data/            Network, SessionStore, ApiCall, remote/ (API + models), repo/ (auth, academy, cart)
└── ui/
    ├── theme/       colours, type, shapes (light and dark)
    ├── common/      shared components, formatting, paging, file helpers
    ├── nav/         routes and the app's navigation graph
    └── home/ courses/ pay/ explore/ bookstore/ account/ auth/
```

## Building

You need Android Studio (or its bundled JDK) and the Android SDK.

```bash
./gradlew :app:assembleDebug
```

Optional settings go in `local.properties` (not committed):

```properties
# Google sign-in: each server's OAuth web client ID (its AUTH_GOOGLE_ID). Both default to the live values.
GOOGLE_WEB_CLIENT_ID=1234567890-abc.apps.googleusercontent.com
STAGING_GOOGLE_WEB_CLIENT_ID=1234567890-def.apps.googleusercontent.com
# The staging website the debug build talks to (default: the current Vercel staging deployment).
STAGING_BASE_URL=https://staging.example.com
```

### Which server a build talks to

There are two builds, which can be installed side by side:

| Build | Server | Signed with | App name (`applicationId`) | Used for |
|---|---|---|---|---|
| `debug` | staging, or production after switching | debug key | DQA (debug) (`com.darsequran.academy.debug`) | development; never shared |
| `release` | production only | upload key | Darse Quran Academy (`com.darsequran.academy`) | the published app |

The debug build starts on staging. Switch servers in **Account → Server** (or tap the STAGING strip); you stay signed
in separately on each. The release build has no switch and doesn't even contain the staging URL.

Test on **staging**: never test against production. While on staging, the app shows an orange STAGING strip at the
top. There is no local-server setup.

Staging's demo seed (`ALLOW_DEMO_SEED` on the website) gives you students, courses, payments and content to try the
app with. To try paying, set a UPI ID in the website's admin payment settings; for checkout, books need stock.

### Release builds

Release builds are signed with the upload key, which is never committed. Put its details in `local.properties` (or
the environment, for CI):

```properties
RELEASE_STORE_FILE=/absolute/path/to/upload.jks   # or a path relative to the project
RELEASE_STORE_PASSWORD=...
RELEASE_KEY_ALIAS=upload
RELEASE_KEY_PASSWORD=...
```

Without them `./gradlew :app:assembleRelease` stops with a message instead of signing with the debug key.
Give each published build a higher version code; use the commit count, as `scripts/distribute.sh` does, so a Play
Store build is never lower than one testers already have: `./gradlew :app:bundleRelease -PversionCode=$(git rev-list --count HEAD)`.
`./gradlew :app:minifyReleaseWithR8` runs the R8 shrink on its own, without the upload key (CI does this).
Create the key once with Android Studio (**Build → Generate Signed App Bundle / APK → Create new**) or `keytool`,
and keep it and its passwords somewhere safe: Play Store updates must be signed with the same key.

### Sending builds to testers

`scripts/distribute.sh` builds the app and uploads it to Firebase App Distribution. Testers get an e-mail and install
it with the Firebase App Tester app.

```bash
scripts/distribute.sh                         # the release build (production, upload key)
scripts/distribute.sh debug                   # the debug build (staging, can switch to production)
scripts/distribute.sh both                    # both
scripts/distribute.sh both "Fixed checkout"   # release notes: this text instead of the commits
```

Send the debug build only to developers: it can switch to production. Upload it from one machine only, because
each machine has its own debug key and a phone won't update a debug build signed with a different one.

Set up once:

1. In the [Firebase console](https://console.firebase.google.com), create a project (or use one) and add two Android
   apps: `com.darsequran.academy` (release) and `com.darsequran.academy.debug` (debug). Skip the
   `google-services.json` and SDK steps; the app doesn't use them.
2. Open **App Distribution**, click **Get started**, and under **Testers & Groups** make a group (say `testers`) with
   your testers' e-mails.
3. In **Project settings → Service accounts**, open the Google Cloud link, create a service account with the
   **Firebase App Distribution Admin** role, and download a JSON key for it. Keep it **outside this project**: it is a
   password.
4. Add to `local.properties`:

```properties
# Project settings → General → Your apps → App ID, one per app. Not secret.
FIREBASE_APP_ID=1:1234567890:android:0123456789abcdef
FIREBASE_DEBUG_APP_ID=1:1234567890:android:fedcba9876543210
FIREBASE_SERVICE_ACCOUNT_FILE=/absolute/path/to/firebase-service-account.json
# Comma-separated group aliases from App Distribution → Testers & Groups.
FIREBASE_TESTER_GROUPS=testers
```

Instead of the service account you can run `firebase login` once (the Firebase CLI) and leave
`FIREBASE_SERVICE_ACCOUNT_FILE` out. The release build needs the release-signing settings above too. Each upload
gets the commit count as its version code and moves the build's local tag (`firebase-latest-release` or
`firebase-latest-debug`), where that build's next notes start.

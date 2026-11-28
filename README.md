# EduTrack

EduTrack is an Android study planner built with Kotlin, Jetpack Compose, Material 3, Room, and a ViewModel-based MVVM structure. It helps learners organize subjects, keep notes and course files together, log study sessions, and see daily and weekly progress.

## What it does

- **Local accounts:** Create an account with a username, email, password, and confirmation; log in and out; and edit profile details. Email addresses are trimmed and normalized to lowercase, and a unique database index prevents duplicate accounts on the device.
- **Study dashboard:** Review today's study time, the previous seven days, weekly goals, and each subject's activity.
- **Subject management:** Add, edit, and remove subjects; assign a color and weekly study goal.
- **Course workspaces:** Add and edit study notes, attach videos or other files through Android's document picker, open saved materials in a compatible app, and mark items complete.
- **Progress tracking:** View animated course completion, completed items, subject study time, and study-session history.
- **Session history and reports:** Log, edit, and delete study sessions; review subject-level daily and weekly totals and overall progress.
- **Profile and appearance:** Update profile details, switch between light and dark appearance, and log out.
- **Data migration:** Room migrations preserve existing subject/session data while adding accounts, course materials, and subject ownership.

## Screenshots

| Sign in / create account | Course progress and study materials |
| --- | --- |
| ![EduTrack sign-in and account creation](docs/auth-preview.png) | ![EduTrack course completion](docs/course-preview.png) |

## Technology

- Kotlin
- Android Gradle Plugin 8.13.2 and Gradle wrapper
- Jetpack Compose, Material 3, and Navigation Compose
- AndroidX ViewModel and Kotlin Coroutines/Flow
- Room 2.7.1 for local persistence
- JDK 17; Android SDK Platform 35; minimum Android API 26

## Build and run

### Android Studio

1. Install Android Studio with JDK 17 and Android SDK Platform 35.
2. Open this repository's root directory in Android Studio and allow Gradle sync to finish.
3. Select an emulator running Android 8.0 (API 26) or newer, or connect a device with USB debugging enabled.
4. Run the `app` configuration.

### Windows command line

From the repository root, build a debug APK:

```powershell
.\gradlew.bat assembleDebug
```

The APK is written to `app/build/outputs/apk/debug/app-debug.apk`. To run the available Gradle checks:

```powershell
.\gradlew.bat test
```

The project does not commit machine-specific `local.properties`; Android Studio supplies the local SDK path. If building from a terminal, configure `ANDROID_HOME` or `ANDROID_SDK_ROOT` for your installed Android SDK.

## How to use

1. Create a local account or log in.
2. Review the dashboard, then add or edit subjects and weekly goals from **Subjects**.
3. Open a subject to create notes or attach course files/videos.
4. Read a note or open a file in a compatible Android app; use the checkbox to update course completion.
5. Log study sessions from the dashboard or history, then review activity and goals on **Progress**.
6. Manage profile and appearance from **Profile**.

New accounts receive starter subjects when needed. Session, subject, and material data is stored locally on the device. Selecting a file uses Android's system document picker and a persistable content-URI permission; playback/viewing is delegated to another installed app rather than embedded in EduTrack.

## Account and privacy notes

This is a local coursework app, not a hosted identity service. There is no email verification, password reset, cross-device synchronization, or cloud backup. Passwords are stored as PBKDF2-HMAC-SHA256 hashes with random salts; the Room database itself is local and is not encrypted by this app. Use synthetic credentials when demonstrating the app, and do not treat this implementation as a production authentication system.

## Project layout

```text
.
├── app/
│   ├── src/main/java/com/example/edutrack/
│   │   ├── MainActivity.kt          # app entry, auth gate, navigation, main screens
│   │   ├── data/                    # Room models, DAO, database, repository, ViewModel
│   │   └── ui/                      # auth, account, course, and theme UI
│   └── src/main/res/                # app icon and Android resources
├── docs/                            # preview screenshots
├── gradle/wrapper/                  # Gradle wrapper
├── ARCHITECTURE.md                  # component, data, and user-flow guide
└── REPORT.md                        # coursework implementation and reflection
```

See [ARCHITECTURE.md](ARCHITECTURE.md) for navigation, data ownership, persistence, and end-to-end flows. See [REPORT.md](REPORT.md) for the coursework-focused feature summary, testing notes, and submission items that still require student-provided details.

## Current limitations

- Accounts and study data live only on the current device.
- Attached files are opened by a compatible external Android application; there is no built-in video player.
- Automated unit and UI test coverage is not yet included; verify the complete registration, subject, material, and session flows on an emulator or device.
- The final coursework PDF still needs the student's name/ID, a public demonstration URL, and the required cloud-storage link.

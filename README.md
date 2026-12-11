# Campus ID check, Android version

Here is a Android project in Kotlin that handles this case. Checks that a student using a campus service is the enrolled person.

Library, lab and exam access all send the same capture to one service.

I used the FaceOnLive SDK for the biometric part. Its docs cover the engine settings.

## Setup

1. Open the folder in Android Studio. There is no project file in here, so create an empty Android app and copy `app/` over.
2. Put `facerecognitionsdk.aar` in `libs/`. The release page has it.
3. Replace the license placeholder in `Check.kt` and run on a real arm64 phone. Emulators are no good for liveness.

## Files

- `app/build.gradle`
- `app/src/main/java/com/example/check/Check.kt`

## Gotchas

Use `FaceEngine.worker` or your own thread for every engine call. Calling it on the UI thread will freeze the screen.

Not production code. Review the thresholds before you ship anything.

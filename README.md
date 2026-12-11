# Passport kiosk check in Android

Here is a Android project in Kotlin that handles this case. Confirms the traveller in front of a self-service kiosk.

Kiosk takes a photo, matches it, and calls a staff member if the check fails.

I used the FaceOnLive SDK for the biometric part. Its docs cover the engine settings.

## Getting it running

1. Open the folder in Android Studio. There is no project file in here, so create an empty Android app and copy `app/` over.
2. Put `facerecognitionsdk.aar` in `libs/`. The release page has it.
3. Replace the license placeholder in `Check.kt` and run on a real arm64 phone. Emulators are no good for liveness.

## Files

- `app/build.gradle`
- `app/src/main/java/com/example/check/Check.kt`

## Things to know

Use `FaceEngine.worker` or your own thread for every engine call. Calling it on the UI thread will freeze the screen.

Thanks for reading. Pull requests with small fixes are fine.

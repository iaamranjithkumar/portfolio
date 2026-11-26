# Moonlight Plains 3D — Android APK Builder

This project wraps the full 3D **Moonlight Plains** RPG in a hardware-accelerated, fullscreen Android app supporting both **Portrait** and **Landscape** rotation without reloading.

## Option 1: Build APK in the Cloud (Free, No Android Studio Required)
1. Unzip this folder and upload all files (including `.github/workflows/build-apk.yml`) to a new **GitHub repository**.
2. Open the **Actions** tab on GitHub and click **Build Android APK → Run workflow** (it also runs automatically on your first push).
3. When the green checkmark appears (~2 minutes), download **MoonlightPlains3D-APK** from the **Artifacts** section, unzip `app-debug.apk`, and install it on your Android phone.

## Option 2: Build Locally in Android Studio
1. Open this unzipped folder in **Android Studio** (Giraffe / Jellyfish / Ladybug or newer).
2. Wait for Gradle Sync to finish.
3. Click **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
4. Your installable APK will be generated at `app/build/outputs/apk/debug/app-debug.apk`.

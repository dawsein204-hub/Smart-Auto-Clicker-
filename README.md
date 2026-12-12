# Smart Auto Clicker (Image & Text Detection)

An Android (Kotlin) starter project for an on-device **Image & Text Detection Auto Clicker**.

## Features Included
- **Text Detection (OCR)**: Uses Google ML Kit (`text-recognition`) to scan the screen and automatically tap the bounding box of matching text (e.g., "Claim", "Next").
- **Image Detection (Template Matching)**: Uses a lightweight downscaled pixel-matching algorithm in pure Kotlin (`ScreenDetector.findImageOnScreen`) so it builds cleanly without external OpenCV native binaries.
- **Anti-Detection Randomization**: Adds slight random jitter to tap coordinates and scan intervals.
- **Floating Overlay Controller**: Draggable Start/Stop/Close bar over other apps.

## Requirements
- **Android Studio** (Koala or newer recommended)
- **JDK 17**
- **Android 11+ (API 30+)** target device (required for `AccessibilityService.takeScreenshot()`)

## How to Build
1. Extract this ZIP and open the `SmartAutoClicker` folder in **Android Studio**.
2. Wait for Gradle Sync to finish downloading dependencies (ML Kit, AndroidX, Coroutines).
3. Connect your Android phone (with USB Debugging enabled) or start an Emulator, then click **Run** (or `Build > Build Bundle(s) / APK(s) > Build APK(s)`).

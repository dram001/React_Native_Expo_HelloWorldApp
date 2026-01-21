# React Native Hello World App - Android Build Instructions

This is a simple React Native app that displays "Hello World!" on Android.

## Prerequisites

Before building, ensure you have the following installed:

- **Node.js** (v18 or later): https://nodejs.org/
- **Java Development Kit (JDK)** (v11 or later): https://www.oracle.com/java/technologies/downloads/
- **Android Studio**: https://developer.android.com/studio
- **Android SDK** (API level 31+): Install via Android Studio
- **Android NDK** (optional but recommended): Install via Android Studio SDK Manager

## Environment Setup

1. **Set ANDROID_HOME environment variable:**
   - Find your Android SDK location (usually: `C:\Users\<YourUsername>\AppData\Local\Android\Sdk`)
   - Add to system environment variables:
     ```
     ANDROID_HOME=C:\Users\<YourUsername>\AppData\Local\Android\Sdk
     ```

2. **Update PATH variable:**
   - Add `%ANDROID_HOME%\platform-tools` to your PATH

3. **Verify Java installation:**
   ```powershell
   java -version
   ```

## Build for Android

### Option 1: Using Expo Go (Easiest - Development)

1. **Install Expo CLI on your device:**
   - Download "Expo Go" from Google Play Store on your Android device

2. **Start the development server:**
   ```powershell
   cd HelloWorldApp
   npm start
   ```

3. **Scan the QR code** with your Android device using Expo Go app

### Option 2: Using EAS Build (Recommended - Production)

1. **Install EAS CLI globally:**
   ```powershell
   npm install -g eas-cli
   ```

2. **Authenticate with Expo:**
   ```powershell
   eas login
   ```

3. **Build the APK:**
   ```powershell
   cd HelloWorldApp
   eas build --platform android --local
   ```

   The APK will be available in the `dist` folder after the build completes.

### Option 3: Manual Android Build (Advanced)

1. **Generate native Android project:**
   ```powershell
   cd HelloWorldApp
   npx expo prebuild --clean
   ```

2. **Build the APK:**
   ```powershell
   cd android
   .\gradlew assembleRelease
   ```

   The APK will be at: `app\build\outputs\apk\release\app-release.apk`

## Running on Device or Emulator

### Using Android Emulator:

1. **Start Android Emulator:**
   - Open Android Studio → Virtual Device Manager
   - Select and launch an emulator

2. **If using Expo Go:**
   ```powershell
   cd HelloWorldApp
   npm run android
   ```

3. **If using native Android:**
   ```powershell
   cd android
   .\gradlew installDebug
   ```

### Using Physical Device:

1. **Enable USB Debugging:**
   - Go to Settings → Developer Options → Enable USB Debugging
   - Connect device via USB

2. **Run the app:**
   ```powershell
   npm run android
   ```

## Troubleshooting

### "ANDROID_HOME is not set"
- Set the environment variable as described above
- Restart PowerShell/Command Prompt after setting

### "Gradle build failed"
- Clear gradle cache: `cd android && .\gradlew clean`
- Update SDK: Open Android Studio → SDK Manager → Install latest platforms

### "No connected devices"
- Ensure device has USB Debugging enabled
- Verify device is recognized: `adb devices`
- Install/update ADB: `npm install -g adb`

## Project Structure

```
HelloWorldApp/
├── app/                    # App screens and navigation
│   ├── (tabs)/
│   │   └── index.tsx      # Hello World home screen
│   └── _layout.tsx         # App layout/navigation
├── assets/                 # Images and splash screen
├── app.json               # Expo configuration
├── package.json           # Dependencies
└── android/               # Native Android code (after prebuild)
```

## Next Steps

- **Customize the app:** Edit `app/(tabs)/index.tsx`
- **Add more screens:** Create new files in `app/` directory
- **Install packages:** `npm install <package-name>`
- **Learn more:** https://docs.expo.dev/

## Build Commands Summary

```powershell
npm start                    # Start dev server
npm run android              # Run on Android device/emulator
npm run web                  # Run on web browser
eas build --platform android # Build production APK with EAS
npx expo prebuild --clean    # Generate native Android project
```

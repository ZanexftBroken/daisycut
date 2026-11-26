# Daisy (Rebranded from Concat v0.2.12) — Build Guide

This repository has been rebranded to **Daisy** (`app.daisy.editor`) with the custom Daisy icon across Windows (`.ico`), Desktop UI, Android (`mipmap-*/ic_launcher.png`), and iOS (`AppIcon.png`).

---

## Fastest Way: Build `.exe`, `.apk`, and `.ipa` Automatically via GitHub Actions (No Mac Required)

1. Push this folder to a GitHub repository.
2. Open the **Actions** tab on GitHub:
   - **Windows `.exe` (and `.msi` / macOS `.dmg` / Linux)**: Select **Build the app** (`.github/workflows/build-app.yml`) → click **Run workflow**. Download `Daisy-windows-x86_64` (`Daisy-0.2.12-windows-x86_64-setup.exe`).
   - **Android `.apk` & iOS `.ipa`**: Select **Build for phones** (`.github/workflows/mobile.yml`) → click **Run workflow**. Download:
     - `Daisy-android-arm64` → `Daisy-0.2.12-android-arm64.apk`
     - `Daisy-ios-arm64` → `Daisy-0.2.12-ios-arm64.ipa` (install on iPhone via AltStore / SideStore / Sideloadly, or re-sign with your Apple Developer certificate)

---

## Local Build Commands

### 1. Windows `.exe` (on Windows 10/11 with Rust 1.93, MSVC, Windows SDK, FFmpeg, ONNX Runtime, Inno Setup 6)
```powershell
cd src
cargo build --profile app -p concat --target x86_64-pc-windows-msvc
```
To build the Windows setup installer (`Daisy-0.2.12-windows-x86_64-setup.exe`):
```powershell
iscc /DVersion=0.2.12 /DArch=x64compatible /DSuffix=x86_64 /DStage=stage\Daisy-0.2.12-windows-x86_64 /DOut=stage assets\windows\daisy.iss
```

### 2. Android `.apk` (on Linux/macOS/Windows with Rust 1.93, Android SDK 35, NDK 28.2.13676358, JDK 17)
```bash
cd android-native
./build-rust.sh arm64-v8a
./gradlew assembleRelease
# Output: android-native/app/build/outputs/apk/release/app-release.apk
```

### 3. iOS `.ipa` (requires macOS with Xcode & Rust `aarch64-apple-ios`)
```bash
cd src
eval "$(scripts/mobile-env.sh aarch64-apple-ios)"
cargo build -p concat --target aarch64-apple-ios --release
scripts/ios-app.sh aarch64-apple-ios release
# Output: src/target/aarch64-apple-ios/release/Daisy-0.2.12-ios-arm64.ipa
```

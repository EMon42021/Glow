# 🚀 GLOW MEDIA PLAYER - BUILD GUIDE FOR ALL PLATFORMS

## ✅ Prerequisites

### 1. Install Required Dependencies
First, add the missing package to your `pubspec.yaml`:

```yaml
dependencies:
  shared_preferences: ^2.2.2
```

Then run:
```bash
flutter pub get
```

### 2. Check Flutter Setup
```bash
flutter doctor -v
```

---

## 📱 ANDROID APK BUILD

### Debug APK (For Testing)
```bash
cd C:\Users\eNU\Desktop\VLC\VLC
flutter build apk --debug
```
**Output:** `build\app\outputs\flutter-apk\app-debug.apk`

### Release APK (Production - Optimized)
```bash
flutter build apk --release
```
**Output:** `build\app\outputs\flutter-apk\app-release.apk`

### Split APKs (Smaller Size - Recommended)
```bash
flutter build apk --split-per-abi --release
```
**Outputs:**
- `app-armeabi-v7a-release.apk` (32-bit ARM)
- `app-arm64-v8a-release.apk` (64-bit ARM - Most common)
- `app-x86_64-release.apk` (Intel/AMD 64-bit)

### App Bundle (For Google Play Store)
```bash
flutter build appbundle --release
```
**Output:** `build\app\outputs\bundle\release\app-release.aab`

---

## 💻 WINDOWS EXE BUILD

### Build Windows Desktop App
```bash
flutter build windows --release
```

**Output Location:** `build\windows\runner\Release\`

**Files generated:**
- `glow.exe` - The main executable
- Required DLLs and data folder

### Create Installer (Optional)
You'll need Inno Setup or NSIS to create an installer.

**Quick Inno Setup Script** (save as `installer.iss`):
```iss
[Setup]
AppName=GLOW Media Player
AppVersion=1.0
DefaultDirName={pf}\GlowPlayer
DefaultGroupName=GLOW Media Player
OutputDir=C:\Users\eNU\Desktop\VLC\VLC\installer
OutputBaseFilename=GlowPlayerSetup

[Files]
Source: "build\windows\runner\Release\*"; DestDir: "{app}"; Flags: recursesubdirs

[Icons]
Name: "{group}\GLOW Media Player"; Filename: "{app}\glow.exe"
Name: "{commondesktop}\GLOW Media Player"; Filename: "{app}\glow.exe"
```

Then run:
```bash
iscc installer.iss
```

---

## 🍎 macOS APP BUILD

### Build macOS App
```bash
flutter build macos --release
```

**Output:** `build/macos/Build/Products/Release/glow.app`

### Create DMG Installer (Optional)
```bash
# Install create-dmg
brew install create-dmg

# Create DMG
create-dmg \
  --volname "GLOW Media Player" \
  --window-pos 200 120 \
  --window-size 800 400 \
  --icon-size 100 \
  --app-drop-link 600 185 \
  "GlowPlayer-Installer.dmg" \
  "build/macos/Build/Products/Release/glow.app"
```

---

## 🐧 LINUX BUILD

### Build Linux App
```bash
flutter build linux --release
```

**Output:** `build/linux/x64/release/bundle/`

### Create AppImage (Universal Linux Package)
```bash
# Download appimagetool
wget https://github.com/AppImage/AppImageKit/releases/download/continuous/appimagetool-x86_64.AppImage
chmod +x appimagetool-x86_64.AppImage

# Create AppDir structure
mkdir -p GlowPlayer.AppDir/usr/bin
cp -r build/linux/x64/release/bundle/* GlowPlayer.AppDir/usr/bin/
cp assets/images/glow_logo.png GlowPlayer.AppDir/glow.png

# Create desktop entry
cat > GlowPlayer.AppDir/glow.desktop << EOF
[Desktop Entry]
Name=GLOW Media Player
Exec=glow
Icon=glow
Type=Application
Categories=Video;AudioVideo;
EOF

# Create AppRun
cat > GlowPlayer.AppDir/AppRun << EOF
#!/bin/bash
SELF=\$(readlink -f "\$0")
HERE=\${SELF%/*}
export PATH="\${HERE}/usr/bin/:\${PATH}"
export LD_LIBRARY_PATH="\${HERE}/usr/lib/:\${LD_LIBRARY_PATH}"
exec "\${HERE}/usr/bin/glow" "\$@"
EOF
chmod +x GlowPlayer.AppDir/AppRun

# Build AppImage
./appimagetool-x86_64.AppImage GlowPlayer.AppDir GlowPlayer-x86_64.AppImage
```

---

## 📲 iOS BUILD

### Build iOS App (Requires macOS with Xcode)
```bash
flutter build ios --release
```

### Create IPA (For Distribution)
```bash
flutter build ipa --release
```

**Output:** `build/ios/ipa/glow.ipa`

### TestFlight/App Store
1. Open `ios/Runner.xcworkspace` in Xcode
2. Select "Product" > "Archive"
3. Upload to App Store Connect

---

## 🎨 FINAL POLISH CHECKLIST

### Before Building:

1. **Update App Version** in `pubspec.yaml`:
```yaml
version: 1.0.0+1
```

2. **Update App Name** in:
- `android/app/src/main/AndroidManifest.xml`
- `ios/Runner/Info.plist`
- `windows/runner/Runner.rc`
- `linux/my_application.cc`
- `macos/Runner/Info.plist`

3. **Add App Icon**:
```bash
# Install flutter_launcher_icons
flutter pub add dev:flutter_launcher_icons

# Add to pubspec.yaml
flutter_launcher_icons:
  android: true
  ios: true
  image_path: "assets/images/glow_logo.png"
  windows:
    generate: true
    image_path: "assets/images/glow_logo.png"
  macos:
    generate: true
    image_path: "assets/images/glow_logo.png"

# Generate icons
flutter pub run flutter_launcher_icons
```

4. **Test on All Platforms**:
```bash
flutter run -d windows
flutter run -d macos
flutter run -d linux
flutter run -d android
flutter run -d ios
```

---

## 📦 BUILD ALL PLATFORMS AT ONCE

**PowerShell Script** (save as `build_all.ps1`):
```powershell
Write-Host "🚀 Building GLOW Media Player for ALL platforms..." -ForegroundColor Cyan

# Android
Write-Host "`n📱 Building Android APK..." -ForegroundColor Green
flutter build apk --split-per-abi --release

# Windows
Write-Host "`n💻 Building Windows EXE..." -ForegroundColor Green
flutter build windows --release

# (Run on macOS for iOS/macOS builds)
# flutter build ios --release
# flutter build macos --release

# (Run on Linux for Linux build)
# flutter build linux --release

Write-Host "`n✅ Build Complete!" -ForegroundColor Cyan
Write-Host "`nOutput locations:" -ForegroundColor Yellow
Write-Host "📱 Android: build\app\outputs\flutter-apk\" -ForegroundColor White
Write-Host "💻 Windows: build\windows\runner\Release\" -ForegroundColor White
```

Run:
```bash
powershell -ExecutionPolicy Bypass -File build_all.ps1
```

---

## 🎯 QUICK START (Most Common)

### For Windows Users:
```bash
# 1. Install dependency
flutter pub get

# 2. Build Android APK
flutter build apk --split-per-abi --release

# 3. Build Windows EXE
flutter build windows --release

# Done! Files in:
# - build\app\outputs\flutter-apk\app-arm64-v8a-release.apk
# - build\windows\runner\Release\glow.exe
```

---

## 📝 TESTING YOUR BUILDS

### Android APK
```bash
# Install on connected device
flutter install

# Or manually
adb install build/app/outputs/flutter-apk/app-arm64-v8a-release.apk
```

### Windows EXE
Just run: `build\windows\runner\Release\glow.exe`

### Linux
```bash
cd build/linux/x64/release/bundle/
./glow
```

---

## ⚠️ COMMON ISSUES & FIXES

### Issue: "Gradle build failed"
**Fix:**
```bash
cd android
./gradlew clean
cd ..
flutter clean
flutter pub get
flutter build apk
```

### Issue: "No connected devices"
**Fix:**
```bash
# Check devices
flutter devices

# For Android, enable USB debugging
# For Windows, should show automatically
```

### Issue: "CocoaPods not installed" (iOS/macOS)
**Fix:**
```bash
sudo gem install cocoapods
cd ios
pod install
cd ..
```

---

## 🎉 CONGRATULATIONS!

You now have GLOW Media Player built for:
- ✅ Android (APK)
- ✅ Windows (EXE)
- ✅ macOS (APP)
- ✅ Linux (AppImage)
- ✅ iOS (IPA)

**Total Features:**
- 🌟 100+ Premium IPTV Sources
- 📺 Video Fit Modes (Contain/Cover/Fill)
- 🎨 Premium UI/UX with Glassmorphism
- 💾 Persistent Settings & Playback Resume
- 📄 PDF Guide Generator
- ⬇️ M3U8 Links Export
- 🔗 Working Developer Links

**Enjoy your world-class IPTV player!** 🚀✨

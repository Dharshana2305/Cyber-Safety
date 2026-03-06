# 🛡️ Kavalan — Women's Cyber Safety App
## Complete Installation & Setup Guide

---

## 📋 Prerequisites

| Tool | Version | Download |
|------|---------|----------|
| Android Studio | Hedgehog (2023.1.1) or newer | https://developer.android.com/studio |
| JDK | 17 (bundled with Android Studio) | Bundled |
| Android SDK | API 34 | Via SDK Manager |
| Git | Any recent | https://git-scm.com |
| Firebase Account | Free | https://console.firebase.google.com |

---

## 🔥 STEP 1 — Firebase Project Setup

### 1.1 Create Firebase Project
1. Go to **https://console.firebase.google.com**
2. Click **"Add Project"**
3. Enter project name: `KavalanCyberSafety`
4. Disable Google Analytics (optional) → Click **Create Project**

### 1.2 Register Android App in Firebase
1. In Firebase Console → click the **Android icon** (Add App)
2. Enter Android Package Name: `com.kavalan.cybersafety`
3. Enter App Nickname: `Kavalan`
4. Click **Register App**

### 1.3 Download `google-services.json`
1. Click **Download google-services.json**
2. **Replace** the placeholder file at:
   ```
   app/google-services.json
   ```
   ⚠️ This file MUST be real — the placeholder will not work.

### 1.4 Enable Firebase Authentication
1. Firebase Console → **Authentication** → **Get Started**
2. Under "Sign-in method", enable:
   - ✅ **Email/Password**
3. Click Save

### 1.5 Enable Firestore Database
1. Firebase Console → **Firestore Database** → **Create database**
2. Choose **Start in test mode** (for development)
3. Select your nearest region → Click **Enable**

### 1.6 Firestore Security Rules (for production)
```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{userId} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
    match /community_alerts/{alertId} {
      allow read: if request.auth != null;
      allow write: if request.auth != null;
    }
    match /sos_alerts/{alertId} {
      allow read, write: if request.auth != null;
    }
  }
}
```

### 1.7 Enable Firebase Cloud Messaging (FCM)
1. Firebase Console → **Messaging** → **Get Started**
2. No extra setup required — already configured in the app

---

## 📱 STEP 2 — Google Maps API (for SOS Location)

1. Go to **https://console.cloud.google.com**
2. Select your Firebase project
3. Enable **Maps SDK for Android**
4. Create an API key → Copy it
5. Open `app/src/main/AndroidManifest.xml`
6. Add inside `<application>` tag:
```xml
<meta-data
    android:name="com.google.android.geo.API_KEY"
    android:value="YOUR_MAPS_API_KEY_HERE"/>
```

---

## 💻 STEP 3 — Open in Android Studio

```bash
# Clone or open the project folder
# File → Open → Select CyberSafetyApp folder
```

1. Open **Android Studio**
2. Select **"Open an Existing Project"**
3. Navigate to and select the `CyberSafetyApp` folder
4. Wait for Gradle sync to complete (first time may take 5–10 minutes)

### Fix SDK if needed:
- **File → Project Structure → SDK Location**
- Set Android SDK path (usually `~/Library/Android/sdk` on Mac or `C:\Users\YourName\AppData\Local\Android\Sdk` on Windows)

---

## ⚙️ STEP 4 — Gradle Sync & Dependencies

1. After opening the project, Android Studio will auto-sync
2. If not: **File → Sync Project with Gradle Files**
3. Wait for all dependencies to download

If you see build errors:
```
Build → Clean Project
Build → Rebuild Project
```

---

## 📲 STEP 5 — Run the App

### On Physical Device (Recommended for SMS/Shake features):
1. Enable Developer Options on phone:
   - Settings → About Phone → Tap "Build Number" 7 times
2. Enable USB Debugging
3. Connect via USB
4. Allow USB debugging prompt on phone
5. In Android Studio: Select your device → Click ▶️ Run

### On Emulator:
1. Tools → Device Manager → Create Virtual Device
2. Choose Pixel 7 with API 34
3. Click Run → Select emulator

---

## 🔑 STEP 6 — App Permissions

On first launch, the app will request:
- 📱 **SMS permissions** → Required for SMS Phishing Detector
- 📍 **Location permissions** → Required for SOS alert
- 📷 **Camera** → Required for QR Scanner
- 🎙️ **Microphone** → For Vishing Detector (future)
- 📞 **Call permissions** → For Fake Call feature
- 🔔 **Notifications** → For phishing alerts

**Grant all permissions for full functionality.**

---

## 🏗️ Project Structure

```
CyberSafetyApp/
├── app/
│   ├── google-services.json          ← REPLACE with real file
│   ├── build.gradle                  ← App dependencies
│   └── src/main/
│       ├── AndroidManifest.xml       ← Permissions & components
│       └── java/com/kavalan/cybersafety/
│           ├── KavalanApp.java        ← Application class
│           ├── activities/
│           │   ├── SplashActivity.java
│           │   ├── OnboardingActivity.java
│           │   ├── LoginActivity.java
│           │   ├── RegisterActivity.java
│           │   ├── MainActivity.java
│           │   ├── SmsPhishingActivity.java    ← Core feature
│           │   ├── UrlScannerActivity.java
│           │   ├── QrScannerActivity.java
│           │   ├── VishingDetectorActivity.java
│           │   ├── AwarenessTipsActivity.java
│           │   ├── QuizActivity.java
│           │   ├── ScamSimulationActivity.java
│           │   ├── CommunityAlertsActivity.java
│           │   ├── SosActivity.java            ← SOS feature
│           │   ├── KavalanGuardianActivity.java
│           │   ├── ProfileActivity.java
│           │   ├── SettingsActivity.java
│           │   └── ReportDetailActivity.java
│           ├── services/
│           │   ├── KavalanGuardianService.java ← Background guardian + shake
│           │   ├── SmsReceiver.java            ← Auto SMS monitoring
│           │   ├── FakeCallService.java
│           │   ├── BootReceiver.java
│           │   ├── FirebaseMessagingService.java
│           │   └── ShakeDetectorService.java
│           ├── utils/
│           │   ├── PhishingDetector.java       ← ML detection engine
│           │   ├── UrlScanner.java
│           │   └── SessionManager.java
│           ├── models/
│           │   ├── CommunityAlert.java
│           │   └── AwarenessTip.java
│           └── adapters/
│               ├── AlertAdapter.java
│               └── TipAdapter.java
├── build.gradle                       ← Project-level
└── settings.gradle
```

---

## 🧪 Features & Testing Guide

| Feature | How to Test |
|---------|------------|
| **SMS Phishing** | Open SMS Scanner → tap "Load Sample" → Analyze |
| **URL Scanner** | Enter `http://sbi-kyc.free.nf` → Scan |
| **QR Scanner** | Point camera at any QR code |
| **Vishing** | Describe "SBI called asking for OTP" |
| **Shake SOS** | Enable Guardian → Shake phone vigorously |
| **Fake Call** | SOS screen → Fake Call button |
| **Quiz** | 12-question timed cyber quiz |
| **Simulation** | 5-scenario spot-the-scam game |
| **Community Alerts** | View + submit scam reports |
| **Firebase Auth** | Register new account → Login |

---

## 🐛 Common Issues & Fixes

### `google-services.json` error
```
Error: File google-services.json is missing
```
**Fix:** Download real `google-services.json` from Firebase Console and replace the placeholder.

### Gradle sync fails
```
Fix: File → Invalidate Caches → Restart
```

### SMS not receiving on emulator
**Fix:** SMS features work only on physical devices.

### Location null in SOS
**Fix:** Enable location on device + grant permission in app settings.

### App crashes on launch
**Fix:** Check Logcat for `FATAL EXCEPTION`, ensure Firebase is initialized with real `google-services.json`.

---

## 📦 Building Release APK

1. **Build → Generate Signed Bundle / APK**
2. Choose **APK**
3. Create a new keystore or use existing
4. Fill keystore details → Next
5. Choose **release** build variant → Finish
6. APK will be at: `app/release/app-release.apk`

---

## 📞 Emergency Resources (India)

| Resource | Contact |
|----------|---------|
| Cyber Crime Helpline | **1930** |
| Cyber Crime Portal | **cybercrime.gov.in** |
| Women Helpline | **181** |
| Police | **100** |
| Emergency | **112** |

---

## 🛡️ App Color Theme

| Element | Color |
|---------|-------|
| Primary | `#4A0080` (Deep Purple) |
| Accent | `#FF4081` (Pink) |
| SOS | `#D32F2F` (Red) |
| Safe | `#4CAF50` (Green) |
| High Risk | `#F44336` (Red) |
| Critical | `#B71C1C` (Dark Red) |

---

*Kavalan — Because every woman deserves a digital guardian* 🛡️

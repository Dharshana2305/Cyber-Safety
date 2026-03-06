# 🛡️ KAVALAN — Women's Cyber Safety & Phishing Detection App
### Android Application (Java) — Complete Setup Guide

---

## 📁 Project Structure

```
KavalanCyberSafety/
├── app/
│   ├── src/main/
│   │   ├── java/com/kavalan/cybersafety/
│   │   │   ├── KavalanApp.java                  ← Application class
│   │   │   ├── activities/
│   │   │   │   ├── SplashActivity.java
│   │   │   │   ├── OnboardingActivity.java
│   │   │   │   ├── LoginActivity.java
│   │   │   │   ├── RegisterActivity.java
│   │   │   │   ├── MainActivity.java            ← Dashboard
│   │   │   │   ├── SmsScannerActivity.java      ← Phishing SMS
│   │   │   │   ├── UrlScannerActivity.java
│   │   │   │   ├── QrScannerActivity.java
│   │   │   │   ├── VishingDetectorActivity.java
│   │   │   │   ├── AwarenessTipsActivity.java
│   │   │   │   ├── QuizActivity.java
│   │   │   │   ├── CommunityAlertsActivity.java
│   │   │   │   ├── KavalanGuardianActivity.java ← SOS
│   │   │   │   └── ProfileActivity.java
│   │   │   ├── services/
│   │   │   │   ├── GuardianService.java         ← Foreground guardian
│   │   │   │   ├── ShakeDetectionService.java   ← Shake-to-SOS
│   │   │   │   ├── SmsReceiver.java             ← Real-time SMS monitor
│   │   │   │   └── OtherServices.java           ← Boot, FCM, Location
│   │   │   ├── utils/
│   │   │   │   └── PhishingDetector.java        ← 2-layer ML engine
│   │   │   ├── models/
│   │   │   │   ├── UserModel.java
│   │   │   │   └── AlertModel.java
│   │   │   └── adapters/
│   │   │       └── AlertAdapter.java
│   │   ├── res/
│   │   │   ├── layout/   (14 XML layouts)
│   │   │   ├── drawable/ (ic_shield, ic_warning, ic_app_icon)
│   │   │   └── values/   (colors, strings, themes)
│   │   └── AndroidManifest.xml
│   └── build.gradle
├── build.gradle
├── settings.gradle
└── gradle.properties
```

---

## 🔧 STEP 1: Prerequisites

Install the following tools:

| Tool | Version | Download |
|------|---------|----------|
| Android Studio | Hedgehog 2023.1+ | https://developer.android.com/studio |
| JDK | 11 or 17 | https://adoptium.net |
| Android SDK | API 34 (Android 14) | Via Android Studio SDK Manager |

---

## 🔥 STEP 2: Firebase Setup (REQUIRED)

### 2a. Create Firebase Project
1. Go to **https://console.firebase.google.com**
2. Click **"Add project"** → Name: `KavalanCyberSafety`
3. Enable Google Analytics (optional) → **Create project**

### 2b. Add Android App to Firebase
1. In Firebase Console → Click **Android icon** (Add app)
2. Enter package name: **`com.kavalan.cybersafety`**
3. App nickname: `Kavalan`
4. Click **"Register app"**

### 2c. Download google-services.json
1. Click **"Download google-services.json"**
2. Place it in: `KavalanCyberSafety/app/google-services.json`
   ```
   app/
   ├── google-services.json   ← PUT IT HERE
   ├── build.gradle
   └── src/
   ```

### 2d. Enable Firebase Authentication
1. Firebase Console → **Authentication** → Get Started
2. Click **"Email/Password"** → Enable → Save
3. (Optional) Enable **Google Sign-In** for one-tap login

### 2e. Setup Firestore Database
1. Firebase Console → **Firestore Database** → Create database
2. Select **"Start in test mode"** (for development)
3. Choose region: **asia-south1** (Mumbai for India)
4. Click **Enable**

#### Create these Firestore Collections:
```
Firestore Database
├── users/           ← User profiles
│   └── {uid}/
│       ├── name: string
│       ├── email: string
│       ├── phone: string
│       └── createdAt: timestamp
├── threats/         ← Detected phishing
│   └── {auto-id}/
│       ├── userId: string
│       ├── message: string
│       ├── riskLevel: string
│       ├── riskScore: number
│       ├── source: string
│       └── timestamp: timestamp
└── community_alerts/   ← Community scam reports
    └── {auto-id}/
        ├── userId: string
        ├── message: string
        ├── timestamp: timestamp
        └── upvotes: number
```

#### Firestore Security Rules (Production):
```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{userId} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
    match /threats/{doc} {
      allow create: if request.auth != null;
      allow read: if request.auth != null && resource.data.userId == request.auth.uid;
    }
    match /community_alerts/{doc} {
      allow read: if request.auth != null;
      allow create: if request.auth != null;
    }
  }
}
```

### 2f. Enable Firebase Cloud Messaging (Push Notifications)
1. Firebase Console → **Cloud Messaging** → Already enabled by default
2. No extra setup needed; handled by `KavalanMessagingService.java`

---

## 📦 STEP 3: Import Project in Android Studio

1. Open **Android Studio**
2. Click **"Open"** → Navigate to `KavalanCyberSafety/` folder → **Open**
3. Wait for Gradle sync to complete (first time takes 5-10 minutes)
4. If Gradle sync fails:
   - Check internet connection
   - File → **Invalidate Caches / Restart**
   - Check `build.gradle` dependencies match installed SDK

---

## 🗺️ STEP 4: Google Maps API (for Safe Route)

1. Go to **https://console.cloud.google.com**
2. Create/Select project → **APIs & Services** → **Enable APIs**
3. Enable: **Maps SDK for Android** + **Directions API**
4. Go to **Credentials** → **Create Credentials** → API Key
5. Add to `app/src/main/AndroidManifest.xml`:
   ```xml
   <meta-data
       android:name="com.google.android.geo.API_KEY"
       android:value="YOUR_MAPS_API_KEY_HERE"/>
   ```

---

## ▶️ STEP 5: Run the App

### On Physical Device (Recommended):
1. Enable **Developer Options** on your Android phone:
   - Settings → About Phone → Tap "Build Number" 7 times
2. Enable **USB Debugging** in Developer Options
3. Connect phone via USB → Allow debugging
4. In Android Studio → Select your device from dropdown
5. Click **▶ Run** (Shift+F10)

### On Emulator:
1. Android Studio → **Device Manager** → **Create Device**
2. Select: Pixel 6 → API 34 → Download → Finish
3. Start emulator → Click **▶ Run**

---

## 🔑 STEP 6: Required Permissions at Runtime

The app requests these permissions on first launch:
- `READ_SMS` + `RECEIVE_SMS` — for SMS phishing scanner
- `SEND_SMS` — for SOS alerts
- `ACCESS_FINE_LOCATION` — for SOS location sharing
- `RECORD_AUDIO` — for vishing detector
- `CAMERA` — for QR code scanner
- `READ_CONTACTS` — for emergency contact selection

---

## 🧪 STEP 7: Testing the Features

### Test SMS Phishing Detection:
Paste this test message in SMS Scanner:
```
URGENT: Your SBI account has been suspended! 
Share your OTP immediately to reactivate. 
Click: bit.ly/sbi-verify-now
```
Expected: **CRITICAL risk (85+ score)**

### Test URL Scanner:
```
Bad URL:  http://192.168.1.1/hdfc-login.xyz
Good URL: https://www.hdfc.com
```

### Test SOS:
1. Open Kavalan Guardian
2. Add your phone number as emergency contact
3. Tap SOS → Wait 5 seconds → Alert sent

### Test Shake-to-SOS:
- Shake your phone vigorously 3 times
- Guardian activity should launch automatically

---

## 🔧 Common Issues & Fixes

| Issue | Solution |
|-------|----------|
| `google-services.json not found` | Download from Firebase Console, place in `app/` folder |
| `Gradle sync failed` | Check internet, update Android Studio |
| `SMS not reading` | Grant SMS permission manually in Settings → App → Permissions |
| `Firebase Auth failed` | Enable Email/Password in Firebase Console |
| `Build error: compileSdk 34 not found` | SDK Manager → Install Android 14 SDK |
| `Foreground service crash` | Declare `android:foregroundServiceType="location"` in manifest |
| `QR scanner blank` | Grant Camera permission at runtime |

---

## 🔒 Production Checklist

Before releasing to Play Store:
- [ ] Change Firestore rules from test mode to production rules
- [ ] Enable ProGuard: `minifyEnabled true`
- [ ] Generate signed APK: Build → Generate Signed Bundle/APK
- [ ] Add SHA-1 fingerprint to Firebase (for Google Sign-In)
- [ ] Enable App Check in Firebase Console
- [ ] Test on multiple devices (API 24 to 34)
- [ ] Add Privacy Policy URL to Play Store listing

---

## 📊 Tech Stack Summary

| Component | Technology |
|-----------|------------|
| Language | Java (Android) |
| Min SDK | API 24 (Android 7) |
| Target SDK | API 34 (Android 14) |
| Auth | Firebase Authentication |
| Database | Firebase Firestore |
| Push Notifications | Firebase Cloud Messaging |
| Location | Google Play Services Location |
| QR Scanning | ZXing (journeyapps) |
| Charts | MPAndroidChart |
| HTTP | OkHttp3 + Retrofit2 |
| Background | Foreground Services |
| Sensors | SensorManager (Shake Detection) |
| Phishing Engine | Rule-based + Feature Scoring |

---

## 👩‍💻 Team: Women's Safety & Social Security
### Problem Statement: Cyber Safety Awareness & Phishing Detection

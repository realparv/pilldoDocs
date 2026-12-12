# Privacy Policy for Pill Do

**Effective Date:** December 12, 2026  
**Last Updated:** December 12, 2026  
**Developer:** Parv (`com.realparv.pilldo`)

---

## 1. Introduction

Welcome to **Pill Do** ("we", "our", or "us"). Your privacy is important to us. Pill Do is designed as an **offline-first** medication reminder, medicine tracker, and personal health companion. This Privacy Policy explains how information is handled when you use the Pill Do mobile application (the "App").

---

## 2. Information Stored Locally on Your Device

Pill Do stores your personal and health-related data **locally on your device** using an on-device SQLite database and encrypted local storage (`expo-secure-store`). We do **not** operate a central server that collects, stores, or sells your personal health records.

The data stored locally on your device may include:
- **Medication Information:** Medicine names, types (e.g., tablet, capsule, syrup), dosage presets, strength (`mg`/`ml`), schedules, reminder times, and inventory/stock counts.
- **Dose & Adherence History:** Records of taken, snoozed, or skipped doses and adherence analytics.
- **Health Diary & Mood Logs:** Blood pressure, blood glucose, weight, heart rate, BMI calculations, and 5-point mood tracking entries.
- **Rewards & App Preferences:** PillPoints wallet balance, streaks, voice/haptic settings, and theme preferences.

Because this data is stored locally on your device, **you have full control over it**. Uninstalling the App or clearing its app data from your device settings will permanently delete this locally stored information.

---

## 3. Third-Party Services & Network Requests

While Pill Do works offline for its core medication tracking and alarm features, the App uses the following third-party services when an internet connection is available:

### A. Google AdMob
Pill Do integrates **Google AdMob** (`react-native-google-mobile-ads`) to display Banner, Interstitial, Native, and Rewarded advertisements.
- Google AdMob may automatically collect and process certain information, including:
  - Device identifiers (such as Google Advertising ID)
  - IP address and general location (derived from IP)
  - Device type, operating system version, and app interaction/ad performance data
- For more information on how Google uses data from apps that use its services, please review [Google's Privacy & Terms](https://policies.google.com/technologies/partner-sites).
- You can manage or reset your Advertising ID and opt out of personalized advertising in your Android device settings (**Settings > Google > Ads**).

### B. Recipe Discovery (TheMealDB)
Pill Do includes a Healthy Food & Nutrition discovery feature that may fetch recipe information from **TheMealDB** over HTTPS when online (with a curated local fallback when offline). No personal health or medication data is sent to TheMealDB.

---

## 4. App Permissions

Pill Do requests only the permissions necessary to provide its core functionality:
- **`POST_NOTIFICATIONS`**: To display medication reminder notifications.
- **`SCHEDULE_EXACT_ALARM`**: To trigger exact-time medication alarms reliably.
- **`RECEIVE_BOOT_COMPLETED`**: To automatically reschedule your saved medication alarms after your device restarts.
- **`VIBRATE`**: To provide haptic and vibration feedback for reminders and interactions.
- **`USE_BIOMETRIC`**: To allow optional biometric authentication for securing access to the App on your device.
- **`INTERNET`**: To load advertisements via Google AdMob and fetch optional healthy recipes.

---

## 5. Data Sharing & Selling

We do **not** sell, rent, or trade your personal or health data to any third parties. Your medication and health diary records remain on your device.

---

## 6. Children's Privacy

Pill Do is not intended for use by children under the age of 13 (or the applicable age of digital consent in your jurisdiction) without parental or guardian supervision. We do not knowingly collect personal information from children.

---

## 7. Security

We use standard platform security mechanisms, including Android's app sandbox and `expo-secure-store` for sensitive local preferences. However, no method of electronic storage is 100% secure, and we encourage you to protect your device with a screen lock or biometric authentication.

---

## 8. Changes to This Privacy Policy

We may update this Privacy Policy from time to time. Any changes will be reflected by updating the "Last Updated" date at the top of this document. Continued use of the App after changes are posted constitutes acceptance of the updated policy.

---

## 9. Contact Us

If you have any questions or concerns about this Privacy Policy or Pill Do, please contact the developer:

- **Developer:** Parv
- **GitHub:** [https://github.com/realparv](https://github.com/realparv)

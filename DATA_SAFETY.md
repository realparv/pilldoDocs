# Google Play Data Safety & Permissions Guide

This document summarizes **Pill Do's** (`com.realparv.pilldo`) data handling and permissions for Google Play Console compliance.

---

## 1. Data Collection & Storage Summary

| Data Category | Collected by Developer Server? | Stored Locally on Device? | Shared with Third Parties? |
| :--- | :---: | :---: | :---: |
| **Medication & Schedule Data** | No | Yes (SQLite) | No |
| **Health Diary & Mood Logs** | No | Yes (SQLite) | No |
| **App Preferences & Rewards** | No | Yes (SQLite / SecureStore) | No |
| **Advertising ID / Device Info** | No | No | Yes (Google AdMob) |

---

## 2. Third-Party SDKs

- **Google AdMob (`react-native-google-mobile-ads`)**:
  - **Purpose:** Advertising or marketing (Banner, Interstitial, Native, Rewarded ads).
  - **Data types:** Device or other IDs (Advertising ID), Approximate location (via IP), App interactions / Diagnostics.
  - **Encrypted in transit:** Yes (HTTPS).

---

## 3. Android Permissions Declared

- `android.permission.POST_NOTIFICATIONS` — Medication reminder notifications.
- `android.permission.SCHEDULE_EXACT_ALARM` — Exact-time medication alarms.
- `android.permission.RECEIVE_BOOT_COMPLETED` — Reschedule alarms after device reboot.
- `android.permission.VIBRATE` — Haptic feedback and reminder vibration.
- `android.permission.USE_BIOMETRIC` — Optional biometric app lock.
- `android.permission.INTERNET` — Google AdMob ads and optional TheMealDB recipe lookup.

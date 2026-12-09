# Terms of Service — Solo Touring Camera Recorder

**Effective Date:** December 9, 2026  
**Application:** Solo Touring Camera Recorder (`com.github.amsatrio.solotouringcamera`)  
**Developer:** `amsatrio`  
**Contact:** `amsatrio.code@gmail.com`

---

## 1. Acceptance of Terms
By downloading, installing, or using **Solo Touring Camera Recorder** ("the App"), you agree to be bound by these Terms of Service ("Terms"). If you do not agree to these Terms, do not install or use the App.

---

## 2. Purpose of the App
**Solo Touring Camera Recorder** is an offline-first camera video recording utility for Android designed for solo motorcycle, bicycle, and road touring while the device screen is ON or OFF (such as on a handlebar mount, in a pocket, or inside a bag).

The App enables users to:
- Record video via a foreground service using CameraX with configurable quality, audio capture toggle, video codec, filename pattern (supporting date/time tokens such as `YYYY`, `MM`, `dd`, `HH`, `mm`, `ss`, and `YYYYMMDD_HHmmss`), and save location.
- Continue recording in the background or with the screen off using a foreground service, ongoing notification with a Stop action, and a partial wake lock.
- Save recordings to app-specific external storage (`getExternalFilesDir(DIRECTORY_MOVIES)/SoloTouring`), Android `MediaStore` (`Movies/SoloTouring` on supported Android versions), or a user-selected Storage Access Framework (SAF) folder.
- Browse, review, play back, and delete saved recordings using the built-in Media3 ExoPlayer interface.

---

## 3. Local Storage, Backups & User Responsibility
- **On-Device Storage:** All recordings, recording index entries, and configuration settings are stored locally on your device. **Solo Touring Camera Recorder** does not provide cloud storage, remote sync, or external backups.
- **Your Responsibility for Files & Backups:** You are solely responsible for managing available storage space and backing up important touring footage. Uninstalling the App, clearing app data/storage, or device loss/damage may permanently delete files stored in app-specific directories and remove entries from the local recording index.
- **File & Folder Management:** If you choose a custom SAF folder or `MediaStore` location, file access and persistence depend on your Android folder permissions and storage state. Removing external files directly may cause index entries in app-specific storage to be pruned when the index refreshes.

---

## 4. Acceptable Use & Road Safety Responsibility
You agree to use **Solo Touring Camera Recorder** only for lawful purposes and in compliance with all applicable traffic, road safety, privacy, and recording laws. You are solely responsible for how you mount, operate, and use your device while riding or driving, and you must not:
- Interact with your phone or adjust mounts/settings in a way that distracts you from riding, driving, or following local traffic and distracted-driving laws.
- Record private individuals, conversations, restricted areas, or copyrighted material where prohibited by law or third-party rights.
- Reverse engineer, decompile, disassemble, or attempt to extract source code from the App except to the extent permitted by applicable law.
- Modify, tamper with, or bypass security, permission, or integrity mechanisms of the App.

---

## 5. Permissions, Hardware & OS Limitations
- **System Permissions:** Camera recording requires runtime `CAMERA` permission. Optional audio capture requires `RECORD_AUDIO` and the audio setting enabled. Foreground notifications on Android 13 (API 33+) may request `POST_NOTIFICATIONS`, custom folder access uses SAF tree URI permissions, and background screen-off recording may prompt for battery-optimization exemption (`REQUEST_IGNORE_BATTERY_OPTIMIZATIONS`). Revoking permissions in Android settings may disable corresponding features or limit audio/background behavior.
- **Device, Camera & OS Limitations:** Supported resolutions, codecs, quality fallbacks, and recording duration depend on your device's camera hardware, encoders, storage speed, thermal throttling, battery state, and Android OS version. Android's background execution limits, OEM battery-saving policies, or lack of battery-optimization exemption may still suspend or stop background or screen-off recording.

---

## 6. Updates & Future Features
We may update, modify, or discontinue features of the App from time to time. Future releases may introduce new functionality or monetization—such as advertisements—which will be accompanied by updated disclosures, privacy notices, and applicable policies at the time of release.

---

## 7. Disclaimer of Warranties
To the maximum extent permitted by applicable law, **Solo Touring Camera Recorder** is provided on an **"AS IS"** and **"AS AVAILABLE"** basis without warranties of any kind, whether express, implied, or statutory, including implied warranties of merchantability, fitness for a particular purpose, uninterrupted recording, and non-infringement. Because continuous video recording on mobile hardware depends on camera drivers, thermal limits, power management, storage availability, and OS background rules, we do not warrant that recordings will be continuous, error-free, or compatible with every device.

---

## 8. Limitation of Liability
To the maximum extent permitted by applicable law, the developer shall not be liable for any indirect, incidental, special, consequential, or punitive damages, or any loss of recordings, data, trip footage, profits, or goodwill—nor for any accidents, traffic citations, equipment damage, or injuries arising out of device mounting or use while traveling—even if advised of the possibility of such damages.

---

## 9. Changes to These Terms
We may update these Terms from time to time. When we do, we will update the **Effective Date** at the top of this document. Continued use of **Solo Touring Camera Recorder** after updated Terms take effect constitutes acceptance of the revised Terms.

---

## 10. Contact Information
If you have questions about these Terms or need support for **Solo Touring Camera Recorder**, please contact us at:
- **Email / Support:** `amsatrio.code@gmail.com`
- **Developer:** `amsatrio`
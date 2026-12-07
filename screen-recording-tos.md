# Terms of Service — Screen Recorder

**Effective Date:** December 7, 2026  
**Application:** Screen Recorder (`com.github.amsatrio.screenrecorder`)  
**Developer:** `amsatrio`  
**Contact:** `amsatrio.code@gmail.com`

---

## 1. Acceptance of Terms
By downloading, installing, or using **Screen Recorder** ("the App"), you agree to be bound by these Terms of Service ("Terms"). If you do not agree to these Terms, do not install or use the App.

---

## 2. Purpose of the App
**Screen Recorder** is an offline-first screen and audio recording utility designed for capturing gameplay video and audio on Android devices.

The App enables users to:
- Record on-screen video using Android's `MediaProjection` framework with configurable resolution, frame rate, video/audio codecs, bitrate, and countdown delay.
- Capture audio using microphone input, internal game audio (`AudioPlaybackCapture` on Android 10 / API 29+ where supported by the target app), mixed audio, or silent capture.
- Control recording sessions via the main interface, ongoing notification controls, or optional floating overlay controls.
- Save recordings to app-specific storage, Android `MediaStore` (`Movies/GameRecordings`), or a user-selected Storage Access Framework (SAF) folder, and review, share/export, or delete recordings via the built-in Media3 player.

---

## 3. Local Storage, Backups & User Responsibility
- **On-Device Storage:** All recordings, metadata indexes, and configuration settings are stored locally on your device. **Screen Recorder** does not provide cloud backup or remote hosting.
- **Your Responsibility for Files & Backups:** You are solely responsible for managing available device storage space and backing up important video files. Uninstalling the App, clearing app storage, or device failure may permanently delete recordings stored in app-specific directories (`Android/data/...`) and remove the local recording index.
- **Third-Party Sharing:** When you share or export a recording using Android's share sheet, the file is transferred to external apps or services governed by their own terms and privacy policies.

---

## 4. Acceptable Use & Content Responsibility
You agree to use **Screen Recorder** only for lawful purposes and in compliance with all applicable laws, regulations, and third-party rights. You are solely responsible for the content you record, store, or share, and you must not:
- Record copyrighted, DRM-protected, confidential, or restricted content where prohibited by law or by the terms of the underlying game, app, or content provider.
- Record private communications, voices, or screens of other individuals without obtaining any consent required under applicable privacy and wiretapping/recording laws.
- Reverse engineer, decompile, disassemble, or attempt to extract source code from the App except to the extent permitted by applicable law.
- Modify, tamper with, or bypass security, permission, or integrity mechanisms of the App.

---

## 5. Permissions, Hardware & OS Limitations
- **System Permissions:** Recording requires explicit per-session screen capture consent (`MediaProjection`) and, depending on your settings, runtime permissions for microphone/audio (`RECORD_AUDIO`), notifications (`POST_NOTIFICATIONS`), floating overlay (`SYSTEM_ALERT_WINDOW`), folder access (SAF), and battery-optimization exemption. You may revoke permissions at any time in your Android settings, which may disable dependent features.
- **Device & Game Compatibility:** Supported resolutions, frame rates (such as 30/60/90/120 fps), bitrates, and codecs depend on your device's hardware encoders and Android OS version. Furthermore, Android prevents internal audio capture (`AudioPlaybackCapture`) for apps or games that explicitly opt out of playback capture, and DRM-protected screens may appear blank/black as enforced by the operating system.

---

## 6. Updates & Future Features
We may update, modify, or discontinue features of the App from time to time. Future releases may introduce new functionality or monetization—such as advertisements—which will be accompanied by updated disclosures, privacy notices, and applicable policies at the time of release.

---

## 7. Disclaimer of Warranties
To the maximum extent permitted by applicable law, **Screen Recorder** is provided on an **"AS IS"** and **"AS AVAILABLE"** basis without warranties of any kind, whether express, implied, or statutory, including implied warranties of merchantability, fitness for a particular purpose, uninterrupted capture, and non-infringement. Because screen recording relies heavily on device hardware encoders, available memory, thermal limits, and OS background management, we do not warrant that recordings will never be interrupted or that the App will be compatible with every device or game.

---

## 8. Limitation of Liability
To the maximum extent permitted by applicable law, the developer shall not be liable for any indirect, incidental, special, consequential, or punitive damages, or any loss of recordings, data, gameplay progress, profits, or goodwill arising out of or related to your use of or inability to use the App, even if advised of the possibility of such damages.

---

## 9. Changes to These Terms
We may update these Terms from time to time. When we do, we will update the **Effective Date** at the top of this document. Continued use of **Screen Recorder** after updated Terms take effect constitutes acceptance of the revised Terms.

---

## 10. Contact Information
If you have questions about these Terms or need support for **Screen Recorder**, please contact us at:
- **Email / Support:** `amsatrio.code@gmail.com`
- **Developer:** `amsatrio`
# Privacy Policy — Screen Recorder

**Last Updated:** December 7, 2026

**amsatrio** ("we," "our," or "us") built the **Screen Recorder** (`com.github.amsatrio.screenrecorder`) app as a Free application. This Privacy Policy explains how we handle, store, and protect your information when you use our mobile application on Google Play.

This policy is prepared in compliance with Google Play Developer Program Policies and the laws of the Republic of Indonesia, including **Law No. 27 of 2022 on Personal Data Protection (UU PDP)**.

By downloading, accessing, or using **Screen Recorder**, you consent to the practices described in this Privacy Policy.

---

## 1. Personal Data We Collect

**Screen Recorder** is an offline-first utility. We do **not** require user registration, and we do **not** operate external servers that collect, transmit, or store your screen recordings, audio, or personal data.

### A. Information You Provide & Create Locally
- **Screen Recordings & Audio:** Video captures, internal game audio, and microphone recordings you initiate are processed and stored strictly locally on your device in your configured save location (app-specific storage, Android MediaStore `Movies/GameRecordings`, or a user-selected Storage Access Framework folder).
- **App Settings & Index:** Recording configurations (resolution, frame rate, bitrate, audio source, codec, filename patterns) and recording index metadata are stored locally on your device via Android DataStore.
- **Support Communications:** If you contact us directly via email (`amsatrio.code@gmail.com`), we receive your email address and the contents of your message solely to respond to your inquiry.

### B. Information Collected Automatically
- **Screen Recorder** does **not** include third-party analytics, crash-reporting SDKs, or advertising trackers that automatically harvest device identifiers, IP addresses, or usage telemetry.

### C. Device Permissions & System Access
To perform screen and audio recording, the App requests the following Android permissions and system consents only when needed:
- **Screen Capture Consent (`MediaProjection`):** Requested each session via the standard Android system dialog to capture on-screen gameplay and display frames.
- **Microphone & Internal Audio (`RECORD_AUDIO`):** Requested at runtime only when you enable microphone recording or internal game audio capture (`AudioPlaybackCapture` on Android 10 / API 29+).
- **Storage & Media Access (`READ_MEDIA_VIDEO` / legacy `READ_EXTERNAL_STORAGE` & `WRITE_EXTERNAL_STORAGE` / Storage Access Framework):** Used to save finalized MP4 recordings, read video metadata, and list or play back saved recordings.
- **Notifications (`POST_NOTIFICATIONS` on Android 13+):** Used to display the required ongoing foreground service notification with elapsed recording time and quick Stop controls while recording.
- **Display Over Other Apps (`SYSTEM_ALERT_WINDOW`):** Optional permission requested only if you enable floating overlay record/pause controls while gaming.
- **Foreground Service & Wake Lock (`FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_MEDIA_PROJECTION`, `FOREGROUND_SERVICE_MICROPHONE`, `WAKE_LOCK`, `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS`):** Used to keep active screen/audio capture reliable in the background during gameplay without premature system termination.

---

## 2. Purpose of Data Processing

All media capture and local data processing occur exclusively on your device strictly for the following purposes:
1. To capture, encode, save, list, play back, export, and delete your gameplay video and audio recordings.
2. To persist your recording preferences and file index locally across sessions.
3. To respond to your support requests or feedback when you contact us directly.
4. To comply with applicable legal obligations under Indonesian law.

---

## 3. Third-Party Services & SDKs

**Screen Recorder** does **not** integrate third-party advertising networks, analytics SDKs, or cloud storage SDKs.

- **System & Platform Components:** The App is distributed through Google Play and relies on standard Android OS APIs (such as `MediaProjection`, `MediaRecorder`, `MediaCodec`, `AudioRecord`, Media3 `ExoPlayer`, and Android DataStore). Google Play may collect standard platform-level diagnostic or download metrics governed by the [Google Play Services Privacy Policy](https://policies.google.com/privacy).
- **External Sharing:** When you use the share/export feature in the Playback screen, your selected recording is passed via Android's system share sheet (`FileProvider` or content URI) to the third-party app you explicitly choose.

---

## 4. Data Sharing and International Transfers

We do **not** sell, rent, transmit, or share your recordings or personal data with third parties.

- Because **Screen Recorder** operates locally on your device without backend servers, your recordings and settings remain under your direct control on your device unless you manually share or export them to another service.
- If you email us for support, your correspondence is processed through our email provider in accordance with applicable safeguards under UU PDP.

---

## 5. Data Retention and Deletion

We do not retain copies of your recordings or personal data on external servers.

### How to Delete Your Data
You have full control over all data created by **Screen Recorder** and can delete it at any time:
- **Individual Recordings:** Delete any recording directly within the App's Playback screen or through your device's file manager.
- **All App Data & Settings:** Clear the App's storage/data in your Android **Settings > Apps > Screen Recorder > Storage**, or uninstall the App (note that files saved to public `MediaStore` or a custom SAF folder remain in your chosen storage location until you delete them).
- **Support Emails:** To request deletion of prior email support correspondence, send an email to `amsatrio.code@gmail.com` with the subject line `"Data Deletion Request - Screen Recorder"`. We will verify and process your request within 14 working days.

---

## 6. Your Rights Under Indonesian Law (UU PDP)

As a Personal Data Subject under **Law No. 27 of 2022 (UU PDP)**, you have the right to:
- **Information & Access:** Obtain clarity on our identity, legal basis, and access any personal data held about you.
- **Rectification:** Complete, update, or correct inaccurate personal data.
- **Erasure:** Request termination of processing, deletion, and/or destruction of your personal data.
- **Withdraw Consent:** Withdraw your consent or revoke Android runtime permissions (such as microphone, overlay, or folder access) at any time in your device settings.
- **Data Portability:** Export or transfer your recorded MP4 files directly from your device storage at any time.

To exercise any of these rights regarding support communications, please contact us using the details in Section 10.

---

## 7. Data Security

Because **Screen Recorder** stores recordings and preferences locally on your device rather than transmitting them over the internet, your files are protected by Android's application sandboxing, scoped storage permissions, and your device's lock-screen/encryption security. Temporary in-progress recordings in app cache are finalized and moved cleanly upon stopping a session.

---

## 8. Children's Privacy

**Screen Recorder** is intended for general audiences and does not knowingly collect personal data from children under the age of 13 (or the applicable age of digital consent in Indonesia without verifiable parental consent). Because the App does not collect personal information online, no child's personal data is transmitted to us. If you believe a child has sent us personal data via email, please contact us immediately so we can delete it.

---

## 9. Changes to This Privacy Policy

We may update this Privacy Policy from time to time (for example, if new features or permissions are added in future releases). Any changes will be posted with an updated **"Last Updated"** date. Continued use of **Screen Recorder** after changes take effect constitutes your acceptance of the revised policy.

---

## 10. Contact Us (Data Protection Contact)

If you have questions, requests, or complaints regarding this Privacy Policy or your personal data, please contact:

- **Developer / Entity Name:** `amsatrio`
- **Email:** `amsatrio.code@gmail.com`
- **Address:** Jakarta, Indonesia
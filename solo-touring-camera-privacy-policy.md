# Privacy Policy — Solo Touring Camera Recorder

**Last Updated:** [Date, e.g., December 1, 2026]

**amsatrio** ("we," "our," or "us") provides the **Solo Touring Camera Recorder** mobile application ("[App Name]") on Google Play. This Privacy Policy explains how personal data and device media are handled when you use the app, including while recording video with your screen on or off.

This policy is prepared in alignment with Google Play Developer Program Policies and the laws of the Republic of Indonesia, including **Law No. 27 of 2022 on Personal Data Protection (UU PDP)**.

---

## 1. Camera, Microphone, and Media Data

**Solo Touring Camera Recorder** is designed for local touring video capture. Unless you explicitly enable third-party analytics, crash reporting, or cloud/sharing features, your video and audio recordings are stored locally on your device.

### A. Data Processed on Your Device
* **Video Recordings:** Captured via the camera (`CAMERA` permission) at your selected resolution and format/codec (e.g., MP4 / H.264 / HEVC).
* **Audio Recordings (Optional):** Captured via the microphone (`RECORD_AUDIO` permission) only when the **Include Audio** setting is enabled.
* **Recording Metadata & Configuration:** File names (such as your custom prefix and timestamp), recording dates, durations, resolutions, file sizes, and app settings stored locally via Jetpack DataStore.

### B. Where Recordings Are Saved
Depending on your **File Save Path / Storage Location** setting, recordings may be saved to:
* App-specific storage,
* Shared media storage (`Movies/SoloTouring` via `MediaStore`), or
* A folder you choose via the Android Storage Access Framework (`OpenDocumentTree`).

> **Third-Party Bystanders & Public Spaces:** When recording rides on public roads, you are responsible for complying with applicable local laws and privacy norms regarding recording people, license plates, or private property.

---

## 2. Background & Screen-Off Recording

To let you record uninterrupted while mounted on a handlebar/dashboard or carried in a bag/pocket with the screen turned off, **Solo Touring Camera Recorder** runs video/audio capture inside an Android **Foreground Service** (`FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_CAMERA`, and—when audio is enabled—`FOREGROUND_SERVICE_MICROPHONE`) with a persistent status notification (`POST_NOTIFICATIONS` on Android 13+).

* Recording only runs when you initiate it (or according to explicit controls you trigger) and stops when you stop it, encounter an error, or dismiss/stop the recording service.
* Recordings remain on your device unless you play, share, export, or delete them.

---

## 3. Diagnostic, Analytics, or Advertising Data (If Enabled)

* **Core Local Mode:** If your build includes no analytics, crash-reporting, or ad SDKs, we do not collect telemetry or advertising identifiers.
* **Optional Third-Party SDKs:** If you integrate third-party services in a release build—such as [Google Analytics for Firebase](https://firebase.google.com/support/privacy), [Firebase Crashlytics](https://firebase.google.com/support/privacy/), or [AdMob](https://support.google.com/admob/answer/6128543)—those SDKs may process technical diagnostics, crash logs, or device/advertising identifiers under their respective privacy policies. *(Remove any SDKs not present in your app.)*

---

## 4. How We Use Data & Sharing

We do **not** sell your personal data or touring videos.

* **App Functionality:** Camera, microphone, storage, and foreground service access are used solely to record, store, list, play back, share, or delete your touring videos and save your preferences.
* **Sharing:** Video files leave your device only when you explicitly choose to share or export them (for example, via the Android share sheet or a cloud/file app you select).
* **Legal Compliance:** We may disclose information if required by applicable Indonesian law, valid court order, or authorized government request.

---

## 5. Data Retention and Deletion

* **Local Control:** Your recordings and settings stay on your device until you delete them in the app, remove them through your device's file/gallery manager, or uninstall the app (note: files saved in shared `MediaStore` or custom SAF folders may remain until manually deleted).
* **Support & Deletion Requests:** If you contact us by email and want us to delete support correspondence or any account/server data (if applicable), email **[support@yourdomain.com]** with the subject `"Data Deletion Request - Solo Touring Camera Recorder"`. We respond within **[e.g., 14 / 30]** working days.

---

## 6. Your Rights Under Indonesian Law (UU PDP)

Under **Law No. 27 of 2022 on Personal Data Protection (UU PDP)**, you have the right to:
* Request information about and access personal data we process,
* Request correction or updating of inaccurate personal data,
* Request deletion or destruction of personal data where applicable,
* Withdraw consent to processing or revoke runtime permissions (`CAMERA`, `RECORD_AUDIO`, `POST_NOTIFICATIONS`, or media access) anytime in your Android device settings, and
* Exercise data portability where applicable.

---

## 7. Security

We rely on Android's application sandbox, scoped storage / SAF boundaries, and standard OS security controls to protect locally stored files and preferences. Because no device or storage medium is completely immune to hardware failure, theft, or unauthorized access, keep your device lock screen and backups secured.

---

## 8. Children's Privacy

This app is not directed to children under 13 (or the applicable age of digital consent in Indonesia without verifiable parental consent), and we do not knowingly collect personal information from children.

---

## 9. Changes to This Privacy Policy

We may update this Privacy Policy when adding features, changing storage/SDK behavior, or updating legal details. Changes take effect when posted with a revised **Last Updated** date.

---

## 10. Contact Us

For questions or requests regarding this Privacy Policy or data protection:

* **Developer / Entity Name: amsatrio** [Your Name or PT / CV Name]
* **Email: amsatrio.code@gmail.com** [support@yourdomain.com]
* **Location: East Jakarta** [City, Province, Indonesia — e.g., South Jakarta, Jakarta, Indonesia]
* **Website:** [https://yourdomain.com]
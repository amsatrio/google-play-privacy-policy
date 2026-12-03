# Privacy Policy for KasirFresh

**Last Updated:** December 3, 2026

**amsatrio** ("we," "our," or "us") built **KasirFresh** (`com.github.amsatrio.kasirfresh`) as an offline-first Point-of-Sale (POS) and cashier application for grocery stores, fresh produce markets, minimarkets, and neighborhood shops (*toko* / *warung*). This Privacy Policy explains how data is handled when you use our mobile application on Google Play.

This policy is prepared in compliance with Google Play Developer Program Policies and the laws of the Republic of Indonesia, including **Law No. 27 of 2022 on Personal Data Protection (UU PDP)**.

By downloading, accessing, or using **KasirFresh**, you consent to the practices described in this Privacy Policy.

---

## 1. Data Architecture & Local-First Storage

**KasirFresh operates offline-first.** We do **not** require user registration, accounts, or cloud sign-in, and we do **not** collect, transmit, or store your business or customer records on external servers operated by us.

All business, inventory, and customer data entered into **KasirFresh** is stored locally in an on-device SQLite database and app-private storage (`filesDir` / `SharedPreferences`) on your Android device.

---

## 2. Information Processed on Your Device

Depending on how you use **KasirFresh**, the application processes and stores the following data locally on your device:

### A. Store & Business Data You Enter
- **Store Profile & Settings:** Store name, receipt header/footer text, currency preference, and language settings.
- **Inventory & Sales Records:** Product names, SKUs/barcodes, categories, pricing, stock levels, sales receipts, payment methods (Cash, Transfer, Installment), and installment repayment ledgers.
- **Customer Records (Personal Data):** Customer names, phone numbers, addresses, notes, and purchase/installment histories that you choose to record in the Customer Management feature. *(Note: When using this feature to record customer details, you act as the Data Controller for your customers' personal data and are responsible for handling it in compliance with applicable privacy laws, including UU PDP.)*
- **Media & Attachments:** Optional product photos and proof-of-transfer images captured or selected during checkout and installment repayments.

### B. Device Permissions
**KasirFresh** only requests device permissions strictly necessary to support specific features when you trigger them:
- **Camera (`CAMERA`):** Used on demand to capture photos of transfer payment confirmations or item images. Temporary files from canceled captures are automatically deleted.
- **Photos / Media Picker:** Used when you choose to attach an existing transfer-proof image or item photo from your device gallery.
- **Bluetooth / Nearby Devices (if applicable):** Used solely to connect and send receipt print jobs to local ESC/POS thermal printers.

### C. Automatically Collected Data
- **KasirFresh** does **not** include advertising SDKs, behavioral trackers, or third-party analytics SDKs that harvest personal data or Android Advertising IDs.
- Basic, anonymized installation and crash diagnostics may be collected by **Google Play Services** in accordance with Google's standard platform policies if you have opted into diagnostics on your Android device.

---

## 3. How Data Is Used

Data stored in **KasirFresh** is processed locally on your device exclusively to:
1. Process POS checkouts, calculate totals/change, and track inventory stock.
2. Manage customer profiles and track installment balances and repayment histories.
3. Generate digital or printed receipts via Android `PrintManager` or local ESC/POS thermal printers.
4. Export or import local database backups (SQLite, CSV, or JSON) initiated directly by you.

---

## 4. Data Sharing & External Actions

We do **not** sell, rent, or transmit your data to third parties. Data leaves your device **only** when you explicitly initiate an action:
- **Sharing Receipts & Proofs:** When you tap **Share** on a receipt or view a transfer proof, **KasirFresh** uses Android's secure `FileProvider` and standard share sheet (`Intent.ACTION_SEND`) to pass the selected file or text to the third-party app you choose (e.g., WhatsApp, email, or messaging apps).
- **Backups & Exports:** When you export your database or reports (SQLite/CSV/JSON), the exported file is saved to or shared with the destination you select.
- **Legal Compliance:** If you contact us directly for support, we will only use the information you provide to resolve your inquiry, unless disclosure is required by Indonesian law.

---

## 5. Data Retention, Backup & Deletion

Because **KasirFresh** stores all data locally on your device and does not maintain user accounts on external servers, **you have direct, immediate control over retention and deletion**:
- **Individual Records:** You can edit or delete customer profiles, archive items, or remove records directly within the app at any time.
- **Complete Deletion:** You can permanently erase all app data, databases, and stored transfer-proof photos at any time by clearing the app's storage in **Android Settings > Apps > KasirFresh > Storage > Clear Data**, or by uninstalling **KasirFresh** from your device.
- **Backups:** Any manual backups (SQLite, CSV, or JSON) you export outside the app remain under your control and are not automatically deleted when uninstalling the app.

---

## 6. Your Rights Under Indonesian Law (UU PDP)

Under **Law No. 27 of 2022 on Personal Data Protection (UU PDP)**, Personal Data Subjects hold rights to information, access, rectification, erasure, withdrawal of consent, and data portability.

- For **app data stored on your device**, you can directly access, correct, export (portability), and delete all records inside **KasirFresh** or via your Android device settings.
- For any **support communications** sent directly to us, you may request access, correction, or deletion by contacting us using the details in Section 9.

---

## 7. Data Security

**KasirFresh** protects your local data using standard Android application sandboxing:
- Database files and captured transfer-proof photos are stored in app-private internal storage directories (`filesDir`), isolated from unauthorized apps.
- Temporary files are shared with external apps exclusively via Android `FileProvider` with temporary read-only URI permissions (`FLAG_GRANT_READ_URI_PERMISSION`) rather than exposed `file://` paths.
- Because data resides locally on your device, we strongly recommend securing your device with a screen lock/PIN and maintaining regular encrypted or secure local backups.

---

## 8. Children's Privacy

**KasirFresh** is a commercial point-of-sale tool intended for business operators and store staff, and is not directed at children under the age of 13. We do not knowingly collect personal data from children.

---

## 9. Changes to This Privacy Policy

We may update this Privacy Policy from time to time to reflect app updates or legal requirements. Any changes will be posted on this page with an updated **"Last Updated"** date. Continued use of **KasirFresh** after changes take effect constitutes acceptance of the updated policy.

---

## 10. Contact Us

If you have questions, requests, or feedback regarding this Privacy Policy or **KasirFresh**, please contact:

- **Developer / Entity Name: amsatrio** [Your Name or PT / CV Name]
- **Email: amsatrio.code@gmail.com** [support@yourdomain.com]
- **Address: East Jakarta** [City, Province, Indonesia — e.g., Jakarta, Indonesia]
- **Website / Repository:** [https://yourdomain.com or GitHub URL]
# Privacy Policy

**MultiTools Lite**
**Developer:** ALG Software (algsoft.net.tr)
**Contact:** info@algsoft.net.tr
**Effective Date:** March 17, 2026
**Last Updated:** March 17, 2026

---

## 1. Introduction

This Privacy Policy explains how **MultiTools Lite** ("the App", "we", "our") collects, uses, and protects information when you use our Android application. We are committed to protecting your privacy and complying with Google Play Store policies and applicable data protection regulations.

By downloading and using MultiTools Lite, you agree to the terms outlined in this Privacy Policy.

---

## 2. Information We Collect

### 2.1 Information We Do NOT Collect

- We do **not** collect personal identification information (name, email, phone number)
- We do **not** require user registration or account creation
- We do **not** collect or store passwords, financial information, or payment details
- We do **not** use analytics SDKs (such as Firebase Analytics, Crashlytics, Adjust, or similar)
- We do **not** track user behavior, browsing history, or app usage patterns
- We do **not** collect device identifiers for tracking purposes
- We do **not** sell, trade, or share personal data with third parties

### 2.2 Information Collected Automatically

#### Advertising Data (Google AdMob)

The App uses **Google AdMob** to display advertisements. Google AdMob may automatically collect certain information to serve relevant ads, including:

- Advertising ID (can be reset or opted out via device settings)
- IP address (for approximate location-based ad targeting)
- Device information (model, OS version, screen size)
- Ad interaction data (impressions, clicks)

This data is collected and processed by Google in accordance with [Google's Privacy Policy](https://policies.google.com/privacy). You can opt out of personalized advertising through your device's **Settings > Google > Ads > Opt out of Ads Personalization**.

#### Network Information (Tool-Specific)

Certain tools in the App make network requests solely to provide their functionality:

| Tool | Service | Data Sent | Purpose |
|------|---------|-----------|---------|
| IP Details | ip-api.com | Queried IP address | IP geolocation lookup |
| IP Details | api.ipify.org | None (GET request) | Retrieve your public IP address |
| Announcements | algsoft.net.tr | None (GET request) | Fetch in-app announcements |

- These requests are made **only when you actively use the relevant tool**
- No personal data is sent alongside these requests
- The IP geolocation service (ip-api.com) uses HTTP; data transmitted is limited to the IP address you choose to query
- No data from these services is stored permanently on the device or on our servers

### 2.3 Locally Stored Data

The App stores minimal data locally on your device using Android SharedPreferences:

- **UI preference:** Whether Pro tool cards are hidden or visible on the main screen
- **Permission status:** Whether the permission explanation dialog has been shown

This data:
- Never leaves your device
- Is automatically deleted when you uninstall the App
- Contains no personal or sensitive information

---

## 3. Permissions

MultiTools Lite requests the following Android permissions. Each permission is used solely for the stated purpose and is never used for background data collection, tracking, or surveillance.

### 3.1 Network & Connectivity

| Permission | Purpose |
|------------|---------|
| `INTERNET` | Required for IP Details tool, DNS Lookup, Port Scanner, in-app announcements, and ad delivery |
| `ACCESS_NETWORK_STATE` | Detect whether the device has an active network connection before making requests |
| `ACCESS_WIFI_STATE` | Read Wi-Fi network information for the Wi-Fi Analyzer tool (Pro) |
| `CHANGE_WIFI_STATE` | Trigger Wi-Fi scans for the Wi-Fi Analyzer tool (Pro) |
| `NEARBY_WIFI_DEVICES` | Android 13+ requirement for Wi-Fi scanning; flagged with `neverForLocation` — not used to derive location |

### 3.2 Location

| Permission | Purpose |
|------------|---------|
| `ACCESS_FINE_LOCATION` | Required by Android for Wi-Fi and Bluetooth scanning APIs on Android 12 and below; used only for network analysis tools |
| `ACCESS_COARSE_LOCATION` | Required by Android for Wi-Fi scanning on older API levels; used only for network analysis tools |

> **Important:** Location permissions are required by the Android operating system to perform Wi-Fi and Bluetooth scans. The App does **not** track your geographic location, does **not** store location data, and does **not** send location data to any server. On Android 13+, the `NEARBY_WIFI_DEVICES` permission with `neverForLocation` flag is used instead.

### 3.3 Camera

| Permission | Purpose |
|------------|---------|
| `CAMERA` | Used exclusively by the QR Code Scanner tool to scan QR codes and barcodes in real-time |

- Camera access is requested only when you open the QR Scanner tool
- No photos or videos are captured or stored
- No camera data is transmitted to any server
- Camera access can be revoked at any time via device settings

### 3.4 Phone & Device

| Permission | Purpose |
|------------|---------|
| `READ_PHONE_STATE` | Read cellular signal strength information for the RF Analyzer tool (Pro) |
| `VIBRATE` | Provide haptic feedback (short vibration) on button presses for improved user experience |

### 3.5 Bluetooth

| Permission | Purpose |
|------------|---------|
| `BLUETOOTH` (Android 11 and below) | Legacy Bluetooth access for RF signal analysis (Pro) |
| `BLUETOOTH_SCAN` (Android 12+) | Passive Bluetooth scanning for RF analysis; flagged with `neverForLocation` |
| `BLUETOOTH_CONNECT` (Android 12+) | Read Bluetooth device information for RF analysis (Pro) |

### 3.6 Hardware Features (Optional)

| Feature | Required | Purpose |
|---------|----------|---------|
| `android.hardware.bluetooth_le` | No | Bluetooth Low Energy for RF Analyzer (Pro) |
| `android.hardware.sensor.magnetic_field` | No | Magnetometer sensor for EMF Detector (Pro) |

These features are declared as **not required** — the App can be installed and used on devices without these hardware components.

---

## 4. Advertising

### 4.1 Ad Types

MultiTools Lite displays the following ad formats through **Google AdMob**:

- **App Open Ads:** Displayed when the App returns to the foreground
- **Interstitial Ads:** Displayed periodically between tool navigation

### 4.2 Ad Personalization

- Ads may be personalized based on data collected by Google AdMob
- You can opt out of personalized ads via: **Settings > Google > Ads > Opt out of Ads Personalization**
- Even without personalization, non-personalized (contextual) ads will still be shown
- We do not have access to your personal advertising data; this is managed entirely by Google

### 4.3 Ad-Related Data Processing

All ad-related data collection and processing is performed by Google AdMob under [Google's Privacy Policy](https://policies.google.com/privacy) and [Google's Advertising Policy](https://support.google.com/admob/answer/6128543).

---

## 5. Pro Version & In-App Purchases

### 5.1 Free vs. Pro Tools

MultiTools Lite is a **free** application. The following tools are available exclusively in the **Pro version** (MultiTools), which is a separate application available on Google Play:

| Pro Tool | Description |
|----------|-------------|
| Wi-Fi Analyzer | Detailed Wi-Fi network analysis and signal strength |
| Lux Meter | Ambient light intensity measurement using the light sensor |
| EMF Detector | Electromagnetic field detection using the magnetometer |
| NCV Detector | Non-contact voltage detection simulation |
| Vibration Analyzer | Vibration measurement using the accelerometer |
| RF Analyzer | RF signal and interference analysis |

### 5.2 Upgrade Process

- Tapping a Pro tool in the Lite version displays an information screen with a link to the Pro version on Google Play
- No in-app purchases are made within MultiTools Lite
- The upgrade process redirects to the Google Play Store, which is governed by Google's terms of service

---

## 6. Data Security

### 6.1 Encryption Tool (Crypto Vault)

The App includes a text encryption/decryption tool (Crypto Vault) that uses **AES-256 encryption**:

- All encryption and decryption operations are performed **locally on your device**
- Encrypted/decrypted text is never transmitted to any server
- Users may provide their own encryption key, or use the built-in default key
- We recommend using a strong, unique custom key for sensitive data
- The App does not store your encryption keys

### 6.2 Data Transmission Security

- All network connections (except ip-api.com which does not support HTTPS on its free tier) use **HTTPS encryption**
- The ip-api.com service uses HTTP; only the IP address you choose to query is transmitted
- No sensitive personal data is transmitted over the network

### 6.3 Local Data Security

- The App does not use databases or store sensitive data locally
- SharedPreferences stores only non-sensitive UI preferences
- All local data is sandboxed within the App's private storage

---

## 7. Children's Privacy

MultiTools Lite is **not directed at children under the age of 13**. We do not knowingly collect personal information from children. The App contains advertisements served by Google AdMob, which may collect data as described in Section 4. If you believe a child has provided personal information through the App, please contact us at **info@algsoft.net.tr** so we can take appropriate action.

---

## 8. Third-Party Services

The App integrates the following third-party services:

| Service | Provider | Purpose | Privacy Policy |
|---------|----------|---------|----------------|
| Google AdMob | Google LLC | Advertising | [Google Privacy Policy](https://policies.google.com/privacy) |
| ip-api.com | ip-api | IP geolocation data | [ip-api Privacy](https://ip-api.com/docs/legal) |
| api.ipify.org | ipify | Public IP detection | [ipify](https://www.ipify.org/) |
| ZXing | journeyapps | QR/Barcode scanning | Open-source (Apache 2.0) — no data collection |

We are not responsible for the privacy practices of third-party services. We encourage you to review their respective privacy policies.

---

## 9. Data Retention

- **Local data:** Retained until the App is uninstalled or data is cleared via device settings
- **Advertising data:** Managed by Google AdMob according to Google's data retention policies
- **Network requests:** No data from network requests is stored by the App; responses are displayed and discarded when you navigate away

---

## 10. Your Rights

You have the following rights regarding your data:

- **Opt out of personalized ads:** Settings > Google > Ads > Opt out of Ads Personalization
- **Revoke permissions:** Settings > Apps > MultiTools Lite > Permissions
- **Delete all local data:** Settings > Apps > MultiTools Lite > Storage > Clear Data
- **Uninstall:** Removing the App deletes all locally stored data
- **Reset Advertising ID:** Settings > Google > Ads > Reset advertising ID
- **Contact us:** For any privacy-related requests, email **info@algsoft.net.tr**

---

## 11. Clipboard Access

Certain tools provide a "Copy" button that writes results to the system clipboard:

- IP Details (copy IP address)
- DNS Lookup (copy resolved addresses)
- Password Generator (copy generated password)
- Terminal Commands (copy command text)
- Crypto Vault (copy encrypted/decrypted text)

Clipboard access occurs **only when you explicitly tap the Copy button**. The App does not read or monitor the clipboard in the background.

---

## 12. Sensor Access

Some tools in the App access hardware sensors **only while the tool is actively open**:

| Sensor | Tool | Purpose |
|--------|------|---------|
| Light Sensor | Lux Meter (Pro) | Measure ambient light intensity |
| Magnetometer | EMF Detector (Pro) | Detect electromagnetic fields |
| Accelerometer | Vibration Analyzer (Pro), NCV Detector (Pro) | Measure vibration and motion |
| Temperature Sensor | Thermal Monitor | Display battery and CPU temperature |

- Sensor data is processed locally and displayed in real-time
- No sensor data is stored, recorded, or transmitted
- Sensor access stops immediately when you leave the tool

---

## 13. Changes to This Privacy Policy

We may update this Privacy Policy from time to time. Changes will be posted on this page with an updated "Last Updated" date. We recommend reviewing this page periodically. Continued use of the App after changes constitutes acceptance of the updated Privacy Policy.

---

## 14. Open Source Libraries

MultiTools Lite uses the following open-source libraries:

| Library | License |
|---------|---------|
| AndroidX (AppCompat, Core KTX, Navigation, Lifecycle, CardView, ConstraintLayout) | Apache 2.0 |
| Material Components for Android | Apache 2.0 |
| ZXing Android Embedded | Apache 2.0 |
| Retrofit / OkHttp | Apache 2.0 |
| Gson | Apache 2.0 |
| Jsoup | MIT |
| MPAndroidChart | Apache 2.0 |
| Lottie | Apache 2.0 |
| Kotlin Coroutines | Apache 2.0 |

---

## 15. Contact Us

If you have any questions, concerns, or requests regarding this Privacy Policy or your data, please contact us:

- **Email:** info@algsoft.net.tr
- **Website:** [https://algsoft.net.tr](https://algsoft.net.tr)
- **Developer:** ALG Software

---

*This privacy policy is compliant with Google Play Store requirements and is effective as of March 17, 2026.*

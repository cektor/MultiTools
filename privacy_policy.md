# Privacy Policy — MultiTools

**Effective Date:** 2024-01-01
**Last Updated:** 2024-01-01
**Developer:** Senior Android Developer & UI/UX Designer
**Package Name:** `com.alg.multitools`
**Platform:** Android (Google Play)

---

## 1. Overview

**MultiTools** is a professional-grade Android toolkit designed for computer technicians and IT professionals. It provides 20 on-device utilities — including network diagnostics, hardware reference guides, sensor-based measurements, and security tools — all within a single, neon-themed dark-mode application.

This Privacy Policy explains clearly and completely what data MultiTools accesses, why it accesses it, and what it does (and does not do) with that data.

---

## 2. Our Core Privacy Commitment

> **MultiTools does not collect, store, transmit, sell, share, or process any personal data.**

- ✅ No user accounts or registration required
- ✅ No analytics or crash-reporting SDKs
- ✅ No advertising networks or tracking libraries
- ✅ No data is sent to any server owned or operated by the developer
- ✅ No device identifiers, advertising IDs, or fingerprints are read or stored
- ✅ All tool operations run entirely on-device

---

## 3. What the App Does

MultiTools bundles 20 independent utilities into one application:

| # | Tool | Description |
|---|------|-------------|
| 1 | 💾 Unit Converter | Converts storage units (Byte, KB, MB, GB, TB) in both 1000-base and 1024-base |
| 2 | 🌐 IP / Subnet Calculator | Calculates network address, broadcast, host range, and CIDR notation |
| 3 | 🔊 Motherboard Beep Codes | Reference guide for 20+ POST beep codes across major BIOS vendors |
| 4 | 🔌 RJ45 Cable Diagram | Visual wiring guide for T568A and T568B standards |
| 5 | 📺 Dead Pixel Test | Full-screen solid-color test across 8 colors to detect dead/stuck pixels |
| 6 | 📡 Wi-Fi Channel Analyzer | Scans nearby Wi-Fi networks, displays SSID, RSSI, frequency, and channel |
| 7 | 🔐 Secure Password Generator | Generates cryptographically strong passwords on-device |
| 8 | 📷 QR Code Reader | Scans and decodes QR codes using the device camera |
| 9 | ⚠️ Hardware Error Codes | Reference guide for common hardware and Windows error codes |
| 10 | 🔍 Port Scanner | Scans TCP ports on a user-specified host within the local network |
| 11 | 💻 Terminal Command Guide | Curated reference of frequently used CLI commands |
| 12 | 🔎 DNS Lookup | Queries DNS records (A, MX, TXT, CNAME, etc.) for a given domain |
| 13 | 🌍 IP Detail Analysis | Fetches geolocation and ISP metadata for a user-entered IP address |
| 14 | 💡 Lux Meter | Measures ambient light intensity using the device's light sensor |
| 15 | 🧲 EMF Detector | Detects electromagnetic field strength using the magnetometer sensor |
| 16 | ⚡ NCV Voltage Detector | Non-contact voltage detection using the magnetometer sensor |
| 17 | 📳 Vibration Analyzer | Analyzes device vibration patterns using the accelerometer sensor |
| 18 | 🌡️ Thermal Monitor | Monitors device temperature via available thermal sensors |
| 19 | 📡 RF Signal Spectrum Analyzer | Analyzes Wi-Fi, Bluetooth, cellular, and RF/EMI signals in real time |
| 20 | 🔐 Crypto Vault | Encrypts and decrypts text on-device using AES-256 encryption |

---

## 4. Permissions Declared & Why

MultiTools requests only the permissions strictly necessary for the tools listed above. Each permission is explained below.

### 4.1 Network & Connectivity

| Permission | Used By | Purpose |
|------------|---------|---------|
| `INTERNET` | DNS Lookup, IP Detail Analysis, Port Scanner, Announcement fetch | Required to perform DNS queries, retrieve IP geolocation data from a public API, and scan TCP ports on remote hosts. Also used to fetch an optional in-app announcement banner. |
| `ACCESS_NETWORK_STATE` | General | Checks whether a network connection is available before making any network request. |
| `ACCESS_WIFI_STATE` | Wi-Fi Analyzer, RF Analyzer | Reads the list of nearby Wi-Fi access points (SSID, BSSID, RSSI, frequency, channel) for display purposes only. No data is stored or transmitted. |
| `CHANGE_WIFI_STATE` | Wi-Fi Analyzer | Required on some Android versions to initiate a Wi-Fi scan. Does not modify any Wi-Fi settings or connect to any network. |

### 4.2 Location

| Permission | Used By | Purpose |
|------------|---------|---------|
| `ACCESS_FINE_LOCATION` | Wi-Fi Analyzer, RF Analyzer | Android OS requires this permission to read Wi-Fi scan results (SSID/BSSID) on API 26+. The app **does not** access GPS coordinates, does not record location, and does not transmit any location data. |
| `ACCESS_COARSE_LOCATION` | Wi-Fi Analyzer, RF Analyzer | Fallback location permission required alongside `ACCESS_FINE_LOCATION` for Wi-Fi scanning on older API levels. Same restrictions apply — no GPS, no storage, no transmission. |

> **Note:** `BLUETOOTH_SCAN` and `NEARBY_WIFI_DEVICES` are declared with `usesPermissionFlags="neverForLocation"` to explicitly signal to the Android system that these permissions are not used to derive location.

### 4.3 Bluetooth

| Permission | Used By | Purpose |
|------------|---------|---------|
| `BLUETOOTH` *(maxSdkVersion 30)* | RF Analyzer | Legacy permission required on Android 11 and below to enable Bluetooth scanning. |
| `BLUETOOTH_SCAN` *(API 31+)* | RF Analyzer | Scans for nearby BLE devices to display their signal strength (RSSI) and device name in the RF Spectrum Analyzer. Declared with `neverForLocation` flag. No device data is stored or transmitted. |
| `BLUETOOTH_CONNECT` *(API 31+)* | RF Analyzer | Required on Android 12+ to read the name of discovered BLE devices. The app does not pair with, connect to, or communicate with any Bluetooth device. |

### 4.4 Phone State

| Permission | Used By | Purpose |
|------------|---------|---------|
| `READ_PHONE_STATE` | RF Analyzer | Reads cellular network signal strength (dBm), network type (GSM, WCDMA, LTE, NR/5G), and frequency band from `TelephonyManager`. No call logs, phone numbers, IMEI, or subscriber information are accessed or stored. |

### 4.5 Camera

| Permission | Used By | Purpose |
|------------|---------|---------|
| `CAMERA` | QR Code Reader | Accesses the rear camera exclusively to scan and decode QR codes in real time. Camera frames are processed on-device by the ZXing library and are never saved, recorded, or transmitted. |

### 4.6 Sensors & Hardware

| Permission | Used By | Purpose |
|------------|---------|---------|
| `VIBRATE` | Haptic Feedback | Provides brief tactile feedback on button presses throughout the app. No vibration data is collected. |

**Hardware features** declared as `required="false"` (app installs on all devices regardless):

- `android.hardware.bluetooth_le` — used by RF Analyzer for BLE scanning
- `android.hardware.sensor.magnetic_field` — used by EMF Detector and NCV Detector

---

## 5. Data Collected — Full Disclosure

| Data Category | Collected? | Stored? | Shared? | Notes |
|---------------|-----------|---------|---------|-------|
| Personal identity (name, email, phone) | ❌ No | ❌ No | ❌ No | App requires no account |
| Location (GPS coordinates) | ❌ No | ❌ No | ❌ No | Location permission is used only for Wi-Fi scanning as required by Android OS |
| Device identifiers (IMEI, Android ID, Ad ID) | ❌ No | ❌ No | ❌ No | Never read |
| Camera / photos / video | ❌ No | ❌ No | ❌ No | Camera frames are decoded in memory only |
| Contacts / calendar / files | ❌ No | ❌ No | ❌ No | Not accessed |
| Microphone / audio | ❌ No | ❌ No | ❌ No | Not used |
| Sensor readings (light, magnetic, accelerometer) | ❌ No | ❌ No | ❌ No | Displayed on screen only, never persisted |
| Network scan results (Wi-Fi, BLE) | ❌ No | ❌ No | ❌ No | Displayed on screen only, never persisted |
| Cellular signal data | ❌ No | ❌ No | ❌ No | Displayed on screen only, never persisted |
| User-entered text (passwords, encrypted text) | ❌ No | ❌ No | ❌ No | Processed in memory only; Crypto Vault output stays on-device |
| IP addresses entered by user | ❌ No | ❌ No | ❌ No | Sent to a public geolocation API only upon explicit user action; not logged |
| Domain names entered by user | ❌ No | ❌ No | ❌ No | Sent to DNS resolvers only upon explicit user action; not logged |
| Usage analytics / crash reports | ❌ No | ❌ No | ❌ No | No analytics SDK is integrated |

---

## 6. Third-Party Services

MultiTools uses the following open-source libraries. **None of these libraries collect personal data in this app's configuration:**

| Library | Purpose | Data Handling |
|---------|---------|---------------|
| [ZXing](https://github.com/zxing/zxing) | QR code decoding | On-device only, no network calls |
| [Retrofit](https://square.github.io/retrofit/) + [OkHttp](https://square.github.io/okhttp/) | DNS Lookup & IP Detail API calls | Only called on explicit user action; no persistent logging |
| [MPAndroidChart](https://github.com/PhilJay/MPAndroidChart) | Signal spectrum chart rendering | Purely UI, no data collection |
| [Lottie](https://airbnb.io/lottie/) | Radar animation rendering | Purely UI, no data collection |
| Material Design 3 / AndroidX | UI components | No data collection |

### 6.1 IP Geolocation API

The **IP Detail Analysis** tool sends a user-provided IP address to a public geolocation API (e.g., `ip-api.com` or equivalent) **only when the user explicitly taps the query button**. The developer does not operate this API, does not log the queries, and does not receive any data from these requests. Users should review the privacy policy of the respective API provider.

---

## 7. Data Security

- All encryption performed by the **Crypto Vault** tool uses **AES-256** and runs entirely on-device.
- Generated passwords (Password Generator) are created using Android's `SecureRandom` and are never stored or transmitted.
- The app does not use any remote database, cloud storage, or backend server.

---

## 8. Children's Privacy

MultiTools is not directed at children under the age of 13. The app does not knowingly collect any information from children. As no personal data is collected from any user, there is no special risk to minors.

---

## 9. Changes to This Policy

If this Privacy Policy is updated, the new version will be published at the same URL with an updated **Last Updated** date. Continued use of the app after any changes constitutes acceptance of the revised policy.

---

## 10. Contact

If you have any questions or concerns about this Privacy Policy, please contact:

**Developer:** Senior Android Developer & UI/UX Designer
**Package:** `com.alg.multitools`
**GitHub:** *(repository URL)*
**Email:** *(contact email)*

---

## 11. Google Play Data Safety Summary

The following reflects the answers provided in the Google Play Console **Data Safety** section:

| Question | Answer |
|----------|--------|
| Does the app collect or share any of the required user data types? | **No** |
| Is all data collected encrypted in transit? | **Yes** (HTTPS only) |
| Does the app provide a way for users to request data deletion? | **Not applicable** — no data is collected |
| Does the app use advertising ID? | **No** |
| Does the app share data with third parties? | **No** |

---

*This privacy policy was written to comply with Google Play Console requirements, GDPR principles, and general best practices for transparent data handling.*

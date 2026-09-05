# EMI Health — Privacy by Design Architecture

> **The Privacy & Data Protection Manifesto for EMI Health Mobile Application.**

---

## 🛡️ Our Core Privacy Principle

**Your financial data belongs exclusively to you, on your physical hardware.**

In an era where personal finance applications routinely harvest banking credentials, log location data, and synchronize balance sheets to third-party cloud infrastructure, EMI Health was intentionally designed with an uncompromising architectural constraint:

**Zero Cloud Dependencies. Zero Remote Accounts. 100% Local-First.**

---

## 🏛️ Architecture & Privacy Matrix

| Domain | Specification |
| :--- | :--- |
| **Authentication** | **None.** No login, signup, password, or biometric cloud token required. |
| **User Identity** | **100% Local.** Profile identifiers are generated on-device and never leave the device. |
| **Cloud Synchronization** | **None.** No server-side database, no Firestore, and no cloud backups. |
| **Network Communication** | **Zero for core functionality.** Full capabilities operate seamlessly in Airplane Mode. |
| **Telemetry & Tracking** | **Zero.** No third-party behavioral analytics, ad networks, or crash logging SDKs. |
| **Data Storage at Rest** | **Hardware-Protected Local Vault.** Encrypted at rest using platform security modules. |
| **Hardware Integration** | **Android Keystore** & **iOS Keychain** secure platform enclaves. |
| **Data Deletion** | **Complete Local Purge.** One-tap user control permanently destroys local records. |

---

## 🔐 Key Privacy Pillars

### 1. 100% Offline & Local-First Operation
EMI Health requires no internet connectivity to compute financial scores, generate amortization schedules, run stress tests, or save liability records. All financial calculations occur locally in real time on your device's CPU.

### 2. No Remote User Accounts
- No email address or phone number registration.
- No third-party social logins (Google, Apple, Facebook).
- No session tokens, access keys, or tracking cookies.
- When you launch the application, you directly access your personal dashboard.

### 3. Local Encryption at Rest
All persisted financial data—including net income, loan balances, interest rates, living expenses, and liquid savings—is encrypted at rest on your device.
- **Hardware-Backed Protection**: Cryptographic master keys are generated on-device and sealed within platform-native hardware security modules:
  - **Android Keystore** on Android devices.
  - **iOS Keychain Services** on Apple devices.
- Master keys are never accessible to external applications, are never transmitted across a network, and cannot be extracted via casual file browsing.

### 4. Zero Telemetry & Ad Tracking
EMI Health contains:
- No tracking SDKs.
- No advertising identifiers (IDFA/GAID).
- No behavioral heatmapping.
- No telemetry profiling.

### 5. Operating System Backup Isolation
- On Android, automatic operating system cloud backups are disabled (`allowBackup="false"`), preventing raw application data from being uploaded to cloud storage providers.
- On iOS, secure keychain items are designated strictly to the physical device hardware (`first_unlock_this_device`), preventing unencrypted backup extraction.

### 6. User-Controlled Data Lifecycle
- **Export Safeguards**: When using the CSV export feature, an explicit confirmation modal warns the user that sensitive financial information will be placed onto the device clipboard as plain text.
- **Instant Data Wiping**: Users can purge all saved financial profiles, loans, and settings with a single tap in the Settings menu. This operation immediately zeroes the encrypted local storage and clears all active memory state.

---

## 📜 Official Privacy Policy

For our complete public privacy policy, visit:  
👉 [https://emi-health-d408f.web.app/privacy-policy.html](https://emi-health-d408f.web.app/privacy-policy.html)

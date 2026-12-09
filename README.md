# EMI Health

A privacy-first personal finance and EMI planning application designed to help people understand debt, measure financial health, and make better repayment decisions.

---

<div align="center">
  <img src="assets/branding/playstore_feature_graphic_1024x500.png" alt="EMI Health Feature Banner" width="100%" />
</div>

<br/>

<div align="center">

### Know your debt. Understand your financial health. Plan your way out.

[![Platform](https://img.shields.io/badge/Platform-iOS%20%7C%20Android-3DDC84?style=flat-square&logo=android&logoColor=white)](https://github.com/bhatnagar-built/emi-health-app-showcase)
[![Framework](https://img.shields.io/badge/Framework-Flutter%20%7C%20Dart-02569B?style=flat-square&logo=flutter&logoColor=white)](https://github.com/bhatnagar-built/emi-health-app-showcase)
[![Architecture](https://img.shields.io/badge/Architecture-100%25%20Offline%20%2F%20Local--First-2E7D32?style=flat-square)](https://github.com/bhatnagar-built/emi-health-app-showcase)
[![Security](https://img.shields.io/badge/Security-Encrypted%20at%20Rest-orange?style=flat-square)](https://github.com/bhatnagar-built/emi-health-app-showcase)
[![Google Play](https://img.shields.io/badge/Google%20Play-Live%20Now-01875F?style=flat-square&logo=google-play&logoColor=white)](https://play.google.com/store/apps/details?id=com.emihealth.emi_health_app&hl=en_IN)

</div>

---

| Category | Platforms | Current Status | Privacy Philosophy |
| :--- | :--- | :--- | :--- |
| **Personal Finance & Debt Diagnostics** | **Android & iOS** (Cross-Platform) | **Live on Google Play & Web** | **100% Offline, Local-First, Zero Telemetry** |

---

## 🚀 What is EMI Health?

**EMI Health** is a dedicated personal finance and debt analytics mobile application engineered to bring clarity to debt obligations. Most financial apps require linking bank accounts or storing sensitive income and debt data on remote cloud servers. EMI Health takes the opposite approach: a **100% offline, local-first financial diagnostic tool** that empowers users to understand their debt burden, measure their financial resilience, and simulate payoff scenarios without ever exposing their data to the internet.

With EMI Health, users can:
- **Understand Debt Obligations**: Unify home loans, auto loans, personal loans, credit cards, and BNPL installments into a clear single view.
- **Evaluate Financial Health**: Track a dynamic, multi-metric Financial Health Score (0–100) reflecting debt burden, emergency reserves, and cash flow headroom.
- **Simulate Financial Stress**: Stress-test household budgets against interest rate hikes, income shocks, and prospective borrowing before making real-world financial commitments.
- **Master Repayment Timelines**: Examine exact principal vs. interest amortization schedules and measure the impact of extra prepayments.
- **Plan Toward Debt Freedom**: Gain actionable, rule-based recommendations tailored to improve monthly cash buffer and accelerate debt reduction.

---

## 📱 App Preview

### Executive Ecosystem Overview
A unified suite delivering intuitive diagnostics, precision calculations, and stress testing.

<div align="center">
  <img src="assets/screenshots/app_ecosystem_panoramic_showcase.png" alt="EMI Health Ecosystem Suite" width="100%" />
</div>

<br/>

### Core Experience: Dashboard & EMI Calculator
Dynamic financial health scoring paired with interactive loan amortization.

<div align="center">
  <img src="assets/screenshots/dashboard_and_calculator_device.png" alt="Dashboard and EMI Calculator" width="90%" />
</div>

<br/>

### Seamless, Private Onboarding
A guided, privacy-first onboarding flow that computes your baseline score without requiring an account.

<div align="center">
  <table width="100%">
    <tr>
      <td align="center" width="20%"><b>1. Currency Selection</b></td>
      <td align="center" width="20%"><b>2. Income Setup</b></td>
      <td align="center" width="20%"><b>3. Loans & EMIs</b></td>
      <td align="center" width="20%"><b>4. Essential Expenses</b></td>
      <td align="center" width="20%"><b>5. Emergency Buffer</b></td>
    </tr>
    <tr>
      <td align="center"><img src="assets/screenshots/onboarding_currency_selection.png" width="100%" /></td>
      <td align="center"><img src="assets/screenshots/onboarding_income_setup.png" width="100%" /></td>
      <td align="center"><img src="assets/screenshots/onboarding_loans_setup.png" width="100%" /></td>
      <td align="center"><img src="assets/screenshots/onboarding_expenses_setup.png" width="100%" /></td>
      <td align="center"><img src="assets/screenshots/onboarding_savings_setup.png" width="100%" /></td>
    </tr>
  </table>
</div>

---

## ✨ Key Features

### 1. Financial Health Score (0–100)
A holistic diagnostic score evaluating debt vulnerability across four critical pillars:
- **Obligation Burden**: The percentage of reliable take-home income committed to mandatory EMIs and debt payments.
- **Emergency Runway**: Months of essential living expenses protected by easily accessible liquid savings.
- **Free Cash Flow Margin**: Discretionary headroom remaining after servicing debts and fixed living costs.
- **Debt-to-Income (DTI) Balance**: Risk categorization ranging from *Critical* (<40), *Stretched* (40–59), *Healthy* (60–79), to *Prime* (80–100).

### 2. Multi-Loan Portfolio Management
- Track multiple loan types: Home, Vehicle, Personal, Education, Credit Cards, and BNPL obligations.
- Real-time aggregation of total monthly EMI obligations, outstanding principals, weighted interest rates, and maturity timelines.
- Deep visibility into individual loan amortization progress.

### 3. Precision EMI & Amortization Engine
- Instant monthly installment calculations based on standard banking formulas.
- Comprehensive amortization breakdown separating principal repayment from interest overhead across the lifetime of the loan.
- Visual breakdown of total interest versus borrowed principal to highlight the true long-term cost of borrowing.

### 4. What-If Stress Testing Laboratory
- **Rate Hike Simulation**: Model the monthly and cumulative impact of interest rate increases (+0.5%, +1.0%, +2.0%) on floating-rate debt.
- **Income Shock Analysis**: Simulate sudden income reductions (-10%, -20%, -30%) to gauge household survivability and budget limits.
- **Prepayment Acceleration**: Calculate months saved and interest avoided by injecting lump sums or monthly overpayments.
- **Prospective Loan Assessment**: Test the feasibility of taking on an additional loan before applying, measuring its immediate effect on overall health.

### 5. Emergency Buffer & Runway Diagnostics
- Real-time tracking of liquid savings against total mandatory monthly outflow.
- Instant runway calculation indicating how many months the household can survive unexpected disruption without incurring delinquent debt.

### 6. Zero-Telemetry CSV Export
- Clean export capability for users who want to review their records in spreadsheet software.
- Security-first clipboard mechanism with an explicit confirmation modal alerting the user before unencrypted financial figures are copied.

---

## 🔒 Privacy by Design

EMI Health was architected under the principle that **personal financial records belong solely on the user's physical device**.

- **100% Offline Operation**: The app operates in complete isolation with zero network dependencies for core functionality. Full capabilities are available in Airplane Mode.
- **No Remote User Accounts**: There are no email registrations, passwords, phone verifications, or session tokens.
- **Zero Cloud Sync & Telemetry**: Financial records, debt amounts, and simulation results never traverse an internet socket. No third-party behavioral analytics or ad tracking SDKs are present.
- **Hardware-Backed Local Encryption**: Financial data is encrypted at rest using industry-standard AES encryption, with master keys securely sealed inside platform hardware modules (Android Keystore / iOS Keychain).
- **User-Controlled Data Purge**: Complete one-tap "Delete All Local Data" capability permanently purges the local encrypted vault and resets all in-memory application state.

---

## 🧭 How It Works

```
1. Profile Setup      ──► Choose display currency and name (stored 100% locally).
2. Income Definition  ──► Enter salaried take-home or variable income window.
3. Debt Obligations   ──► Catalog active loans, monthly EMIs, and interest rates.
4. Essential Expenses ──► Record recurring living costs (rent, utilities, insurance).
5. Liquid Buffer      ──► Input available emergency savings.
6. Instant Diagnosis  ──► Receive your baseline Financial Health Score & risk band.
7. Stress Test & Plan ──► Run what-if simulations, model prepayments, and track progress.
```

---

## 🛠 Technology & Architecture

The mobile application is built using a modern, scalable cross-platform architecture:

- **Framework**: [Flutter](https://flutter.dev/) (Dart)
- **UI Architecture**: Material 3 Design System with custom responsive components and dark/light adaptive theming
- **State Management**: Reactive state providers with clean separation of business logic and presentation
- **Storage Layer**: Local-first repository pattern backed by hardware-protected local key storage
- **Platforms**: Android (API 26+) & iOS (iOS 14+)

### Conceptual Architecture

```mermaid
flowchart TD
    subgraph Client["📱 User Device (100% Offline)"]
        UI["🎨 Mobile UI / Flutter Screens\n(Dashboard, Loans, Calculator, Simulator)"]
        Logic["⚙️ Financial Core & Diagnostics Engine\n(Health Scoring, Amortization, Stress Testing)"]
        State["🔄 Reactive State Management\n(In-Memory App State)"]
        Vault["🔐 Encrypted Local Vault\n(Encrypted Financial Records at Rest)"]
        KeyStore["🛡️ Platform Hardware Security\n(Android Keystore / iOS Keychain)"]
    end

    UI <--> State
    State <--> Logic
    State <--> Vault
    Vault <--> KeyStore

    classDef secure fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px,color:#1B5E20;
    classDef ui fill:#FFF3E0,stroke:#E65100,stroke-width:2px,color:#BF360C;
    class Vault,KeyStore secure;
    class UI,Logic,State ui;
```

---

## 🚀 Status

- **Stage**: **Live on Google Play & Web**
- **Google Play**: [Download EMI Health on Google Play](https://play.google.com/store/apps/details?id=com.emihealth.emi_health_app&hl=en_IN)
- **Mobile Engine**: 100% of core calculations, amortization algorithms, encrypted storage persistence, and stress simulations verified.
- **Testing**: End-to-end user flows, financial calculations, and secure migration protocols validated through automated test suites.

---

## 🗺 Roadmap

- [x] **Phase 1**: Core Financial Health scoring, multi-loan tracking, and EMI calculations.
- [x] **Phase 2**: 100% offline local-first refactor and hardware-backed local vault encryption.
- [ ] **Phase 3**: Debt payoff acceleration planner supporting Avalanche (highest interest first) and Snowball (smallest balance first) methodologies.
- [ ] **Phase 4**: Local PDF financial health diagnostic report generation for offline sharing and record-keeping.
- [ ] **Phase 5**: Home screen summary widgets for quick glance at monthly EMI milestones and debt runway.

---

## 🔗 Official Links & Resources

- **📱 Google Play Store**: [https://play.google.com/store/apps/details?id=com.emihealth.emi_health_app&hl=en_IN](https://play.google.com/store/apps/details?id=com.emihealth.emi_health_app&hl=en_IN)
- **🌐 Live Web Companion**: [https://emi-health-d408f.web.app/](https://emi-health-d408f.web.app/)
- **📜 Live Privacy Policy**: [https://emi-health-d408f.web.app/privacy-policy.html](https://emi-health-d408f.web.app/privacy-policy.html)
- **👨‍💻 GitHub Organization**: [https://github.com/bhatnagar-built](https://github.com/bhatnagar-built)

---

## 📄 License & Proprietary Notice

**Copyright © 2026 Abhishek Bhatnagar (`bhatnagar-built`). All rights reserved.**

This repository is published solely as an executive product showcase, case study, and architectural documentation for **EMI Health**. 

- The application source code, proprietary algorithms, and implementation details remain private and proprietary.
- No license is granted to copy, distribute, modify, reverse engineer, or create derivative works of the EMI Health mobile application, brand assets, or design systems.
- For professional inquiries, collaboration, or product evaluations, please contact through [GitHub profile](https://github.com/bhatnagar-built).

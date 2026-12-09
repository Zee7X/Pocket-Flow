<div align="center">
  <img src="assets/images/logo.png" alt="PocketFlow Logo" width="180" />

  # PocketFlow
  ### *Smart Salary-First Zero-Based Budgeting App*

  [![Flutter](https://img.shields.io/badge/Flutter-3.38-02569B?logo=flutter&logoColor=white)](https://flutter.dev)
  [![State Management](https://img.shields.io/badge/Riverpod-2.x-3C4858?logo=flutter)](https://riverpod.dev)
  [![Design](https://img.shields.io/badge/Design-Neo--Banking%20Light-2563EB)](#-user-interface-design-modern-neo-banking-ux)
  [![License](https://img.shields.io/badge/License-Private-slate.svg)](#)

  [![GitGotchi](https://gitgochi.lumelo.my.id/api/badge/zee7x/pocket-flow.svg)](https://gitgochi.lumelo.my.id/pet/zee7x/pocket-flow)

  **PocketFlow** is a modern personal finance app built around the **Salary-First Zero-Based Budgeting** method. It helps you plan where every rupiah of your salary goes from the day it lands, keeps overspending in check with the **Today's Safe Spending** metric, and tracks your savings goals and installments in one clean neo-banking interface.
</div>

---

## 🌟 Why PocketFlow?

Most conventional expense trackers are *reactive*: they only record money that has already been spent.

**PocketFlow takes a proactive approach:**
1. **Allocate your salary up front**: As soon as your salary arrives, PocketFlow splits it into fixed obligations, savings, and daily needs based on the allocation rules you set.
2. **Control daily spending**: The **Today's Safe Spending** metric divides your remaining spending budget by the days left in the month, giving you a realistic daily limit.
3. **Every rupiah has a job**: Following *Zero-Based Budgeting*, all income is allocated down to Rp0, with no unplanned leftovers.

---

## ✨ Key Features

### 1. 💳 Financial Dashboard & Safe Spending Tracker
- **Royal Blue Hero Card**: Shows today's safe balance, with a show/hide toggle (*privacy mode*).
- **Today's Safe Spending**: Automatically calculates how much you can safely spend today so your budget lasts until the end of the month.
- **1-Tap Quick Actions**: Circular shortcut buttons for *Add Expense, Add Income, Salary Allocation,* and *Financial Report*.
- **Category Budget Summary**: Visual progress bars that warn you before a category goes *Over Budget*.

### 2. 🏦 Automatic Salary Allocation (Zero-Based Engine)
- **Instant Allocation Preview**: Enter your net salary (*Take Home Pay*) and the app calculates *Fixed* and *Percentage* allocations by priority.
- **Deficit Detection & Early Warnings**: Notifies you when your income can't cover your mandatory allocations.
- **Payroll History**: A full archive of monthly salary allocations so you can compare periods.

### 3. 🧾 Transaction Tracking & Smart Validation
- **Flexible Filters**: Browse transactions by *All, Expenses,* or *Income*.
- **Income Safeguard**: Shows a friendly hint if you record an expense in a period that has no income yet.
- **Payment Methods**: Supports cash, bank transfer, QRIS, e-wallets, and debit cards.

### 4. 🎯 Savings Goals & Emergency Fund
- **Visual Progress Tracker**: Modern goal cards with a progress bar and the remaining amount.
- **Multi-Month Emergency Fund**: A dedicated fund to cover 3 to 6 months of living expenses.
- **Deposit & Withdraw**: Record savings movements directly and track how close you are to each goal.

### 5. 💸 Debt & Installment Management
- **Remaining Loan Tracker**: Track repayment progress for installments, credit cards, and *Paylater*.
- **Installment Payments**: Record recurring payments to stay on schedule and avoid late fees.

### 6. 📊 Financial Reports & Donut Analytics
- **Donut Ring Chart**: An interactive ring chart that breaks down spending by category.
- **Net Cash Flow**: The difference between actual income and expenses.
- **Savings Rate**: Savings as a percentage of total monthly income.

### 7. 🏷️ Category Management & Allocation Rule Templates
- **Ready-to-Use Templates**: Category structures for *Basic Employee, Student, Freelancer,* and *Family*.
- **Custom Allocation Rules**: Create fixed or percentage-of-remaining-income rules that fit your lifestyle.

---

## 🧪 Try PocketFlow (no installation needed)

GitHub Actions builds the latest version automatically on every change to the `main` branch.

### Test in the browser (laptop / phone)
1. Open **https://zee7x.github.io/Pocket-Flow/** in Chrome, Edge, or Safari.
2. Create an account via **Daftar sekarang** (Sign up now), or sign in with an existing account.
3. Things to try: voice input (allow microphone access), smart entry, receipt scanning (pick a photo), Money Lover/Money Manager file import, wallets, bills, split bills, and reports.

GoPay/OVO/bank notification detection and the home screen widget are only available in the Android app.

### Install on Android
1. On your phone, open **https://zee7x.github.io/Pocket-Flow/download/** and tap **Unduh APK** (Download APK).
   Direct links: [pocketflow-arm64.apk](https://zee7x.github.io/Pocket-Flow/download/pocketflow-arm64.apk) (Android phones from 2018 onward) or [pocketflow-armv7.apk](https://zee7x.github.io/Pocket-Flow/download/pocketflow-armv7.apk) (older phones).
2. Allow **Install unknown apps** for your browser when prompted. A Play Protect warning is expected because this APK is not from the Play Store.
3. Open PocketFlow, sign in, then enable **Lainnya → Deteksi dari notifikasi** (More → Detect from notifications) to try automatic tracking.
4. To update, download the APK again from the same link and install it over the old version (your data stays safe in your account).

### iPhone
There is no iPhone install file yet because it requires an Apple Developer account (TestFlight). In the meantime, use the web version in Safari and tap **Share → Add to Home Screen** to get an app-like experience.

### Reporting issues
Open an [Issue](https://github.com/Zee7X/Pocket-Flow/issues) and include your device and OS version, the steps you took, and screenshots. If a notification isn't being read, include a screenshot of the notification (blur names and account numbers).

---

## 🆕 Next Level: automatic tracking

- **Transaction detection from notifications** for GoPay, OVO, DANA, ShopeePay, banks, and bank SMS (Android), sent to the *Perlu Ditinjau* (Needs Review) page.
- **Smart entry**: type freely, speak, or scan a receipt. Uses the Gemini API (free tier) through a Supabase Edge Function, with a local parser as a fallback.
- **Import** from Money Manager, Money Lover, Wallet, and CSV/XLSX files.
- Multiple wallets, subscriptions & recurring bills, split bills, monthly insights, budget alerts, an Android widget, and offline mode.

Setup guide (database migrations, enabling AI, Android permissions, iPhone): [`docs/NEXT_LEVEL.md`](docs/NEXT_LEVEL.md).

| Dashboard | Needs Review | Smart entry |
|---|---|---|
| <img src="docs/screenshots/after-dashboard.png" width="240"/> | <img src="docs/screenshots/after-inbox.png" width="240"/> | <img src="docs/screenshots/after-smart-result.png" width="240"/> |

---

## 🎨 User Interface Design (Modern Neo-Banking UX)

PocketFlow follows a **Clean Light Neo-Banking** look:
- **Fresh Color Palette**: A clean light canvas (`#F4F6FA`), pure white card surfaces (`#FFFFFF`), *Royal Blue Gradient* accents, and *Pastel Badges*.
- **Floating Action Center Button (`+`)**: A floating button at the bottom center for quick entry from any screen.
- **Modern Typography**: Google Fonts **Plus Jakarta Sans** (headlines & numbers) and **DM Sans** (body text).
- **Fully Responsive**: Works on mobile (Android & iOS), tablet, and desktop browsers without overflow issues.

---

## 🚀 Getting Started

### Prerequisites
- [Flutter SDK](https://flutter.dev/docs/get-started/install) (version 3.38 or later)
- Dart SDK (version 3.10 or later)
- Chrome (to run the web version) or Android Studio / Xcode (to run the mobile version)

### Installation & Running the App

1. **Clone the repository**:
   ```bash
   git clone https://github.com/Zee7X/Pocket-Flow.git
   cd Pocket-Flow
   ```

2. **Install dependencies**:
   ```bash
   flutter pub get
   ```

3. **Configure environment variables**:
   Copy the `.env.example` template to `.env`:
   ```bash
   cp .env.example .env
   ```
   Open `.env` and add your Supabase project credentials:
   ```env
   SUPABASE_URL=https://your-project-ref.supabase.co
   SUPABASE_ANON_KEY=your-supabase-anon-key-here
   ```

4. **Run the app (web)**:
   ```bash
   flutter run -d chrome --dart-define-from-file=.env
   ```
   *or run it on a local web server:*
   ```bash
   flutter run -d web-server --web-port=52624 --dart-define-from-file=.env
   ```

5. **Build an Android APK (release)**:
   To build an APK you can install on an Android phone:
   ```bash
   flutter build apk --release --dart-define-from-file=.env
   ```
   *The APK will be at `build/app/outputs/flutter-apk/app-release.apk`.*

6. **Run automated tests**:
   ```bash
   flutter test
   ```

---

## 📱 Project Structure

```
lib/
├── app/                  # Theme setup (theme.dart) and navigation routes (router.dart)
├── core/                 # Shared components, currency extensions (Rupiah), and reusable cards
└── features/
    ├── auth/             # Account authentication & user profile
    ├── dashboard/        # Dashboard, Safe Spending, & summary metrics
    ├── salary_allocation/# Automatic salary allocation logic & history
    ├── transactions/     # Income/expense transaction tracking
    ├── debts_savings/    # Savings goals, emergency fund, & debt tracker
    ├── categories_rules/ # Allocation rules, categories, & financial templates
    └── reports/          # Financial reports, donut analytics, & cash flow
```

---

<div align="center">
  <p>Made with ❤️ to help everyone manage their money in a smarter, calmer, and more planned way.</p>
  <p><b>PocketFlow &copy; 2026</b></p>
</div>

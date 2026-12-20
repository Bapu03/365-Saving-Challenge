# 365 Saving Challenge – Professional Edition

A local-first Android savings challenge app built with HTML, CSS, JavaScript and Capacitor 6.

## Included features
- Daily random amount cards with 3D flip animation and one-use amount pool per challenge year.
- Animated Total Saved, Days Completed and Remaining counters.
- Calendar with red cross on saved dates, month navigation, missed-day catch-up and holiday/observance labels.
- Challenge years 2027–2100, with leap-year-aware 366-day challenges.
- Preset goals (₹10,000 / ₹50,000 / ₹1,00,000), year maximum and custom target.
- Daily, weekly, monthly and average statistics.
- Saving history with manual amount correction.
- JSON multi-year backup and restore.
- Excel-compatible `.xls` report and print-to-PDF report.
- Custom reminder time and Android local notifications (permission required).
- Local PIN lock, dark/light theme, text-size controls and language selector.
- English, Hindi, Hinglish, Odia, Bengali, Tamil, Telugu and Punjabi language options.

## Important notes
- All savings are records entered by the user. The app does not move money or connect to a bank.
- Data is stored locally on the device. Download backups regularly before uninstalling or clearing app data.
- Festival dates can vary by Panchang and state notifications. The calendar includes recurring observances and a small set of indicative 2027 regional/lunar entries; it is not a verified exhaustive official holiday list for every Indian state and every year. Check the official Odisha/state notification for exact public holidays.
- Language translations cover the primary interface controls and headings; some system prompts, generated messages and festival names may remain in English.
- PIN lock is a convenience lock, not banking-grade security.
- PDF export opens the Android/browser print dialog; choose “Save as PDF”. The Excel report is an Excel-compatible HTML `.xls` workbook.

## Build APK with GitHub Actions
1. Extract this ZIP.
2. Upload the contents (not the ZIP itself) to the root of a GitHub repository.
3. Open **Actions** and run **Build APK** (or push to `main` / `master`).
4. When the workflow succeeds, download the `saving365-apk` artifact.
5. Extract the artifact ZIP and install `app-debug.apk` on Android.

## Local build prerequisites
Node.js 20, Java 17 and Android SDK are required for a local Android build. GitHub Actions installs the Node and Java toolchains for the hosted build.

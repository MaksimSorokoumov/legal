# Privacy Policy — Gramotey

**Last updated: December 12, 2026**

## 1. Introduction

"Gramotey" (the "Application") is a Russian-language spelling trainer for schoolchildren in grades 1–7, developed by MaxApps (Kamchatka Lab). This policy explains what data is processed when the Application runs and what rights users and their parents have.

The Application requires no registration or account. Learning progress is stored on the device. Network connections are used only for anonymous analytics, child-safe advertising and downloading the handwriting-recognition model.

## 2. Data stored on the device

The Application stores locally and does not send to the developer:

- completed levels, stars, experience points, achievements;
- energy, daily goal, day streak;
- mistake bank;
- settings (grade, sound, vibration, input preferences);
- the parents' corner PIN — stored only as a SHA-256 hash.

The Application does not request personal data (name, age, contacts, precise location, photos, files, contact list).

## 3. Third-party SDKs and transmitted data

- **AppMetrica (Yandex)** — anonymous technical analytics: learning events (for example "level started", "level finished"), app version, device model and OS version, crash reports. The SDK may process technical device identifiers; names, contacts and location are not transmitted and do not identify the child.
- **Yandex Mobile Ads** — rewarded ads and rare interstitial ads shown on an explicit user action. No banner ads. Child mode is enforced (`setAgeRestrictedUser(true)`): personalised advertising and interest profiling are disabled. The ad network may process the advertising identifier, impression/click data and device parameters.
- **Google ML Kit (digital ink recognition)** — the Russian handwriting model is downloaded to the device on first use of the tracing exercises. Recognition runs entirely on the device; the written strokes are not uploaded to the developer or to Google. Downloading the model is a regular request to Google's service; without internet, handwriting input is unavailable while all other exercises work offline.

Each third-party SDK operates under its own privacy policy; the developer does not control data processing inside these services.

## 4. Advertising and children

Because the Application is designed for children:

- only interstitial and rewarded ads are shown;
- banners and app-open ads are not used;
- the Yandex ad-network age restriction is enforced and personalisation is disabled;
- ads are never shown inside a learning task — only between levels or on an explicit user tap.

## 5. Network and offline use

Without internet the whole learning functionality is available: levels, mistake bank, tracing exercises (except the first recognition if the model has not been downloaded yet) and statistics. Ads are not shown offline; AppMetrica events are buffered and sent later or not sent at all.

## 6. User and parent rights

You can:

- reset progress in the parents' corner (PIN and sound settings are kept);
- delete all data by uninstalling the Application;
- request information about data processing by email.

## 7. Security

Local data is protected by standard operating-system mechanisms. The parents' corner PIN is stored only as a hash and cannot be recovered by the developer. The Application contains no purchases and does not request payment data.

## 8. Policy changes

Material changes are announced through an app update. The current version is always available at this link.

## 9. Contact

**Developer:** MaxApps (Kamchatka Lab)
**Email:** kamchatka_lab@mail.ru
**Application ID:** ru.maxapps.gramotey

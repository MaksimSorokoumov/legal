# Privacy Policy — Snake Game

**Last updated: December 4, 2026**

## 1. Introduction

The "Snake" application (hereinafter — the "Application") is a mobile game developed by Kamchatka Lab. This policy explains what data we may collect, how we use it and what rights you have. We aim for minimal collection of personal data and mostly rely on local storage and aggregated analytics.

Data processing is possible only with your consent. On first launch the Application shows a consent screen; until consent is given, analytics and advertising SDKs are not activated. If you decline, the game closes and does not continue.

## 2. Information we collect and where it is stored

The Application stores the following data on your device; network features (leaderboard, cloud save) transmit it to our own server:

- **Game statistics:** current and best score, game history, progress and achievements (locally in SharedPreferences / local storage).
- **Application settings:** selected theme, sound, difficulty level, interface settings.
- **Consent flag:** the version of the policy you agreed to (locally).
- **Leaderboard data:** the name and record that are sent to our own server when you take part in the leaderboard, and the cloud save of your progress.

We do not transmit personal data (name, email, phone number, precise location) to our own servers without your explicit consent. Advertising providers may receive certain data necessary for their operation — see Section 3.

## 3. Third-party services, SDKs and data processing

Below is the list of the main external integrations reflected in the Application code:

- **Advertising:** we use Yandex Mobile Ads (`yandex_mobileads`) for banners and rewarded ads. The advertising network may process technical data (for example, the advertising identifier), impression/click data and device parameters. Please see the provider's policy for details. The advertising SDK is not activated until consent is given.
  - `AdManager` contains a QA flag that can temporarily disable ads in test builds.

- **Analytics:** we use AppMetrica (Yandex, `appmetrica_plugin`) for aggregated/anonymous events (launches, game events, ad impressions) and error reports. The SDK is activated only after consent; before that, no events are sent.

- **Cloud saves and leaderboards:** stored on our own server (without Firebase or other third-party cloud databases). A device/player identifier, the cloud save and leaderboard results are transmitted.

- **Consent:** the consent dialog is implemented inside the Application (`PrivacyManager`). The fact of consent is stored locally; without consent, analytics and advertising do not start and the game closes.

Each third-party SDK operates under its own privacy policy — the developer does not control data processing inside third-party services.

## 4. Data transfer and security

By default, all game data and settings are stored locally. Possible transfers of data to third parties:

- aggregated/anonymized analytics data (AppMetrica);
- technical data of the advertising network for the correct operation of ads;
- data of our server for cloud saves and leaderboards.

Deleting the Application deletes local data. We apply standard security measures for local data storage.

## 5. What data may specifically be transferred to third-party systems

- Advertising network (Yandex Mobile Ads): device identifiers, application identifier, impression/click data, device parameters, information about the user's consent.
- Our server: device/player identifier, cloud save, name and result in the leaderboard.
- Analytics (AppMetrica): aggregated events, anonymized usage metrics, error reports.

## 6. Data management and user rights

You can:

- view and change game data and settings inside the Application;
- delete the Application — all local data will be deleted;
- refuse data processing on the consent screen — in this case the game closes and does not start;
- request access to, correction or deletion of personal data from the developer by email: kamchatka_lab@mail.ru.

## 7. Technical notes (for transparency)

- In `main.dart` the Application activates AppMetrica (Yandex) and Yandex Mobile Ads only after consent; before consent, network analytics and advertising SDKs do not start.
- Cloud saves and leaderboards operate through the Application's own server; third-party cloud databases (including Firebase) are not used.
- There are no in-app purchases.
- The code contains a QA/debug flag (`_adsTemporarilyDisabledForReleaseQA`) that temporarily disables ads in test builds.
- The dependency list (pubspec.yaml) includes the packages `yandex_mobileads`, `appmetrica_plugin`, `shared_preferences` and others.

## 8. Contacts

If you have questions about data processing or want to submit a request for access/deletion of data, please write to:

**Developer:** Kamchatka Lab  
**Email:** kamchatka_lab@mail.ru

## 9. Changes to this policy

We may update this policy from time to time. In case of material changes, we will try to notify users through an application update or other available channels.

**Last updated: December 4, 2026**
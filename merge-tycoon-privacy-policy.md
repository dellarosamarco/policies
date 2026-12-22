# Merge Tycoon – Privacy Policy

**Effective date:** December 22, 2026
**App:** Merge Tycoon (Android package `com.MaarcoDev.mergetycoon`)
**Contact:** [hoenngames@gmail.com](mailto:hoenngames@gmail.com)

This Privacy Policy explains what information Merge Tycoon ("the app", "we") processes, why, and the choices you have. Merge Tycoon **contains no advertising**, does not ask for your name, e‑mail, phone number or contacts, and **does not sell personal data**.

---

## 1. Information stored on your device

Your game progress (coins, items, upgrades, statistics), your settings (sound, music, vibration, notifications, language) and the identifiers of completed in‑app purchases (used to avoid delivering the same purchase twice) are saved locally on your device. The identifiers of the packs you bought are also part of the game save, so they are included in the cloud save and in transfer codes described below. **Settings → Delete all my data** deletes your game progress. Your settings and the purchase identifiers stay on the device until you clear the app data or uninstall the app.

If backup is turned on in your Android settings, Android may include this data in the device backup stored in your own Google account. That backup is managed by you and Google.

## 2. Cloud save (Google Firebase)

To back up your progress and let you restore it, the app uses Google Firebase:

| Service | Data | Purpose |
|---|---|---|
| **Firebase Authentication (anonymous)** | A random user identifier ("Player ID"). No name, e‑mail or phone number. | Identify your cloud save. |
| **Cloud Firestore** | A copy of your game progress, the date of the last backup, total coins earned, number of ascensions, device platform (e.g. "android"). | Cloud backup / restore of your progress. |
| **Transfer codes** (optional) | A copy of your game progress linked to a random 10‑character code. | Move your progress to another device. Codes stop working after 24 hours and are then deleted automatically. |

Automatic cloud backup can be turned off in **Settings → Cloud save**. The anonymous account is created automatically when the app can reach Firebase, even if automatic backup is off. Each player can only read and write their own save (enforced by server‑side security rules). If you create a transfer code, anyone who has that code can load that copy of your progress until it expires: share it only with your own devices.

## 3. Analytics and crash reports

| Service | Data | Purpose |
|---|---|---|
| **Firebase Crashlytics** | Crash and error reports (stack traces, with the last in‑game actions before the crash, e.g. "new era reached" or the product ID of a purchase), device model, OS version, app version, a Crashlytics installation identifier. | Find and fix bugs and crashes. |
| **PostHog** (usage analytics) | A random device identifier, game events, device and app information, IP address, possibly approximate location (see below). | Understand how the game is played, measure retention, find where players get stuck or stop playing, and fix problems. |

**Usage analytics (PostHog).** The app sends pseudonymous usage events to PostHog (PostHog, Inc., USA):

- **Random device identifier** created by the PostHog SDK. It is not the advertising ID and is not linked to your name, e‑mail or Player ID.
- **Game events:** app installed, updated, opened and sent to the background; screens and sheets opened (shop, upgrades, missions, collection, ascension, settings); merges (counted in batches); tutorial steps, including when the tutorial is skipped; new eras reached and new items discovered; ascensions (stars earned, number of ascensions, highest item tier); features used; achievements; daily rewards; shop and offer views; completed purchases and subscriptions (product ID, price, currency); purchases that were started, cancelled, failed or are pending (product ID); rating prompts shown; notifications opened; and a few game statistics (best era, number of ascensions, whether you are a premium/VIP player).
- **Device and app information:** device manufacturer and model, OS and version, app version and build, language/locale, screen size, time zone, network type and mobile operator name.
- **IP address and approximate location:** PostHog receives your IP address as part of the connection. The app asks PostHog **not to derive a location** from it. This request does not cover the first events sent when the app is started for the first time, nor those sent after *Delete all my data* until the next start: from these, PostHog may derive an **approximate location** (such as country and city). The app never asks for the location permission and never receives your precise location.

PostHog is configured with **no session replay** and no recording of the screen. No name, e‑mail, advertising ID or free text is sent. Events are linked only to the random device identifier. PostHog keeps a **pseudonymous profile** for that identifier with the game statistics listed above; it contains no name or contact details, and the Player ID is not sent to PostHog.

The app **does not use Google Analytics** (Firebase Analytics): it was removed in version 1.0.2.

This data is not used for advertising, is not sold and is not linked to your real identity. See [Firebase privacy and security](https://firebase.google.com/support/privacy) and the [PostHog privacy policy](https://posthog.com/privacy).

### Google Play Games (Android)

The app uses Google Play Games for achievements and a leaderboard. If you have a Google Play Games profile, Google may sign you in automatically when the app starts; the app then sends Google the achievements you unlock and your best score. Google processes this data together with your Play Games profile under the [Google Privacy Policy](https://policies.google.com/privacy). The app does not read or store your Play Games name, e‑mail or player ID. Your score may be visible to other players, depending on the settings of your Play Games profile, where you can also delete the data of this game.

## 4. In‑app purchases

Purchases are processed entirely by **Google Play**. We never receive your payment details. The app only receives a purchase confirmation (product and order/purchase identifier) to deliver the item. The product ID, price and currency of completed purchases, and the product ID of purchases that were started, cancelled, failed or are pending, are also sent to PostHog (see section 3).

## 5. Notifications

If you allow notifications, the app schedules **local reminders** on your device (for example "your vault is full" or "daily reward ready"). No push server is used. You can disable them in **Settings → Notifications** or in your device settings.

## 6. Legal bases (EEA/UK users)

We process data to provide the service you request (game progress, cloud save, purchases – *performance of a contract*), and for analytics (PostHog) and crash reporting to keep the game working and improve it (*legitimate interests*, Art. 6(1)(f) GDPR). You have the right to object to this processing at any time by contacting us.

## 7. Sharing

We do not sell or rent your data. Data is processed on our behalf only by the following service providers, under their terms:

- **Google LLC** (USA) — Firebase, Google Play and Google Play Games — [policies.google.com/privacy](https://policies.google.com/privacy)
- **PostHog, Inc.** (USA) — product analytics — [posthog.com/privacy](https://posthog.com/privacy)

Data may be processed on servers outside your country, including in the United States, with appropriate safeguards (e.g. Standard Contractual Clauses). In particular, PostHog stores analytics data in its US cloud; these transfers are protected by the European Commission's Standard Contractual Clauses (included in PostHog's Data Processing Agreement) and, where applicable, the EU‑U.S. Data Privacy Framework.

## 8. Security

All data sent between the app and Firebase or PostHog is **encrypted in transit (HTTPS/TLS)**. Data stored by Firebase is encrypted at rest by Google. Access to a cloud save is restricted to the owner of the anonymous account (except for transfer codes, see section 2).

## 9. Retention

- **Local data:** until you delete it in the app or uninstall the app.
- **Cloud save and anonymous account:** until you delete them (see section 10).
- **Transfer codes:** they stop working after 24 hours and are then deleted automatically.
- **Crashlytics** reports: up to 90 days.
- **Google Analytics data** collected by versions before 1.0.2: up to 14 months.
- **PostHog usage analytics:** events are kept for up to 12 months and then deleted automatically (or kept only in anonymised, aggregated form).

## 10. Your choices and data deletion

- **In the app:** *Settings → Delete all my data* immediately deletes your local progress, your cloud save, your anonymous account and resets the analytics identifier. If the device is offline, the cloud data is deleted as soon as the app is opened with a connection.
- **Usage analytics (PostHog):** the app currently has **no in‑app switch** to turn usage analytics off. *Settings → Delete all my data*, clearing the app data or reinstalling the app resets the random PostHog identifier, so new events are no longer linked to earlier ones; uninstalling the app stops all collection. To object to analytics or ask for deletion of your analytics data, write to [hoenngames@gmail.com](mailto:hoenngames@gmail.com). This data is not linked to your Player ID, so we may ask you for details that help us find it.
- **By e‑mail:** write to [hoenngames@gmail.com](mailto:hoenngames@gmail.com) with the subject "Delete my data – Merge Tycoon", including the **Player ID** shown in *Settings → Cloud save*. We delete the data within 30 days.

Full instructions: [Merge Tycoon – Account and data deletion](https://github.com/dellarosamarco/policies/blob/main/merge-tycoon-account-deletion.md).

Depending on where you live (e.g. GDPR in the EU/UK, CCPA/CPRA in California), you may have the right to access, correct, delete or port your data and to object to or restrict processing. Contact us to exercise them; you may also lodge a complaint with your local data protection authority.

## 11. Children

Merge Tycoon is a general‑audience game and is **not directed to children under 13**. We do not knowingly collect personal information from children under 13. Analytics data is pseudonymous and is never used for advertising. If you believe a child has provided us with personal information, contact us and we will delete it.

## 12. Changes to this policy

We may update this policy from time to time. The new version will be published at this address with an updated effective date.

## 13. Contact

For any question about this policy or your data: **[hoenngames@gmail.com](mailto:hoenngames@gmail.com)**

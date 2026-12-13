---
title: RYTM Privacy Policy
lang: en
---

# RYTM Privacy Policy

**Effective date:** [EFFECTIVE DATE, e.g. 1 January 2027]
**App:** RYTM (Android, package `com.rytm.paceframe`)
**Developer:** [DEVELOPER LEGAL NAME, as shown on Google Play]
**Contact:** [CONTACT EMAIL – PLACEHOLDER, replace before publishing]

*Bahasa Indonesia: [Kebijakan Privasi RYTM](privacy-policy-id)*

RYTM lets you put your run, ride or hike stats and route on top of a photo and export the image. We built RYTM to work on your phone. **RYTM has no server of its own: your runs, photos, saved styles, name and email are not sent to us.** The only data that leaves your phone because of RYTM is described in section 3, and you can turn most of it off.

## 1. Summary

| Data | Where it goes | Can you turn it off? |
|---|---|---|
| Workouts from Health Connect (route, distance, duration, elevation, title, date) | Stays on your phone, read into memory only | Yes, disconnect in RYTM or Health Connect |
| .GPX files and manually typed runs | Stays on your phone, in memory only | – |
| Photos and logos you pick | Stays on your phone | – |
| Google sign-in name and email | Stays on your phone | Yes, sign out or "Delete my data" |
| Saved styles, favourites, settings, logos | On your phone, plus your own Google account backup (Android Auto Backup) | Yes, in Android backup settings |
| Anonymous usage events and crash reports | Google Firebase (Analytics, Crashlytics) | Yes, Settings → "Share usage and crash reports" |
| RYTM Pro purchase | Google Play | – |

## 2. Data that stays on your phone

**Health Connect.** If you choose to connect Health Connect, RYTM asks for *read-only* access to: exercise sessions, exercise routes, distance and elevation gained. RYTM reads runs, rides and hikes from the last 30 days so you can pick one for your overlay. A route is only read for an activity after you allow it in Health Connect's own prompt. RYTM never writes or changes Health Connect data. The workouts are held in the app's memory while you use it and are not saved to a file by RYTM, not included in backups, not sent to us, not sent to analytics, and not sold or shared with anyone.

**.GPX files and manual entries.** A .GPX file you import is read on the phone to build the activity. RYTM does not upload it.

**Photos and logos.** A background photo you choose through Android's photo picker is only used to draw the overlay. A logo you add is copied into RYTM's private storage on the phone so your saved styles keep working.

**Exported images.** When you save an image, RYTM writes it to your phone's gallery (Pictures/RYTM). When you tap Share, Instagram or TikTok, the image is handed to the app you choose; what happens next is governed by that app's privacy policy. Exported images may include your route map and stats – check before you post publicly.

**Google sign-in.** Signing in uses Android's Credential Manager and your Google account. RYTM receives your name and email from Google and keeps them **only on your phone** to show your profile and level. RYTM does not send them to any server and does not use them for analytics.

**Saved styles and preferences.** Your saved overlay styles, favourite templates, language and other settings are stored in the app's private storage.

## 3. Data that leaves your phone

### 3.1 Android Auto Backup (your Google account)
If backup is turned on in your phone's settings, Android copies RYTM's saved styles, favourites, settings and logos to your own Google account (Google Drive backup) and restores them on a new phone. This is done by Android, is tied to your Google account, and is not accessible to us. Your sign-in name/email, Health Connect workouts and photos are not part of this backup. [CHECK: true only once the "style-backup" build with backup rules is released – see notes.]

### 3.2 Usage and crash reports (Google Firebase)
To understand which features are used and to fix crashes, RYTM uses **Google Analytics for Firebase** and **Firebase Crashlytics**, provided by Google as our service provider. This is **on by default** and you can turn it off at any time in **Settings → Share usage and crash reports**. Turning it off stops collection and starts over with a new anonymous ID.

What is sent:
- **App interactions:** screens opened, template chosen, whether an activity was added from GPX or by hand, image exported (destination, template, aspect ratio, transparent or not), Pro screen opened, sign-in happened (method "google"), and your level (guest, free or pro).
- **Purchase events:** that RYTM Pro was bought; Google Analytics may also record the product ID and price of in-app purchases.
- **Crash reports:** stack trace, app state at the time of the crash (such as the current screen and template) and device information (model, Android version, app version).
- **Identifiers:** a random app-instance ID (Analytics), a Firebase installation ID and a Crashlytics installation ID. These are not your name, email or advertising ID.
- **Approximate location:** Google Analytics derives a coarse location (such as country or city) from your device's IP address. RYTM does not collect your precise location for analytics.

What is **never** sent: your runs, routes, distances or any Health Connect data, your photos or logos, your name or email, or text you type.

RYTM does **not** collect the Android Advertising ID, does not show ads and does not use data for advertising or personalisation. Data is encrypted in transit (HTTPS/TLS). Google processes it under the [Firebase data processing terms](https://firebase.google.com/terms/data-processing-terms) and [Google's privacy policy](https://policies.google.com/privacy). Analytics data is kept for [2 months / 14 months – CHOOSE, see notes]; Crashlytics crash reports are kept for up to 90 days.

### 3.3 Purchases (Google Play)
RYTM Pro is a one-time purchase handled entirely by Google Play Billing. Google processes the payment; we never see your card or payment details. RYTM asks Google Play whether your account owns Pro so it can unlock it, including on a new phone. See [Google Play's terms](https://play.google.com/about/play-terms/) and Google's privacy policy.

### 3.4 Planned: Google Drive backup [NOT YET IN THE APP – remove or activate this section]
A future version may let signed-in users back up saved styles to a hidden app folder in **their own** Google Drive (appDataFolder). Only RYTM can see that folder, the data would go straight from your phone to your Drive, and we would not have access to it. You will be asked before this is turned on.

## 4. How we use data
Only to run the app features you use, to understand app usage in aggregate, and to fix crashes. We do not sell data, do not share it with data brokers, and do not use Health Connect data for anything other than drawing the overlay you asked for.

## 5. Health Connect data
RYTM's use of information received from Health Connect adheres to the [Health Connect Permissions policy](https://support.google.com/googleplay/android-developer/answer/12991134), including the Limited Use requirements. Health Connect data is not used for advertising, not transferred to third parties, not used to determine credit-worthiness or for lending, and not read by humans.

## 6. Your choices and deleting your data
- **Delete my data** (Settings) removes your saved styles, favourites, logos, loaded activities and sign-in from the phone, signs you out and stops RYTM from syncing Health Connect. (The Health Connect permission itself stays granted until you revoke it, see below.) It also resets the analytics ID and discards unsent crash reports. Your Pro purchase stays with your Google Play account. Images you already exported stay in your gallery.
- **Turn off usage and crash reports** in Settings.
- **Revoke Health Connect access** in RYTM (Disconnect) or in the Health Connect app.
- **Uninstall RYTM** to remove everything it stored on the phone. To remove the Android backup copy, delete it in your Google account's backup settings.
- **Request deletion of analytics/crash data** we hold through Firebase by emailing [CONTACT EMAIL]. See also our [data deletion page](delete-data).

## 7. Children
RYTM is not directed to children under 13 [OR the minimum age in your country] and we do not knowingly collect data from them.

## 8. Security
Data on the phone is kept in RYTM's private app storage, protected by Android. Data sent to Google services is encrypted in transit.

## 9. Changes
If this policy changes, we will update the effective date above and, for important changes, tell you in the app.

## 10. Contact
Questions or requests: **[CONTACT EMAIL – PLACEHOLDER]**

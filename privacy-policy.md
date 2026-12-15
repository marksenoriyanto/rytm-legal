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

RYTM lets you put your run, ride or hike stats and route on top of a photo and export the image. Your workouts, routes, photos and exported images are processed **on your phone only**. If you sign in with Google, RYTM also keeps a small account in the cloud (Google Firebase) so your saved styles and favourite templates follow you to another phone. You can use RYTM without signing in, and you can delete your account from inside the app at any time.

## 1. Summary

| Data | Where it goes | Can you turn it off or delete it? |
|---|---|---|
| Workouts from Health Connect (route, distance, duration, elevation, title, date) | Stays on your phone, read into memory only | Yes, disconnect in RYTM or Health Connect |
| Imported .GPX / .FIT / .TCX files and typed-in runs | Stays on your phone (RYTM's private storage, not backed up) | Yes, delete the activity or use "Delete my data" |
| Photos and logos you pick | Stays on your phone | – |
| Exported images | Your gallery, or the app you share to | Yes, in your gallery |
| Google account: name, email, profile photo link, account ID | RYTM cloud account (Firebase Authentication + Cloud Firestore), **only if you sign in** | Yes, Settings → "Delete account and data" |
| Saved styles, favourite templates, theme / language / usage-report setting | On your phone; synced to your RYTM cloud account if you sign in; also in your own Android backup | Yes, delete in the app; Android backup settings |
| Anonymous usage events and crash reports | Google Firebase (Analytics, Crashlytics) | Yes, Settings → "Share usage and crash reports" |
| RYTM Pro purchase | Google Play | – |

## 2. Data that stays on your phone

**Health Connect.** If you choose to connect Health Connect, RYTM asks for *read-only* access to: exercise sessions, exercise routes, distance and elevation gained. RYTM reads runs, rides and hikes from the last 30 days so you can pick one for your overlay. A route is only read for an activity after you allow it in Health Connect's own prompt. RYTM never writes or changes Health Connect data. Health Connect workouts are held in the app's memory while you use it and read again next time. RYTM does not save them to a file, does not include them in backups, does **not** upload them to your RYTM cloud account or any server, does not send them to analytics, and does not sell or share them with anyone.

**Imported files and manual entries.** A .GPX, .FIT or .TCX file you import (also gzip-compressed) is read on the phone to build the activity. The resulting activity (title, sport, distance, duration, elevation, start time, route and track points) and runs you type in by hand are saved in RYTM's private storage on the phone, in a folder Android does not back up, so they are still there next time. They are never uploaded.

**Photos and logos.** A background photo you choose through Android's photo picker is only used to draw the overlay. A logo you add is copied into RYTM's private storage on the phone so your saved styles keep working. Logos are **not** uploaded to your RYTM cloud account.

**Exported images.** When you save an image, RYTM writes it to your phone's gallery (Pictures/RYTM). When you tap Share, Instagram or TikTok, the image is handed to the app you choose; what happens next is governed by that app's privacy policy. Exported images may include your route map and stats – check before you post publicly.

## 3. Data that leaves your phone

### 3.1 Your RYTM account (only if you sign in with Google)
Signing in is optional. When you sign in, Android's Credential Manager gives RYTM a Google sign-in token, which RYTM exchanges with **Firebase Authentication** to create your RYTM account. Firebase is a Google service that we use as our service provider. RYTM then stores and syncs the following in **Cloud Firestore** (Google Cloud, region asia-southeast2 / Jakarta):

- **Account and profile:** a unique account ID (Firebase UID), your Google name, email address and a link to your Google profile photo, and when the profile was created and last updated.
- **Preferences:** app theme, language, and whether usage and crash reports are turned on.
- **Saved styles:** the overlay styles you save – layout, colours, fonts, element positions, any text you typed into the style, and the style name. Logo images are not included.
- **Favourite templates:** which built-in templates you marked as favourite.

This lets RYTM restore your styles and favourites when you sign in on another phone. Firebase Authentication itself keeps your account ID, Google account ID, name, email, photo link and sign-in times, and Google may log technical data such as your IP address for security and abuse prevention, as described in [Firebase's privacy information](https://firebase.google.com/support/privacy).

Database security rules allow only you, signed in to your account, to read or change your account data from the app. We (the developer) can see it in the Firebase console to operate and support the service. We do not sell it, share it with data brokers or use it for advertising, and your name, email and account ID are **not** sent to analytics.

When you delete a style or unmark a favourite, the change is synced to your other phones. A small "deleted" marker without the style's content is kept in your account for up to 30 days so every phone learns about it, then removed.

**Signing out** stops syncing on that phone but keeps your account and its data in the cloud. To delete them, use **Delete account and data** (section 6).

Google may process this data on servers outside your country, protected under the [Firebase data processing terms](https://firebase.google.com/terms/data-processing-terms).

### 3.2 Android Auto Backup (your Google account)
If backup is turned on in your phone's settings, Android copies RYTM's saved styles, favourites, settings and logos to your own Google account (Google Drive backup) and restores them on a new phone. This is done by Android, is tied to your Google account, and is not accessible to us. Your sign-in details, Health Connect workouts, imported activities and photos are not part of this backup.

### 3.3 Usage and crash reports (Google Firebase)
To understand which features are used and to fix crashes, RYTM uses **Google Analytics for Firebase** and **Firebase Crashlytics**, provided by Google as our service provider. This is **on by default** and you can turn it off at any time in **Settings → Share usage and crash reports**. Turning it off stops collection.

What is sent:
- **App interactions:** screens opened, template chosen, whether an activity was added from a GPX/FIT/TCX file or by hand, image exported (gallery or share, quality, template, aspect ratio, transparent or not), style shared or imported, Pro screen opened, sign-in happened (method "google"), and your level (guest, free or pro).
- **Purchase events:** that RYTM Pro was bought; Google Analytics may also record the product ID and price of in-app purchases.
- **Crash reports:** stack trace, app state at the time of the crash (such as the current screen, template and level) and device information (model, Android version, app version).
- **Identifiers:** a random app-instance ID (Analytics), a Firebase installation ID and a Crashlytics installation ID. These are not your name, email, RYTM account ID or advertising ID.
- **Approximate location:** Google Analytics derives a coarse location (such as country or city) from your device's IP address. RYTM does not collect your precise location for analytics.

What is **never** sent to analytics or crash reports: your runs, routes, distances or any Health Connect data, your photos or logos, your name, email or account ID, or text you type.

RYTM does **not** collect the Android Advertising ID, does not show ads and does not use data for advertising or personalisation. Analytics data is kept for [2 months / 14 months – CHOOSE, see notes]; Crashlytics crash reports are kept for up to 90 days.

### 3.4 Purchases (Google Play)
RYTM Pro is a one-time purchase handled entirely by Google Play Billing. Google processes the payment; we never see your card or payment details. RYTM asks Google Play on your phone whether your Google Play account owns Pro so it can unlock it, including on a new phone. See [Google Play's terms](https://play.google.com/about/play-terms/) and Google's privacy policy.

[PLANNED – NOT YET IN THE APP, remove or activate before publishing: a future version may verify Pro purchases on our server (Firebase Cloud Functions) and store your Pro status and the Google Play purchase token in your RYTM account, so Pro also unlocks when you sign in on another phone.]

## 4. How we use data
Only to run the features you use (drawing overlays, syncing your styles and favourites), to keep your account secure, to understand app usage in aggregate, and to fix crashes. We do not sell data, do not share it with data brokers, do not use it for advertising, and do not use Health Connect data for anything other than drawing the overlay you asked for.

## 5. Health Connect data
RYTM's use of information received from Health Connect adheres to the [Health Connect Permissions policy](https://support.google.com/googleplay/android-developer/answer/12991134), including the Limited Use requirements. Health Connect data is processed only on your phone. It is not uploaded to your RYTM cloud account or any server, not used for advertising, not transferred to third parties, not used to determine credit-worthiness or for lending, and not read by humans.

## 6. Your choices and deleting your data
- **Delete account and data** (Settings, when signed in) permanently deletes your RYTM cloud account: your saved styles, favourites and profile in Cloud Firestore, and your Firebase Authentication account. It then removes your saved styles, favourites, logos and imported activities from the phone and signs you out. It needs an internet connection and may ask you to confirm your Google account again. If the cloud deletion fails, nothing is deleted and you are asked to try again.
- **Delete my data** (Settings, when not signed in) removes your saved styles, favourites, logos and imported activities from the phone.
- Both also stop RYTM from syncing Health Connect (the Health Connect permission itself stays granted until you revoke it, see below), reset the analytics ID and discard unsent crash reports. Your Pro purchase stays with your Google Play account. Images you already exported stay in your gallery.
- **Turn off usage and crash reports** in Settings.
- **Revoke Health Connect access** in RYTM (Disconnect) or in the Health Connect app.
- **Uninstall RYTM** to remove everything it stored on the phone. Uninstalling does **not** delete your cloud account: delete it in the app first, or ask us. To remove the Android backup copy, delete it in your Google account's backup settings.
- **Ask us** to delete your account, or analytics and crash data, by emailing [CONTACT EMAIL]. See our [data deletion page](delete-data).

**Retention.** Account data is kept while your account exists and is deleted when you delete your account or ask us to. Google then removes it from its systems, including backups, within the period set out in the [Firebase data processing terms](https://firebase.google.com/terms/data-processing-terms). Analytics and crash data expire as described in section 3.3.

You also have rights as a data subject under Indonesia's Law No. 27 of 2022 on Personal Data Protection (and similar laws where you live), including the right to access, correct and request deletion of your data. Contact us at the email above.

## 7. Children
RYTM is not directed to children under 13 [OR the minimum age in your country] and we do not knowingly collect data from them.

## 8. Security
Data on the phone is kept in RYTM's private app storage, protected by Android. Data sent to Google services is encrypted in transit (HTTPS/TLS) and stored encrypted by Google. Database security rules limit access to your cloud account data to you.

## 9. Changes
If this policy changes, we will update the effective date above and, for important changes, tell you in the app.

## 10. Contact
Questions or requests: **[CONTACT EMAIL – PLACEHOLDER]**

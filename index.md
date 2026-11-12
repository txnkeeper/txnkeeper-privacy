# TxnKeeper Privacy Policy

Nov 12, 2026 · @txnkeeper

## 1. Introduction

TxnKeeper stores your financial records on your phone and does not send them to us. This policy explains what the app handles, which permissions it uses, and the few cases where information leaves your device.

TxnKeeper (the "app") is an Android app for recording transactions, managing accounts, scanning receipts and adding entries by voice. It is published by Manveer Singh ("we", "us", "our"). This policy was last updated on 12 November 2026 and applies to app version 1.0 and later.

| Topic | Answer |
| --- | --- |
| Account or sign-up required | No |
| Your transactions stored on our servers | None. Everything stays on your device |
| Advertising, advertising ID or ad networks | None |
| Analytics or crash reporting that we run | None |
| Selling or sharing your data for advertising | Never |
| Network use | A one-time speech-model download (about 57 MB) that the app asks you to approve first, and technical diagnostics sent by Google ML Kit (section 4) |

## 2. Information we collect

We do not collect any personal information ourselves. The app handles the information below on your device, and you choose what to enter.

| Information | How it is handled |
| --- | --- |
| Transactions you enter: title, amount, income or expense, date and time, payment method, notes | Saved in a database inside the app's private storage on your phone. We cannot see it. |
| Accounts you create: name, type, opening balance | Saved in the same on-device database. |
| Receipt images: taken with the in-app camera, picked with the Android photo picker, or shared to TxnKeeper from another app | Text is read on your device by Google ML Kit. The app keeps the values you choose to save, not the image. |
| Photos taken in the app | Saved to the Pictures/TxnKeeper folder in your gallery so you can keep or delete them. They are not uploaded by the app. |
| Voice recordings | Recorded only after you tap the mic button, for at most 30 seconds. The audio is kept in memory, turned into text on your device, and then discarded. It is never saved as a file. |
| Text from a scan or voice entry | Shown to you first. It is saved only if you fill the form and save the transaction. |
| App settings: light, dark or system theme, your list of payment methods, and whether voice tips and first-use hints are shown | Saved on your device. |
| Totals and charts on the Stats screen | Worked out on your device from the transactions you saved. Nothing is sent or stored separately. |
| Speech model file | Downloaded once into the app's private storage (section 4). It contains no personal data. |
| Files you export or import (CSV, PDF) | You pick the location with the Android file picker. The app does not keep a copy and cannot see other files. |
| Feedback you choose to send | Tapping Send feedback opens your own email app with a message addressed to txnkeeper@gmail.com. The app adds only its version number to the subject and none of your records. We receive the message only if you send it. |

**Permissions the app requests**

| Permission | Why | When |
| --- | --- | --- |
| Camera | To photograph receipts for scanning | When you open the camera screen |
| Microphone | To enter transactions by voice | When you first tap the mic button |
| Internet | To download the speech model once, and for Google ML Kit diagnostics (section 4) | Granted at install; no prompt |

You can refuse or withdraw the camera and microphone permissions at any time in Android Settings. The app keeps working, and you can still type entries and pick images from your gallery.

**What we do not collect:** your name, email address, phone number, contacts, SMS messages, location, advertising ID, or any account or login details.

## 3. How we use your information

The app uses your information only to run the features you ask for, and only on your device. We do not receive it, so we cannot use it for anything else.

- Store, search, filter and total your transactions and account balances.
- Read text from a receipt image and suggest values for the transaction form.
- Turn a short voice recording into text and suggest values for the form.
- Show totals and charts of your spending and income on the Stats screen.
- Export your records to CSV or PDF, and import them from CSV.
- Remember your settings, such as your theme choice and payment-method list.

We do not use your information for advertising, profiling, analytics or automated decisions about you, and we never sell it.

**Legal basis.** Where a law such as India's Digital Personal Data Protection Act, 2023 or the EU GDPR requires a legal basis, we rely on your consent. You give it by granting a permission and choosing to use the feature. You can withdraw it at any time as described in section 6, and withdrawing does not affect what was done before.

## 4. Sharing and third-party services

We do not sell, rent or share your information with anyone for marketing or advertising. Two third-party services touch the app, and each handles its own limited data under its own policy.

| Service | What it does in the app | What it may receive |
| --- | --- | --- |
| [Google ML Kit](https://developers.google.com/ml-kit/android-data-disclosure) (text recognition) | Reads text from receipt images on your device | Google's published disclosure lists technical data: device model and OS version, the app's package name and version, a per-installation identifier not meant to identify you, performance metrics, error codes and feature events. It does not list image content or recognized text. |
| [Hugging Face](https://huggingface.co/privacy) (model hosting) | Hosts the speech-recognition model file the app downloads the first time you use voice input | Standard request details such as your IP address and device or browser information, which Hugging Face records under its own privacy policy. We do not receive them. |

The speech model runs entirely on your device. Before the first download the app asks "Download essential resources?" and tells you the size (about 57 MB), and nothing is downloaded unless you agree. After the download, voice input needs no internet connection and no audio leaves the phone.

Android system tools you choose to use, such as the photo picker, share sheet and file picker, move data between apps on your device under your control. If you tap Send feedback, your email app and email provider handle the message you send under their own terms. If you installed the app from Google Play, Google handles install and update data under its own terms.

We may disclose information only if the law requires it. Because we hold none of your transaction data, we would have nothing to hand over.

## 5. Storage, security and retention

Your records live only in the app's private storage on your phone, and they stay there until you remove them. The speech model, once downloaded, is stored in the same private area.

**Security.** Android's app sandbox keeps other apps from reading TxnKeeper's data. The app adds no account, login or server, so there is no online copy of your records to breach. We do not add our own encryption to the database, so please protect your phone with a screen lock and keep Android up to date.

**Backups.** TxnKeeper opts out of Android's automatic cloud backup. Your data is therefore not copied to your Google account by the app, and it will not move to a new phone or return after a reinstall. Use Export to CSV or PDF in Settings to keep your own copy.

**Retention and deletion.**

- Deleting a transaction or account in the app removes it from the database.
- Settings → Delete data permanently deletes all your transactions and accounts, or one chosen account with its transactions. It asks you to type a confirmation phrase first, cannot be undone, and puts your payment-method list back to the defaults. Because there is no cloud backup, deleted data cannot be recovered.
- Clearing the app's storage or uninstalling the app removes the database, your settings and the downloaded speech model.
- Photos saved to Pictures/TxnKeeper and files you exported are outside the app's private storage. They stay until you delete them yourself.

## 6. Your rights and choices

You control your data directly, because it is on your device and we hold no copy.

- **Access and portability:** export your transactions to CSV or PDF in Settings, any time.
- **Correction:** edit any transaction or account in the app.
- **Erasure:** delete transactions or accounts in the app, use Settings → Delete data, clear the app's storage, or uninstall. Photos saved to your gallery are not removed by Delete data, so delete them in your gallery.
- **Withdraw consent:** turn off the camera or microphone permission in Android Settings, or stop using the feature.

Laws may give you further rights. Under India's Digital Personal Data Protection Act, 2023 these include the right to access information, to correction and erasure, to grievance redressal, and to nominate another person to exercise your rights. Under the EU and UK GDPR they also include restriction, objection and the right to complain to your local data protection authority. Under California law they include the right to know, delete and correct, and to opt out of the sale or sharing of personal information, which we do not do.

Because we hold none of your transaction data, we cannot retrieve, correct or delete it for you. For questions about the limited technical data described in section 4, contact the relevant third party, or write to us and we will help you direct the request.

**Complaints.** Write to our Grievance Officer using the details in section 10. We aim to reply within 30 days, and in any case within the period the law sets. If you are not satisfied, you may complain to the Data Protection Board of India in the manner prescribed under the DPDP Rules, or to your local supervisory authority.

## 7. Children's privacy

TxnKeeper is a personal finance tool for adults and is not directed at children under 18. We do not knowingly collect personal data from anyone, including children, and the app does not track, profile or show targeted advertising to anyone.

A young person should use the app only with a parent or guardian's guidance. If you are a parent or guardian and believe a child has shared personal data with us, write to us using the details in section 10 and we will act on it promptly.

## 8. International transfers and regional notes

We do not transfer your personal data anywhere, because we do not receive it. Google and Hugging Face may process the limited technical data in section 4 on servers outside your country, under their own policies.

**India.** The Digital Personal Data Protection Rules, 2025 were notified in November 2025, and the main duties on notice, security safeguards, breach intimation and data principal rights apply from May 2027 ([law-firm summary](https://www.amsshardul.com/wp-content/uploads/2025/11/Regulatory-Alert-Enforcement-of-DPDP-Act-and-Notification-of-DPDP-Rules.pdf)). This policy is written with those duties in mind. It is available in English.

**European Economic Area and United Kingdom.** Because the app keeps your data on your device and sends us none, we do not act as a controller of your transaction data. The third parties in section 4 are responsible for the limited data they handle. Your GDPR rights are summarised in section 6.

**California.** We do not collect, sell or share personal information as those terms are used in California privacy law.

## 9. Changes to this policy and data breaches

We will update this policy when the app's data practices or the law change, and we will change the "last updated" date at the top. For a material change, such as a new permission, a new third-party service or any server-side processing, we will tell you in the app or on the store listing before it takes effect.

The app keeps no personal data on our servers, so a breach of our systems would not expose your transaction data. If we ever hold personal data and learn of a breach affecting it, we will notify the people affected and the authorities as the law requires.

## 10. Contact and Grievance Officer

Write to us with any privacy question, request or complaint, and with any other app-related matter such as support or suggestions. The developer, Manveer Singh, also acts as the Grievance Officer.

| Detail | Value |
| --- | --- |
| Developer and Grievance Officer | Manveer Singh |
| Email for support, suggestions, privacy requests and complaints | txnkeeper@gmail.com |
| Response time | Within 30 days, and within the period set by law |

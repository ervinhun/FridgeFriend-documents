# FridgeFriend Privacy Policy

**Last updated:** 25 December 2026
**Effective date:** [DATE]

FridgeFriend ("we", "us", "the app") helps you and the people you share a kitchen with keep track of the food in your fridge, freezer and pantry, and reminds you before it expires. This policy explains what personal data we collect, why, who we share it with, and the choices you have.

If you have questions, contact us at **[CONTACT EMAIL]**.

**Data controller:** [YOUR NAME / ORGANISATION, ADDRESS, COUNTRY]

---

## 1. Data we collect

### 1.1 Data you give us

| Data | Why we need it |
|---|---|
| **Email address** | To create and identify your account and to let you sign in. |
| **Password** (only if you sign up with email). Stored only as a salted hash, never in plain text. | To sign you in. |
| **Display name** (from your Google or Apple account, or one you choose; you can use a different name in each fridge) | To show other members of a shared fridge who added or used an item. |
| **Language / locale** | To show the app in your language. |
| **Fridge content:** fridge, container and item names, amounts, units, expiry and best-before dates, the date opened, and comments | This is the core function of the app. |
| **Sharing data:** the invite code of a fridge, the members of a fridge, their permissions (put in / take out), and access expiry dates | To let you share a fridge with household members. |
| **Notification settings:** how many days before expiry you want a warning, the time of day, and who in the fridge gets notified | To send reminders the way you want them. |

### 1.2 Data collected automatically

| Data | Why we need it |
|---|---|
| **Device and session data:** platform (iOS / Android), phone model, the time you were last active, and a hashed refresh token | To keep you signed in and to let you see and sign out your own devices. |
| **Crash reports and error diagnostics** (through Sentry, see 1.5) | To find and fix bugs. |
| **Feature settings:** your anonymous account ID, your country, your platform and the app version are sent to our feature-switch service | To turn app features on or off for the right users. It does not receive your email address or name. |
| **Technical request data** such as IP address and request time, kept in server logs | To keep the service secure, to limit abuse (rate limiting) and to debug problems. |

### 1.3 Data from your device (with your permission)

- **Camera**: only to scan product barcodes. Scanning is processed on your device; pictures are not saved or sent to us.
- **Notifications**: to show expiry reminders. The reminders are scheduled on your phone from your fridge's data, which the app refreshes in the background from time to time, so no push-notification service is involved. You can turn this off in your device settings at any time.

We do **not** collect your precise location, contacts, photos or payment information.

### 1.4 Sign in with Google or Apple

If you sign in with Google or Apple, we receive from them your email address, your name (if you allow it) and an identifier unique to you for our app. We do not receive your Google or Apple password. Apple's "Hide My Email" option is supported: we will then only see Apple's relay address.

### 1.5 Crash and error reports (Sentry)

If the app crashes or hits an error, it can send a report to Sentry. The report contains the error and its stack trace, the app version, the operating system and phone model, and a short trail of what the app was doing just before (for example the screens you opened and the addresses and status codes of the requests the app made). Request addresses contain internal IDs, not your name or email. Text that a database error would include from your food data is removed before the report leaves your phone. We do not turn on Sentry's option to send personal identifiers such as your IP address, and we do not use screen recordings, screenshots or performance tracing. Builds without a Sentry setting, such as test builds, send nothing.

### 1.6 Data kept on your device

The app stores on your phone: your food and fridges (so it works offline), your sign-in tokens (in the iOS Keychain or Android secure storage), your settings (language, theme, notification choices, the fridge you used last), your reminders, and the barcode databases you downloaded. If you use the app **without an account** (guest mode), your food stays only on your phone and is not sent to us. Deleting the app removes this data from the phone.

---

## 2. How we use your data

- To provide the app: your account, your fridges and items, sharing with others, and syncing between your devices and offline use.
- To send expiry reminders and other notifications you have turned on.
- To keep the service secure, prevent abuse and fix errors (including crash reports).
- To improve and develop the app.
- To comply with legal obligations.

We do **not** sell your personal data and we do **not** use it for advertising or to build advertising profiles.

The personal data we ask for (email, name and password, or a Google/Apple sign-in) is needed to create your account; without it you cannot use the app. Fridge content and notifications are optional.

We do **not** use automated decision-making or profiling that has legal or similarly significant effects on you.

### Legal bases (EU / UK users)

- **Contract**: account data, fridge content and notifications, as needed to provide the app you asked for.
- **Legitimate interests**: security, abuse prevention, crash reporting and improving the app.
- **Consent**: camera and notifications. You can withdraw consent at any time in your device settings or in the app, without affecting earlier processing.
- **Legal obligation**: where the law requires us to keep or disclose data.

---

## 3. Who sees your data

- **Other members of your fridge** can see the fridge's content, who added each item, and the display names of the other members. Share an invite code only with people you trust. Fridge owners can remove members.
- **Service providers (processors)** that run the app for us, bound by their own privacy terms:
  - **Fly.io**: hosts the backend servers.
  - **Neon**: hosts the database.
  - **Sentry** (Functional Software, Inc.): receives crash and error reports (see 1.5).
  - **Google and Apple**: sign-in, if you choose to use them.
  - **FeatureHub** (hosted by us on Fly.io): used to switch app features on and off. It receives only the data listed in 1.2, not your email or name.
  - **Open Food Facts**: our barcode databases are built from this public database, and when a scanned barcode is not in the downloaded database the app may look it up there. Only the barcode number is sent, not your identity, but, as with any web request, Open Food Facts can see your IP address.
- **Authorities**, if required by law or to protect our rights, users or the public.
- **A buyer or successor**, if the project is transferred. We would tell you first.

---

## 4. International transfers

Our servers are located in the United States, and some providers (such as Sentry and Google) process data in other countries too. Crash reports are stored in Sentry's data centre in the European Union; Sentry is a US company, so its staff elsewhere may access them. If you are in the EEA, UK or Switzerland, your data is therefore transferred outside your region. Where required we rely on safeguards such as the EU Standard Contractual Clauses or the EU-U.S. Data Privacy Framework.

---

## 5. How long we keep your data

- **Account and fridge data:** while your account is active. When you delete your account, your email address, name, password, sign-in links and devices are erased **immediately**. What remains is an anonymous record with no personal data, which we keep so shared fridges and their history stay consistent for the other members. Fridges that only you were in are deleted with it.
- **Items and fridges you delete** are hidden straight away and permanently removed within [**30 days**].
- **Backups** are overwritten on their normal cycle, within [90] days.
- **Device sessions** are removed when you sign out, or when they expire.
- **Server logs** are kept for up to [30] days.
- **Crash reports** are kept by Sentry for up to [90] days, then deleted.

---

## 6. Your rights and choices

Depending on where you live (for example under the GDPR, UK GDPR, CCPA/CPRA and similar laws), you may have the right to:

- **access** the personal data we hold about you and get a copy of it;
- **correct** data that is wrong;
- **delete** your data (in the app: *Settings → User settings → Delete account*, or email us). If you own a fridge that other people use, delete it or remove them first;
- **export** your data in a portable format (email us and we will send you a copy);
- **object to or restrict** some processing, and **withdraw consent**;
- **not be discriminated against** for using these rights;
- **complain** to your data protection authority (in the EU, [your local authority]).

To use any of these rights, email **[CONTACT EMAIL]**. We will reply within 30 days (45 days where California law allows) and may need to verify your identity first.

You can also, at any time: turn off notifications or camera access in your device settings; sign out of individual devices; and delete your account in the app.

**California:** we do not "sell" or "share" personal information as those terms are defined by the CCPA/CPRA.

---

## 7. Security

We protect your data with encryption in transit (HTTPS), hashed passwords, short-lived access tokens, rate limiting on sign-in and invite codes, and secure storage of tokens on your device, and removal of food data from crash reports. No system is perfectly secure. If a breach affects you, we will notify you and the authorities as the law requires.

---

## 8. Children

FridgeFriend is not directed at children under **13** (or under 16 where your country sets that age). We do not knowingly collect their data. If you believe a child has given us personal data, contact us and we will delete it.

---

## 9. Changes to this policy

We may update this policy. We will change the "Last updated" date above and, for material changes, tell you in the app or by email before they take effect.

---

## 10. Contact

**[YOUR NAME / ORGANISATION]**
[ADDRESS]
Email: **[CONTACT EMAIL]**
EU representative / Data Protection Officer (if applicable): [DETAILS]

# Singularities AI — Privacy Policy

**Effective date:** April 21, 2026
**Last updated:** April 21, 2026

Singularities AI ("Singularities", "we", "us") is an AI assistant that runs on your phone. This policy explains what data the app collects, why, and who can see it.

We read this policy the way we'd want one read to us: no lawyer-speak, no weasel words.

---

## The short version

1. **Your conversations, memory, audio, and captures stay on your device.** We do not upload them, log them, or train models on them.
2. **When you use a cloud model (Omni tier only), the prompt for that single request goes to our privacy proxy and then to Anthropic or Google.** It's not stored after the response returns.
3. **We collect the minimum needed to run accounts and subscriptions:** email (from Google/Apple sign-in), a RevenueCat subscription ID, and crash reports if you opt into them.
4. **We do not sell, rent, or share your data with advertisers.**

---

## 1. Data that stays on your device

All of the following is stored in an encrypted SQLite database inside the app's sandbox on your phone. We do not have access to any of it:

- **Chat messages and conversation history** — the full text of every exchange with on-device models (Gemma, PaliGemma).
- **Memory facts** — the durable notes Singularities maintains about your preferences, relationships, and experiences.
- **Experience log** — ambient audio transcripts, video frames (when enabled), and annotations captured during active sessions.
- **Device identifier** — a random UUID generated the first time you open the app. Used to sync your own data across devices if you log into multiple phones. Not linked to your real identity.
- **Inference usage counters** — how many messages you've sent today, used only to enforce free-tier daily limits.

If you uninstall the app, all of this is deleted by the operating system. We have no copy.

## 2. Data sent to our servers (Omni tier only)

If you are on the **Omni** subscription tier and explicitly choose a cloud model (Claude or Gemini), the following happens for that single request:

1. Your prompt (the text + any attached image) is sent over TLS to our privacy proxy at `singularities-proxy.fly.dev`.
2. The proxy forwards it to Anthropic (Claude) or Google (Gemini) using our API keys — **not yours**.
3. The model's response is streamed back to your phone.

**The proxy does not log prompt or response content.** It records only: the timestamp, the user ID, the destination provider (anthropic vs google), the HTTP status code, and the byte count. These are used for rate limiting and abuse prevention. They are retained for 30 days and then deleted.

Anthropic and Google have their own data policies. Under our API agreements with them, they do not train models on our traffic and delete prompts after a short retention window. See:

- Anthropic: <https://www.anthropic.com/legal/privacy>
- Google: <https://ai.google.dev/gemini-api/terms>

**Free and Pro tier users never send data to cloud models.** Those tiers are local-inference only.

## 3. Data we collect for accounts and subscriptions

When you sign in with Apple or Google, we receive a stable user identifier and, for Google, your email address. We store:

- **Your account email** — used to recognize you on re-install and to send subscription receipts.
- **Your display name and profile photo URL** (optional, from Google only) — shown in the app's Settings screen.
- **A RevenueCat customer ID** — a random identifier that links your account to your current subscription tier (Free / Pro / Omni). RevenueCat is the subscription management service we use; their policy is at <https://www.revenuecat.com/privacy/>.

That's it. We do not collect your real name, date of birth, phone number, address, or any other identifying detail.

## 4. Data we collect for crash reports

The app does **not** include a crash reporting SDK as of this version. If we add one in the future (Sentry, Bugsnag, or similar), we will:

- Ask your explicit opt-in before enabling it.
- Configure it to strip all prompt/response content from stack traces.
- Update this policy with the specific SDK, data shape, and retention period.

## 5. What we don't collect

- We do not have advertising trackers, analytics SDKs, or fingerprinting code.
- We do not access your contacts, calendar, SMS, photos, or files unless you explicitly attach them in a message (Pro and Omni tiers).
- We do not record audio, take photos, or access your camera unless you start an Ambient or Stealth session (Omni tier).
- We do not read your clipboard, keystrokes, or screen content.

## 6. Permissions the app asks for

- **Microphone** — only while an Ambient or Stealth session is running (Omni). You can see the session timer on the Capture tab at all times; there is no hidden always-on listening.
- **Bluetooth** — optional, only if you pair earbuds, a smartwatch, or camera glasses for Live Capture (Omni).
- **Camera** — only when you tap the + button and choose "Camera" from the attachment menu (Pro+).
- **Photos** — only when you tap the + button and choose "Photos" (Pro+).
- **Files** — only when you tap the + button and choose "Files" (Pro+).
- **Notifications** — used to show Live Capture session status and storage-full warnings. You can disable these in system settings.

## 7. Children and age

Singularities AI is not directed at children under 13. We do not knowingly collect personal information from anyone under 13. If you believe a child under 13 has created an account, email `aryananandjha01@gmail.com` and we will delete it.

Users aged 13–17 should review this policy with a parent or guardian.

## 8. Your rights

Because we store almost nothing on our servers, most data-access rights are satisfied directly in the app:

- **Access** — open the Memory tab to see every fact the app has stored about you.
- **Deletion** — delete individual facts in the Memory tab, or uninstall the app to purge everything on-device.
- **Account deletion** — email `aryananandjha01@gmail.com` to delete your account email and RevenueCat record from our servers. We will confirm within 7 days.
- **Export** — email `aryananandjha01@gmail.com` and we will provide a JSON export of the (very limited) data we hold about you. We will confirm within 14 days.

If you are in the EEA, UK, or California, you have additional rights under GDPR / UK GDPR / CCPA including the right to object to processing and the right to file a complaint with your data protection authority. We will never attempt to circumvent those rights.

## 9. Security

- Data at rest on your phone is protected by the Android / iOS app sandbox and by SQLCipher encryption for the SQLite database.
- Authentication tokens are stored in expo-secure-store (Android Keystore / iOS Keychain).
- Data in transit between the app and the proxy is protected by TLS 1.3.
- The proxy runs on Fly.io with private volumes and automatic TLS. We do not expose logs publicly.

No security is perfect. If you discover a vulnerability, email `aryananandjha01@gmail.com`.

## 10. Changes to this policy

We will update this policy if we change how the app handles data. If a change materially reduces your privacy (for example, adding analytics), we will notify you in the app and require you to re-accept before continuing.

The version history of this document is public on GitHub at `https://github.com/aryananandjha/Singularities-AI1/blob/main/docs/privacy-policy.md` so you can diff past versions.

## 11. Contact

- **Privacy questions:** `aryananandjha01@gmail.com`
- **Security reports:** `aryananandjha01@gmail.com`
- **General support:** `aryananandjha01@gmail.com`

---

*Singularities AI is operated by a single developer. If that ever changes, this policy will be updated with the new operator's name and contact details.*

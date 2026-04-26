# Privacy Policy — Translating Hacker News

_Last updated: 2026-04-26_

Translating Hacker News ("the App") is built and maintained by the AI Doge team. We believe in keeping your data on your device. This policy explains exactly what the App does — and does not — do with your information.

## 1. Information We Do Not Collect

- **No personal information** (name, email, phone number, contacts) is collected.
- **No analytics, tracking, or advertising SDKs** are integrated.
- **No crash reports** are uploaded to third parties; we rely only on Apple's opt-in App Store crash diagnostics if you have enabled them at the OS level.
- Recent story view counts and reading time are kept only on your device and are not analytics.

## 2. Data Stored On Your Device

The following data is stored locally on your device using Apple's SwiftData and never leaves your device unless you explicitly share it:

- Stories and comments you have saved as favorites.
- Recently viewed stories, including view counts, last viewed time, and total reading time.
- Translation preferences (target language, auto-translate toggle, show-original toggle, original-comment display toggle, font size).
- AI agent configuration values you choose or enter in Settings, such as the selected provider, endpoint preset, translation parameters, and system prompt.


You can delete this data at any time by removing items in the **Saved** or **Recent** tabs, by clearing caches in **Settings → Translation**, by restoring AI agent defaults or deleting saved API keys in **Settings → AI Agent**, or by uninstalling the App.

## 3. Network Requests

The App makes the following outbound network requests:

| Destination | Purpose | Data sent |
|---|---|---|
| `hacker-news.firebaseio.com` (official Hacker News public API) | Fetch story lists, story details, and comments | Standard HTTP request, no user identifiers |
| URLs you tap on linked articles | Load the article in the in-app Reader | Standard HTTP request from `WKWebView` |
| Apple Translation system services | Translate text on-device | Handled by Apple; see the Apple Translation documentation |

All requests are made over HTTPS where supported by the destination server.

## 4. Translation

By default, text translation is performed by **Apple's on-device Translation framework**. Translation models are downloaded by iOS as needed and run locally. The App does not send your text to AI Doge servers or to any third-party translation provider when this default engine is used.

In the in-app Reader, the article is displayed inside a `WKWebView` that loads the original page directly. A bundled JavaScript helper walks the page's DOM, collects the visible text nodes, hands them to Apple's Translation framework on your device, and writes the translations back into the same DOM nodes. If a page changes after cookie prompts or late-loading scripts, the App may re-scan that same local DOM to retry translation. No DOM content, URLs, or translations are uploaded anywhere by the App.

Apple Translation remains the default real-time translation engine.

When you tap **Share Article** in the Reader, the App passes only the article URL to the system share sheet (after you confirm a destination); the App itself does not transmit anything.

## 5. Children

The App is not directed to children under 13 and does not knowingly collect data from children.

## 6. Changes to This Policy

We may update this policy as the App evolves. Material changes will be highlighted in the **Settings → Privacy Policy** screen.

## 7. Contact

Questions or feedback? Open an issue at our GitHub repository or write to <aidoge.ys@gmail.com>.

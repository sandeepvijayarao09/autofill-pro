# Security Policy — AutoFill Pro

## Reporting a vulnerability

Report privately through GitHub's **Report a vulnerability** on the repository's Security
tab rather than opening a public issue. Expect an acknowledgement within 7 days.

## Why this extension warrants care

AutoFill Pro holds `<all_urls>` and stores personal data — name, address, work history,
and possibly an API key. Reports in these areas are especially welcome:

- **Profile data written to a page that did not ask for it**, or to a hidden field
- **A site reading the profile out of the extension** through the content script,
  `postMessage`, or a leaked global
- **The API key being readable** by page scripts, or sent anywhere other than NVIDIA
- **Filling without user action** — the extension must only fill on an explicit click or
  the keyboard shortcut
- **Injection through the resume import path** (PDF parsing) leading to script execution
- **Redaction failures** — `redact.js` failing to mask something it should
- Filling into password fields or payment fields

## Out of scope

- A site simply not being recognised by the field patterns
- NVIDIA's API behaviour, or the quality of AI answers
- Attacks requiring a malicious extension already installed with equal permissions

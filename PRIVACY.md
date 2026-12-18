# Privacy Policy — AutoFill Pro

**Last updated:** 2026-12-01 · **Applies to:** AutoFill Pro 1.1.0 and later

A hosted copy of this policy lives in [privacy_policy.html](privacy_policy.html). The
Chrome Web Store requires a public URL for it; keep the two in step.

## The short version

- Your profile stays in your browser. There is no account and no server of ours.
- The developer receives **nothing** from this extension — no analytics, no telemetry,
  no error reporting, no usage data.
- Without an AI key, **no data ever leaves your device.**

## What is stored, and where

| Data | Where | Leaves your device? |
|---|---|---|
| Your profile (the 44 fields) | `chrome.storage` in your browser | No |
| Your resume text, if you import one | `chrome.storage` | No |
| Your AI API key, if you add one | `chrome.storage` | Only as the auth header to that provider |
| Settings | `chrome.storage` | No |

Uninstalling the extension removes all of it. Nothing is synced to us because there is
nowhere to sync it to.

## The optional AI feature

AutoFill Pro fills its 44 known fields by pattern matching, entirely on your device.

Custom free-text questions ("Why do you want to work here?") are the only thing that can
use AI, and only if **you** supply your own NVIDIA API key. When you do:

- The question text and the relevant parts of your profile are sent to NVIDIA's API.
- The request goes from your browser directly to NVIDIA. It does not pass through any
  server of ours.
- NVIDIA's handling of that data is governed by NVIDIA's own policy.

Remove the key and the feature stops. Everything else keeps working.

## Why the extension can read every site

AutoFill Pro requests `<all_urls>`. Job applications live on thousands of different
domains and applicant-tracking systems — Greenhouse, Lever, Workday, iCIMS, Taleo, Ashby
and each employer's own careers page. An allowlist would silently fail on the next site
you visit.

What that permission is used for, and nothing else:

- Reading the form fields on a page **when you click Fill or press Alt+Shift+F**
- Writing your profile values into those fields

The extension does not read page content in the background, does not track which sites
you visit, does not record what you fill, and does not transmit page content anywhere.

## Data we do not collect

No browsing history, no page content, no keystrokes, no analytics, no advertising
identifiers, no personal information of any kind reaching us. There is no "us" in the
data path at all.

## Children

AutoFill Pro is not directed at children under 13.

## Changes

Material changes are recorded in [CHANGELOG.md](CHANGELOG.md).

## Contact

Open an issue on the repository. See [SUPPORT.md](SUPPORT.md).

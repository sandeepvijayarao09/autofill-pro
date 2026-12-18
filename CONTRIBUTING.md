# Contributing to AutoFill Pro

## Setup

```bash
npm install
```

Load the extension: open `chrome://extensions`, turn on **Developer mode**, click
**Load unpacked**, and select this folder.

## Tests and linting

```bash
npm test
npx eslint .
```

Field patterns are tested against label sets captured from 46 job sites and applicant
tracking systems. **Adding a pattern means adding a fixture.**

## Adding support for a site

1. Capture the field labels the site uses.
2. Add them to the fixtures under `test/`.
3. Extend `patterns.js` until the fixture passes.
4. Confirm you have not broken another ATS: run the full suite.

## Ground rules

- **Fill only on explicit user action** — a click or `Alt+Shift+F`. Never on page load.
- **Never fill password or payment fields.**
- **The profile never leaves the device** except through the AI path, which requires a
  user-supplied key and sends only the question and relevant profile fields.
- **No analytics, ever.** This extension's whole claim is that it reports nothing.
- Any change to what is read or sent must update [PRIVACY.md](PRIVACY.md) *and*
  [privacy_policy.html](privacy_policy.html) in the same pull request.

## Making a change

1. Branch from `main`, one concern per pull request.
2. Update [CHANGELOG.md](CHANGELOG.md) under `[Unreleased]`.
3. Bump `version` in `manifest.json` only in release commits, not feature commits.

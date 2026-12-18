# Release Runbook — AutoFill Pro

Target store: **Chrome Web Store** (works in Chrome, Edge, Brave and other Chromium
browsers). The same package can be submitted to the Edge Add-ons store.

## The one thing that will decide this review

AutoFill Pro requests `<all_urls>` **and** handles personal data. That combination gets
the closest scrutiny the Chrome Web Store applies, and it is the most common reason
extensions like this are rejected or removed.

Everything in section 2 exists to answer that single concern. Do not submit without it.

## 1. Pre-submission checks

- [x] `npm test` passes — 13 tests, including the redaction suite.
- [x] `npx eslint .` is clean.
- [x] `node_modules/` is **not** in the uploaded ZIP. `npm run build` stages an
      allowlist and now fails if anything else appears, so this is enforced, not trusted.
- [x] No `console.log`/`debug`/`info` at all in the shipped files.
- [ ] `manifest.json` version bumped, matching [CHANGELOG.md](CHANGELOG.md).
- [ ] Confirm there is no analytics or remote-code loading. Manifest V3 forbids remote
      code, and this extension should have none to begin with.
- [ ] `content_security_policy` stays `script-src 'self'; object-src 'self'`.

## 2. Permission justifications — write these into the dashboard

The Chrome Web Store requires a justification per permission. Weak answers here are what
cause rejections.

| Permission | Justification to paste |
|---|---|
| `<all_urls>` | "Job applications are hosted on thousands of employer domains and applicant tracking systems (Greenhouse, Lever, Workday, iCIMS, Taleo, Ashby, and each employer's own careers site). The extension cannot know in advance which domain a user's application is on, so a host allowlist would silently fail. The permission is used only to read and fill form fields on the page the user is actively on, and only when the user clicks Fill or presses Alt+Shift+F." |
| `storage` | "Stores the user's own profile data (name, contact details, work history) locally in the browser so it can be reused across applications. Nothing is transmitted to the developer." |
| `activeTab` | "Identifies the tab the user invoked the extension on, so filling is scoped to that page." |
| `webNavigation` | "Detects page navigation within an application flow so the extension can offer to fill the next step of a multi-page application." |

- [ ] **Single purpose statement:** "AutoFill Pro fills job application and web forms with
      the user's own saved profile data."
- [ ] **Remote code:** answer **No**.
- [ ] **Data usage disclosures:** tick *Personally identifiable information* and
      *Website content*; certify that data is **not sold**, **not used for purposes
      unrelated to the single purpose**, and **not used for creditworthiness or lending**.

## 3. Privacy policy — blocker

- [ ] Host [privacy_policy.html](privacy_policy.html) at a public URL.
- [ ] Paste that URL into the dashboard. An extension handling personal data cannot be
      published without it.
- [ ] Confirm it matches [PRIVACY.md](PRIVACY.md) — reviewers do read it, and a
      contradiction between the two is worse than having only one.

## 4. Store assets

| Asset | Spec | Status |
|---|---|---|
| Icon | 128×128 PNG | [x] `icons/icon128.png` |
| Screenshots | 1280×800 or 640×400, up to 5 | [ ] partly — `docs/screenshot-fill.png`, `docs/screenshot-popup.png` exist |
| Small promo tile | 440×280 | [ ] |
| Marquee promo tile | 1400×560 (optional) | [ ] |

Screenshots must use **fictional profile data**. Never ship a screenshot containing your
real address, phone number or email — it becomes public and permanent.

## 5. Build the package

```bash
npm test
npm run build
```

Use `npm run build`. **Do not build the ZIP by hand.**

`scripts/build.mjs` copies an explicit allowlist of runtime files into a clean staging
directory and zips only that. A hand-rolled `zip -r . -x ...` works the other way round:
it takes everything and subtracts a denylist, and anything you forget to subtract ships.

That is not hypothetical. An earlier version of this runbook recommended exactly such a
command, and the ZIP it produced contained **`inject_profile.js`** — a real profile with
a name, home address, date of birth, phone number, and self-identification answers
covering gender, race, disability and veteran status. `.gitignore` had always excluded
that file from the repository, but nothing stopped it from being packaged. Uploading that
ZIP would have published all of it to every user who installed the extension.

`build.mjs` now fails the build if anything outside the allowlist reaches staging, and
fails separately on `inject_profile.js`, `.env` and `node_modules` even if someone adds
them to the allowlist by mistake. The two checks are independent on purpose.

- [ ] Confirm the build prints `allowlist check: N files, no stowaways ✓`.
- [ ] Check the manifest for yourself before uploading:
      `unzip -l dist/autofill-pro-v*.zip`
- [ ] Unzip the result into a clean folder and load it unpacked. If it does not work from
      the ZIP, it will not work for users.

## 6. Submit

- [ ] Upload to the Chrome Web Store Developer Dashboard (one-time $5 registration fee).
- [ ] Fill the listing from [store/listing.md](store/listing.md).
- [ ] Expect **several days to a few weeks** for review given `<all_urls>` plus personal
      data. Submit well ahead of any deadline.

## 7. After publishing

- [ ] Tag the release and attach the ZIP to a GitHub Release.
- [ ] Move `[Unreleased]` in [CHANGELOG.md](CHANGELOG.md) under the version.
- [ ] Watch for the store's periodic re-review of broad-permission extensions; keep the
      justifications current as the extension changes.

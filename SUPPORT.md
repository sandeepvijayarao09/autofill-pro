# Support — AutoFill Pro

## Before you file

1. Reload the page. Content scripts do not run on tabs opened before the extension was
   installed or updated.
2. Open the popup and confirm your profile actually has values saved.
3. Try `test/fixtures/plain_application.html` from this repo. If that fills correctly,
   the problem is specific to the site, which is useful to know.

## Getting help

Open an issue with:

- The site or applicant-tracking system (Greenhouse, Workday, Lever, …)
- Which fields filled and which did not
- Your browser and version
- Whether you have an AI key configured
- A screenshot of the form, with your own data blanked out

**Never paste your API key or your filled personal data into an issue.**

## Common problems

| Symptom | Likely cause |
|---|---|
| Nothing fills | Page was open before install — reload it |
| Some fields fill, others do not | The site labels those fields in a way the patterns do not match yet. Report the site; patterns are tested against 46 real ATS field sets |
| Fills the wrong value | Two fields share an ambiguous label; report it with the label text |
| Nothing fills inside the form area | The form is in an iframe from another origin that blocks extensions |
| Custom questions stay empty | Expected without an AI key — only the 44 known fields are pattern-filled |
| AI answers fail | Check the key is valid and has quota; the request goes straight to NVIDIA |
| Alt+Shift+F does nothing | Another extension claimed the shortcut — rebind it at `chrome://extensions/shortcuts` |

## Security issues

Do not open a public issue. Follow [SECURITY.md](SECURITY.md).

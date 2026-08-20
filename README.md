# lomond-legal

Public legal and support pages for **Lomond Co LLC** apps, served by GitHub Pages.

This repo exists only so the pages have a public URL — the app source lives in a
private repo. Nothing here is part of any app build.

| Page | URL | Used for |
|---|---|---|
| `index.md` | https://stwrleafnub.github.io/lomond-legal/ | Apple **Support URL** (required to submit) |
| `privacy-policy.md` | https://stwrleafnub.github.io/lomond-legal/privacy-policy.html | Apple + Play **Privacy Policy URL** (required by both) |
| `terms-of-use.md` | https://stwrleafnub.github.io/lomond-legal/terms-of-use.html | Optional EULA link |

## Enabling Pages

Settings → Pages → Source = **Deploy from a branch** → Branch **main**, folder
**/ (root)** → Save. First build takes ~2 minutes.

## Keeping it accurate

The privacy policy makes affirmative negative claims — no data stored, no network
requests, no analytics or ad SDKs. Those were verified against the Vice Guide source
on 2026-08-20. **Re-check them whenever the app gains a dependency**, in particular:
`expo-updates`, `expo-notifications`, any analytics or crash reporter, any real
`REMOTE_CONTENT_URL`, or local persistence (AsyncStorage / MMKV / SecureStore). Each
of those makes a sentence in `privacy-policy.md` false, and Play's Data safety form
must always match this document.

## Custom domain later

Add a `CNAME` file containing the bare hostname (e.g. `lomondco.com`), point a DNS
CNAME record at `stwrleafnub.github.io`, then re-enter the domain under Settings →
Pages. Store URLs can be updated any time — changing a privacy policy URL after
submission does not trigger re-review.

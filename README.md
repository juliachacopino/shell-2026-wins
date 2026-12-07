# Shell CRM & Loyalty · 2026 wins

Scroll-driven site showcasing the 2026 milestones on the Shell account (WPP MAP Enterprise Solutions).

**Version:** final, 4 Dec 2026 (built from working version `1796415082-3c54`).

## Preview

The site is published with GitHub Pages from the `main` branch. Open the Pages link shown in the repo's **About** panel (or *Settings → Pages*).

The page is password-protected (StatiCrypt) with the same password screen as the Netlify version (black/light "Enter password" page with a lock icon). The site unlocks in the browser and stays unlocked on that device for 30 days. Ask Julia for the password.

Best viewed on desktop at 1000 px wide or more.

## What's in here

| Path | Contents |
| --- | --- |
| `index.html` | The site (encrypted with StatiCrypt) |
| `img/` | Images, hero video, trophy frames, icons |
| `fonts/` | Shell fonts and Inter |
| `.password-screen/template.html` | The password screen design (StatiCrypt template) |
| `robots.txt`, `.nojekyll` | Keeps search engines out; serves the folder as-is |

## Notes

- Only `index.html` is encrypted. Images, fonts and video are public to anyone who knows their exact address.
- The Export button (slides / PDF / images) loads two libraries from cdn.jsdelivr.net when pressed; everything else is self-contained.
- To update: encrypt the new unprotected `index.html` with `npx staticrypt index.html -p "<password>" --short --remember 30 -t .password-screen/template.html`, replace `index.html` (and `img/`, `fonts/` if they changed) and push to `main`.

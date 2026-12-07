# Shell CRM & Loyalty · 2026 wins

Scroll-driven site showcasing the 2026 milestones on the Shell account (WPP MAP Enterprise Solutions).

**Version:** final, 4 Dec 2026 (built from working version `1796415082-3c54`).

## Preview

The site is published with GitHub Pages from the `main` branch. Open the Pages link shown in the repo's **About** panel (or *Settings → Pages*).

The page is password-protected (StatiCrypt): visitors see a Shell-yellow password screen and the site unlocks in the browser. Ask Julia for the password. "Remember me" keeps it unlocked for 30 days.

Best viewed on desktop at 1000 px wide or more.

## What's in here

| Path | Contents |
| --- | --- |
| `index.html` | The site (encrypted with StatiCrypt) |
| `img/` | Images, hero video, trophy frames, icons |
| `fonts/` | Shell fonts and Inter |
| `robots.txt`, `.nojekyll` | Keeps search engines out; serves the folder as-is |

## Notes

- Only `index.html` is encrypted. Images, fonts and video are public to anyone who knows their exact address.
- The Export button (slides / PDF / images) loads two libraries from cdn.jsdelivr.net when pressed; everything else is self-contained.
- To update: replace `index.html`, `img/` and `fonts/` with a new protected build and push to `main`.

# Shell CRM & Loyalty · 2026 wins

Scroll-driven site showcasing the 2026 milestones on the Shell account (WPP MAP Enterprise Solutions).

**Version:** 7 Dec 2026 (built from working version `1796656214-c8ad`): birthday notification in the Communications tile; Shell favicon; export can be cancelled at any moment; new hero welcome read line by line, "The number that matters most" removed, project names above the headlines, Movable Ink click-to-open, faster logo switch.

## Preview

The site is published with GitHub Pages from the `main` branch. Open the Pages link shown in the repo's **About** panel (or *Settings → Pages*).

The page is password-protected (StatiCrypt) with the same password screen as the Netlify version (light "Enter password" page with a lock icon). The site unlocks in the browser and stays unlocked on that device for 30 days. Ask Julia for the password.

Best viewed on desktop at 1000 px wide or more.

## What's in here

| Path | Contents |
| --- | --- |
| `index.html` | The whole site in one file (encrypted with StatiCrypt): images, hero video, Shell fonts, Inter and the export libraries are all inside it, so it also opens offline from a download on any device |
| `.password-screen/template.html` | The password screen design (StatiCrypt template) |
| `robots.txt`, `.nojekyll` | Keeps search engines out; serves the folder as-is |

## Notes

- Everything is inside the encrypted `index.html`, so no image, font or video is reachable without the password.
- Nothing loads from other sites, including the Export button's two libraries (embedded).
- The file is about 30 MB, so the first load takes a moment on slow connections.
- To update: build the self-contained HTML, encrypt it with `npx staticrypt index.html -p "<password>" --short --remember 30 -t .password-screen/template.html`, replace `index.html` and push to `main`.

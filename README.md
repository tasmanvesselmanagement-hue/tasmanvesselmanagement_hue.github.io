# Tasman Vessel Management website

Live at **https://tasmanvesselmanagement.co.nz**, served by GitHub Pages from the `main` branch. Pushing to `main` updates the live site in a minute or two.

Plain HTML, CSS and a little JavaScript. No build step and no dependencies: open `index.html` in a browser to view it locally (the map and forms work best through a local server, e.g. `python3 -m http.server`).

## Files

| File | What it is |
|---|---|
| `index.html` | Home page. Styles and scripts are inline in the file. |
| `audit-check.html` | "Are you audit-ready?" self-check: 24 MOSS items with their Part 19 rule, score, and print or save the gaps. Ticks are kept in the visitor's browser (localStorage); nothing is sent anywhere. |
| `moss-audit-checklist.html` | The MOSS audit checklist guide. |
| `screens/` | App screenshots, all with made-up example data. `fleet-map.jpg` has the moving vessels painted out: the home page draws them over it. |
| `assets/` | Logo and icons. |
| `sitemap.xml`, `robots.txt` | For search engines. |
| `CNAME` | The custom domain, for GitHub Pages only. |

## What runs in the browser

All in `index.html`, no server needed:

- **Fleet map playback** (The whole business section): two example vessels move along fixed tracks over `screens/fleet-map.jpg`, with play/pause and a draggable timeline. It starts playing when it scrolls into view. Track points are in SVG units of a 2576×1449 viewBox over the image. Visitors who prefer reduced motion get the finished tracks.
- **Build your plan** (Modules): "Add to plan" on each module. Roster adds Schedule; removing Schedule removes Roster. The plan fills the bar under the modules and the contact form.
- **Notice banner**: closing it is remembered per browser (`tvm-banner-closed` in localStorage).
- **Day / Night watch slider** (Built for the deck).

## Moving it to blnk

The design for this site is also a Claude Design canvas, "TVM website design". The canvas is a picture of the site, not code: take the code from this repo. Things to wire up when the site moves to blnk:

1. **Hosting and domain.** The domain's DNS points at GitHub Pages. Move it to the blnk host once the site is up there.
2. **Banner.** The text is in the page. The blnk Website CMS serves banners (`GET /public/website/content?type=banner&page=`), which would let the team change it without editing code.
3. **Announcement pop-up.** In the canvas, not on the site yet. The CMS's announcement type covers it, including showing once per browser.
4. **Enquiry form.** It posts to Formspree (form `maejeyev`), which emails the team. Fields: `name`, `operator`, `email`, `plan` (e.g. "The core + Asset Manager + Safety") and `message`. It could post to blnk enquiries instead.
5. **Guides.** The canvas also has a Guides list page. On the site today, guides are a section on the home page plus one page per guide.

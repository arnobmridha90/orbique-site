# orbiqueglobal.com

The Orbique Global group website. One static page (`index.html`) plus two wordmark images, no build step.

- Hosted on Vercel, project `orbique-global`, Root Directory `orbiqueglobal/`; every push to `main` goes live.
- Source of the page lives in the Orbique Claude project (`orbique-site/corporate/`: `copy-final.json` + `template.html`, built with `build.py`). Copy the built `index.html` here to update.
- Fonts (`fonts/`) and the three.js library (`vendor/`) are served from this site, so visitors' IP addresses don't go to Google or Cloudflare. When copying a newly built `index.html` here, keep `/fonts/fonts.css` and `/vendor/three-r128.min.js` instead of the Google Fonts and cdnjs links (or change `template.html` once).

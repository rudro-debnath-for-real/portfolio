# Rudro Debnath - Portfolio

Personal portfolio website for **Rudro Debnath** — Computer Science and Engineering student at the University of Global Village, competitive programmer, and software developer.

**Live site:** https://merudro.vercel.app/

## Overview

This repository contains the static source for the live portfolio deployed on Vercel. It presents Rudro's verified profile, skills, projects, competitive programming background, education, and contact information.

## Features

- Responsive single-page portfolio (HTML/CSS/JS, no build step)
- Dark/light theme toggle with `localStorage` persistence
- Animated hero, scroll reveals, counters, and skill bars
- SEO: canonical URL, Open Graph/Twitter metadata, JSON-LD Person/WebSite/ProfilePage schema, `robots.txt`, `sitemap.xml`
- Accessibility: semantic HTML, skip link, labels, keyboard navigation support
- Contact form integrated with Google Forms (hidden iframe submission)

## Run locally

Open `index.html` directly, or serve the folder:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Project structure

| File | Purpose |
| --- | --- |
| `index.html` | Page content, metadata, and structured data |
| `styles.css` | Styles, themes, layout, and responsive rules |
| `script.js` | Theme toggle, navigation, animations, and contact form behavior |
| `assets/` | Images and icons used by the site |
| `robots.txt` | Crawler rules and sitemap reference |
| `sitemap.xml` | Sitemap for search engines |
| `vercel.json` | Security/cache headers for Vercel |

## Deployment

- **Primary (live):** Vercel - https://merudro.vercel.app/
- **GitHub repo:** https://github.com/rudro-debnath-for-real/portfolio

## Contact

- Email: serenufa.ciba@ugv.edu.bd
- GitHub: https://github.com/rudro-debnath-for-real
- Codeforces: https://codeforces.com/profile/rudro1866
- LinkedIn: https://www.linkedin.com/in/rudro-debnath/

## Notes

- The contact form posts to a Google Form via hidden iframe submission because Google Forms does not allow cross-origin `fetch()` confirmation from the browser.
- Theme choice is stored in `localStorage`.
- No runtime dependencies or build step required.

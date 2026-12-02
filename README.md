# Rudro Debnath — Portfolio

Personal portfolio website for **Rudro Debnath** — competitive programmer and software developer, CSE student at University of Global Village, Bangladesh.

**Live site:** https://merudro.vercel.app/

## Overview

This repository contains the static source for the live portfolio deployed on Vercel. It presents Rudro's profile, skills, projects, competitive programming background, education, and contact information.

## Features

- Responsive single-page portfolio (HTML/CSS/JS, no build step)
- Dark/light theme toggle with `localStorage` persistence
- Animated hero, scroll reveals, counters, and skill bars
- SEO basics: canonical URL, Open Graph/Twitter meta, JSON-LD Person schema, `robots.txt`, `sitemap.xml`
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

## Deployment

- **Primary (live):** Vercel — https://merudro.vercel.app/
- **GitHub repo:** https://github.com/rudro-debnath-for-real/portfolio

The repository also contains a GitHub Pages workflow (`.github/workflows/static.yml`), but the canonical production site is the Vercel deployment above.

## Contact

- Email: rudro12521049cse@gmail.com
- GitHub: https://github.com/rudro-debnath-for-real
- Codeforces: https://codeforces.com/profile/rudro1866
- LinkedIn: https://www.linkedin.com/in/rudro-debnath/

## Notes

- The contact form posts to a Google Form via hidden iframe submission because Google Forms does not allow cross-origin `fetch()` confirmation from the browser.
- Theme choice is stored in `localStorage`.
- No runtime dependencies or build step required.

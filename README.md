# Evolyn website

A responsive, animated, SEO-oriented static website built with plain HTML, CSS and JavaScript. No build tools, frameworks, backend or database are required.

## Pages and files

- `index.html` — main Evolyn landing page
- `guides.html` — learning and productivity guide directory
- `student-productivity.html` — practical student productivity guide
- `study-focus-timer.html` — how to use a focus timer for studying
- `subject-management.html` — how to organise college subjects and a syllabus
- `styles.css` — responsive design, mock dashboard and animations
- `script.js` — mobile navigation, scroll reveal and FAQ behavior
- `favicon.svg` — site icon
- `robots.txt` and `sitemap.xml` — crawler instructions and page sitemap

## Run locally

Open `index.html` in your browser, or start a local static server from this folder:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000`.

## Before publishing

1. Replace every occurrence of `https://evolyn.in` in the HTML files and `sitemap.xml` with your final canonical website URL.
2. Replace the sitemap URL in `robots.txt` with your final domain.
3. Confirm the app feature descriptions match the version you actually release.
4. Add real app screenshots, store links, contact details and Privacy Policy / Terms pages when they exist. The dashboard visuals on the homepage are illustrative UI mockups, not screenshots of the live app.
5. Deploy the folder to GitHub Pages, Netlify or Cloudflare Pages.
6. Set up Google Search Console for the verified domain and submit `/sitemap.xml`.

## SEO included

The pages include unique titles and descriptions, canonical URL placeholders, Open Graph metadata, semantic headings, internal links, a sitemap and a robots file. The article pages target specific informational searches related to student productivity, study timers and subject management. Do not create many near-duplicate pages just to target keywords; expand the guides with original examples and keep them accurate as the app changes.

Search indexing and ranking are not guaranteed. Results depend on crawlability, content quality, competition, backlinks, site reputation, page performance and whether the content satisfies the searcher's intent.

# rayendhahri.com

Rayen Dhahri's research website. Static HTML, CSS, and JavaScript hosted on GitHub Pages at [rayendhahri.com](https://rayendhahri.com). No build step or package installation is required.

## Structure

```text
index.html          Introduction, news, selected papers, research interests
publications.html   Full entries by year: authors, abstracts, figures, links, BibTeX
about.html          Biography, background, and certifications
projects.html       Research links and filterable engineering archive
cv.html             Experience, education, skills, and printable CV
blog.html           Research and engineering notes
blog/               Individual posts and authoring template
assets/img/         Paper figures, portrait, tiny-me figure, share card, favicons
assets/papers/      Papers approved for public distribution
css/site.css        The single stylesheet: tokens, layouts, light/dark, print
js/main.js          Themes, mobile navigation, filters, BibTeX copy, CV printing
feed.xml            RSS feed
sitemap.xml         Search-engine sitemap
llms.txt            Plain-text summary for AI assistants: papers, status, links
```

## Local preview

From the repository directory, run `python -m http.server 8000 --bind 127.0.0.1`, then visit `http://127.0.0.1:8000`. A static server is sufficient.

## Research updates

- The homepage highlights PhysDNet, Quant-Trim, and Shaving Weights. Detailed entries live on `publications.html` with stable anchors.
- Use exact author lists, years, and venue distinctions. Quant-Trim is a EurIPS 2025 **workshop** paper.
- The PhysDNet emergency-response image is an application illustration. Its caption distinguishes that potential application from reported benchmark results.
- Quant-Trim and SpaM use original Figure 1 images extracted from the supplied public papers. All three featured papers have directly accessible PDF files.
- PhysDNet is published (NeurIPS 2026, arXiv:2611.10376). Keep its status explicit in the entry, the news list, the ScholarlyArticle JSON-LD on `publications.html` and `llms.txt`, and keep under-review news clearly separate from it.
- "Coordination, Not Occlusion" is accepted to the AAMAS 2027 proceedings. Add its author list, PDF link, BibTeX and JSON-LD when the camera-ready is public; do not host the anonymous submission PDF.
- Each publication entry carries a copyable BibTeX block. The PhysDNet PDF is the NeurIPS 2026 camera-ready; code lives at github.com/Heatdh/PhysDnet.
- Keep anonymous and unpublished submissions out of the repository, including PDFs, figures, titles, method names, distinctive results, and source notes. The site may name the venues where work is under review (currently ICLR and CVPR 2027) but nothing that identifies a submission.

## Publishing a note

1. Copy `blog/_post-template.html` to `blog/YYYY-MM-DD-slug.html` and fill every placeholder.
2. Copy the list item at the top of `blog.html`, update it, and paste it first (newest first).
3. Add the item to `feed.xml` and its URL to `sitemap.xml`.
4. Commit and push to the deployment branch when ready. GitHub Pages publishes the static files.

## Shared design

Every page loads `css/site.css` only. The system is deliberately quiet: warm paper and graphite surfaces, thin rules, Space Grotesk headings, Inter body text, JetBrains Mono annotations, and one teal accent. No background imagery, glow, blur, or scroll animation; original scientific figures sit on clear white surfaces. The light theme is the default; the navigation toggle persists the visitor's choice when storage is available. Content remains visible without JavaScript. Mobile navigation and archive filters use accessible buttons. The CV supports the browser's print/save-as-PDF flow with a dedicated print layout.

## Favicon, portrait and personal touches

The favicons (`favicon-32.png`, `favicon-192.png`, `apple-touch-icon.png`, root `favicon.ico`) come from one flat illustration of Rayen on a hovering cloud; the nav shows the name only. The home hero uses one real portrait (`rayen-portrait.webp`), also used on the share card (`og-card.png`). The collectible-figure image and the "note on cringiness" live at the bottom of `about.html`, not on the home page. Bump the `?v=` query on the icon links when the icons change.

The Notes page (`blog.html`) and feed still exist but are not linked from the navigation until there are a few real posts; to bring it back, re-add `<li><a href="blog.html">Notes</a></li>` to the nav list on every page.

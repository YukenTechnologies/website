# yukentechnologies.com

The public website for Yuken Technologies. Plain static files, served by GitHub Pages from the repository root at the address in `CNAME`. There is no build step.

## Files

- `index.html`, `platform.html`, `about.html`, `contact.html`: the main pages.
- `disclaimer.html`, `privacy.html`, `terms.html`: legal pages. Privacy and terms are placeholders.
- `404.html`: shown by GitHub Pages for a missing address. Its links start from the site root.
- `assets/site.css`: the one stylesheet. Every colour is set in its first section.
- `assets/site.js`: the mobile menu.
- `assets/`: favicon, touch icon and the share image.
- `robots.txt`, `sitemap.xml`.

The header and footer are repeated in each page, so a change to either has to be made in every HTML file.

## Preview

    python3 -m http.server 5088 --bind 127.0.0.1

Then open http://127.0.0.1:5088/.

## Publish

`main` is the live site. Merge to `main` and push. It is live a minute or so later.

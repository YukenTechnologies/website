# yukentechnologies.com

The public website for Yuken Technologies. Plain static files, served by GitHub Pages from the repository root at the address in `CNAME`. There is no build step.

For now the site is a holding page: the name and the mark, and nothing else. The full site is being redesigned and is not kept in this repository until it is ready to be shown, because the repository is public. The pages that were here before are in its history (the commit before "Holding page").

## Files

- `index.html`: the holding page.
- `404.html`: the same page, shown by GitHub Pages for a missing address.
- `assets/holding.css`: its one stylesheet.
- `assets/`: favicon and touch icon.
- `robots.txt`.

## Preview

    python3 -m http.server 5088 --bind 127.0.0.1

# MorpheDeck — showcase site

Static landing page for [MorpheDeck](https://github.com/Okazakee/morphedeck), the self-hosted Morphe patch control deck.

Served at **https://morphedeck.okazakee.dev** through Nginx Proxy Manager → GitHub Pages.

No build step: `index.html`, `styles.css` and `assets/` are deployed as-is by `.github/workflows/pages.yml`.

## Local preview

```bash
python3 -m http.server 8080
```

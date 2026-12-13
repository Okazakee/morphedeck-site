# MorpheDeck — showcase site

Static landing page for [MorpheDeck](https://github.com/Okazakee/morphedeck), the self-hosted Morphe patch control deck.

Served at **https://morphedeck.okazakee.dev** by **Cloudflare Pages** (project `morphedeck`, account `okazakee`).

No build step: `index.html`, `styles.css` and `assets/` are uploaded as-is with `wrangler pages deploy`.

## Deploy

Push to `main`: GitHub Actions (`.github/workflows/pages.yml`) builds the static bundle and deploys it to Cloudflare Pages. The workflow uses the repo secret `CLOUDFLARE_API_TOKEN` (a Pages:Write-only token) and the repo variable `CLOUDFLARE_ACCOUNT_ID`.

Manual deploy from a checkout:

```bash
mkdir -p dist && cp index.html styles.css .nojekyll dist/ && cp -r assets dist/
CLOUDFLARE_API_TOKEN=$(cat ~/hermes-workspace/.secrets/morphedeck_pages_token) \
CLOUDFLARE_ACCOUNT_ID=12db9c0128aeac79ce011329c9098822 \
npx wrangler@4 pages deploy dist --project-name=morphedeck --branch=main
```

## Local preview

```bash
python3 -m http.server 8080
```

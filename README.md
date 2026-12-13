# MorpheDeck — showcase site

Static landing page for [MorpheDeck](https://github.com/Okazakee/morphedeck), the self-hosted Morphe patch control deck.

Served at **https://morphedeck.okazakee.dev** by **Cloudflare Pages** (project `morphedeck`, account `okazakee`).

No build step: `index.html`, `styles.css` and `assets/` are uploaded as-is with `wrangler pages deploy`.

## Deploy

```bash
CLOUDFLARE_API_TOKEN=$(cat ~/hermes-workspace/.secrets/cf_ops_token) \
CLOUDFLARE_ACCOUNT_ID=12db9c0128aeac79ce011329c9098822 \
npx wrangler pages deploy . --project-name=morphedeck --branch=main
```

## Local preview

```bash
python3 -m http.server 8080
```

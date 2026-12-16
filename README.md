# Zohaib Ahmed — Portfolio

Web designer & developer, Karachi. A single static page: `index.html` (vanilla HTML, CSS, JS).

## Deploy

Cloudflare Workers static assets, config in `wrangler.jsonc`:

```
rm -rf dist && mkdir dist && cp index.html dist/
npx wrangler deploy
```

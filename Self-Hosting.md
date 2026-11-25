# Self-Hosting

Software City is a static site: one HTML file, one JavaScript bundle, CSS and fonts. No server code, no database, no analytics. Any static host works.

> Hosting it inside a company or as a service needs a [commercial licence](https://github.com/operator888/SoftwareCity/blob/main/COMMERCIAL.md). See [[Licensing FAQ]].

## Build

```bash
cd SoftwareCity/web
npm ci
npm run build          # writes dist/
```

`dist/` is about 10 MB. The source map is most of that; you can delete it for production with `rm dist/*.map`.

## Serve

All URLs are relative, so `dist/` works at the root of a domain, under a sub-path, or opened directly over `file://` (everything except the "Software City itself" sample, which needs a server).

Quick local test:

```bash
npx serve dist
```

## Recommended headers

- `Cache-Control: public, max-age=31536000, immutable` for `app.*.js` and `fonts/*` (content-hashed)
- `Cache-Control: no-cache` for `index.html`
- `Content-Security-Policy: default-src 'self'; img-src 'self' data:; style-src 'self' 'unsafe-inline'; script-src 'self'`

### Caddy example

```caddyfile
softwarecity.example.com {
  root * /srv/software-city
  file_server
  encode zstd gzip
  @immutable path /app.*.js /fonts/*
  header @immutable Cache-Control "public, max-age=31536000, immutable"
  header /index.html Cache-Control "no-cache"
}
```

Deploy with `rsync -az --delete dist/ user@host:/srv/software-city/`.

## Smoke test after deploying

- The Library shows 98 cards and a lesson plays.
- "Starport sample" and "Software City itself" load.
- No errors in the browser console.

More detail: [DEPLOY.md](https://github.com/operator888/SoftwareCity/blob/main/SoftwareCity/web/DEPLOY.md).

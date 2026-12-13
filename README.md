# obsidian-redirect

A tiny HTTPS→`obsidian://` redirector. Useful when a tool (chat clients, GitHub Copilot, etc.) refuses to render or open non-HTTPS URL schemes — link to the HTTPS URL and let it hand off to Obsidian.

Inspired by [jdevalk/obsid.net](https://github.com/jdevalk/obsid.net) / https://obsid.net, reimplemented as ~10 lines of nginx config instead of a Cloudflare Worker.

## How it works

`https://your-host/?vault=X&file=Y` → **308** → `obsidian://open?vault=X&file=Y`

- Missing or empty `vault` or `file` → **400**
- `/healthz` → **200** (container healthcheck)

nginx does *not* URL-decode `$arg_*`, so percent-encoding passes through byte-for-byte — no re-encoding needed, no double-encoding risk.

## Two ways to run it

### Public: GitHub Pages

Use the hosted copy at https://chrisromp.github.io/obsidian-redirect/?vault=X&file=Y.

`pages/index.html` does the same job in the browser with JavaScript. Missing params show an error on the page. Because Pages only serves static files, the page always returns **200**, not 308/400, and there is no `/healthz`. Changes under `pages/` deploy automatically when pushed to `main` (`.github/workflows/pages.yml`).

### Self-host: Docker

Image: `ghcr.io/chrisromp/obsidian-redirect` (nginx:alpine + `nginx/default.conf`), built for amd64 and arm64. Pushing a `v*` tag (for example `v1.0.0`) publishes `1.0.0`, `1.0`, and `latest` (`.github/workflows/docker.yml`).

1. Create a Cloudflare Tunnel with a public hostname pointing at `http://nginx:8080`.
2. Copy `.env.example` to `.env` and paste the tunnel token.
3. `docker compose up -d` (or `docker compose up -d --build` to build locally)

## Files

    pages/index.html       # GitHub Pages version (client-side redirect)
    Dockerfile             # self-host image
    docker-compose.yml     # redirect image + cloudflared
    nginx/default.conf     # the redirect logic
    .env.example           # TUNNEL_TOKEN stub (copy to .env, which is git-ignored)

Stateless — no volumes, no persisted data.

## nginx gotchas

Use the plain form:

```nginx
return 308 "obsidian://open?vault=$arg_vault&file=$arg_file";
```

- Don't use `add_header Location` — emits a duplicate empty `Location:` header.
- Don't use `set $target ...; return 308 $target;` — nginx normalizes the URL and injects a slash (`obsidian://open/?...`).
- `headers-more` is *not* required.

When testing, check raw bytes (`curl -i | grep -i ^location`). curl's `%{redirect_url}` displays a normalized `obsidian://open/?...` with a spurious slash even when the wire format is correct.
# Future Zone

A global learning platform for courses, videos, books, AI-powered learning and interactive education.

## Stack
- Cloudflare Workers
- Cloudflare D1
- YouTube Data API (planned; official embedded player)
- Cloudflare R2 / Stream (planned; requires account activation and configuration)

## Development
Configure the D1 database binding named `DB` in `wrangler.toml`, then run:

```bash
npx wrangler dev
```

## Status
Phase 1 foundation: responsive Arabic-first landing experience and Worker entry point.
Integrations such as authentication, catalog search, YouTube API, uploads, and dashboards are not yet enabled.

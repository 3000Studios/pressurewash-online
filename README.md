# pressurewash.online

Static informational site (pressure washing guides, costs, equipment),
published by 3000 Studios. Source of truth for pressurewash.online,
created 2026-12-16 during the site restore: the domain's Cloudflare zone
was missing (lame delegation — registrar NS guy/romina.ns.cloudflare.com
refused queries), no repo or Pages project existed.

Deploy: Cloudflare Pages project `pressurewash-online` (direct upload of
`site/`), zone `pressurewash.online` in the mr.jwswain Cloudflare account.
Zone activation requires registrar (NameCheap) nameservers set to the
zone's assigned pair — see board receipt 2026-12-16.

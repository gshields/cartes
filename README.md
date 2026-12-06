# Cartes

A small-footprint catalog for makers and solo businesses: **photos, a short
message, and a few attributes** — not another PHP stack or AI brochure site.

Three V binaries, plain SQL (vsql over the PostgreSQL wire), Datastar for UI
patches, Caddy at the edge, and Vebidor for headless browser tests. Built to
replace brittle WordPress/WooCommerce
and abandoned “solo business” site builders with something you can read,
host cheaply, and keep running — **no cloud VM required** (spare home box +
outbound DNS tunnel is enough; see [notes/cloud_hosting.md](./notes/cloud_hosting.md)).

**License:** [MIT](./LICENSE)

## Deploy: three binaries (no VM required)

Production is three long-lived V processes plus Caddy. No managed Postgres, no
app server farm, no rented VM if you run them on always-on hardware you already
own and publish with an outbound tunnel.

| Binary | Unit / role |
| --- | --- |
| **`bin/server`** | HTTP catalog (`ugallery`): Datastar UI, Setup, cart/checkout, inquiries |
| **`bin/vsqlserver`** | Database wire (`cartes-vsql`): one file `data/vsql/cartes.vsql` on `127.0.0.1:54330` |
| **`bin/cartesmonitor`** | Ops worker (`cartes-monitor` timer): Resend mail retries, `/healthz` checks, admin alerts |

Studio Mac builds and deploys; the host only runs those binaries, Caddy (TLS),
and optional tunnel agent. Catalog + images are rsynced (`data/vsql/` +
`data/assets/`). Sequence: [notes/runbook.md](./notes/runbook.md).

## Why this stack (technical)

| Piece | Role | Why it stays small |
| --- | --- | --- |
| **V** | Three native binaries above | Lower CPU and RAM than PHP-FPM + plugin trees or Node SPAs. One language for server, DB wire, monitor, studio tools, and `vmake`. |
| **Datastar** | SSE HTML/signal patches | Server-driven hypermedia. No client router, no heavy JS framework, no cart session in the browser beyond signals. Business rules stay on the server. |
| **Caddy** | TLS + reverse proxy | Automatic HTTPS, compression, one Caddyfile. The app does not own cert churn. |
| **SQL (vsql)** | Catalog source of truth | One file DB over PG wire. Shop-scoped rows, parameterized queries, no ORM maze. Easy to reason about and ship (rsync the file + assets). |
| **Vebidor** | Headless Firefox E2E (`make web_test`) | V webdriver ([Vebidor](https://github.com/quaesitor-scientiam/vebidor)), installed with `v install vebidor`. Studio-only: not one of the three production binaries, and not part of `make verify`. |

**Clarity over ceremony:** shared templates, a `shop` column for multi-tenant
isolation, and docs that name the Noun–Verb routes. No plugin marketplace, no
theme cascade, no mystery cron from five PHP packages fighting over sessions.

## Product model

Each listing is a **photo** plus a short message and a couple of attributes
(category, subcategory, title, details, price, item number, stock). That is
enough for browse, search, and buy — without inventing a custom CMS per site.

| Capability | What you get |
| --- | --- |
| **Catalog / sub-catalog** | Categories and subcategories; shared phone-friendly layout across shops |
| **Search** | Shop-scoped text search on title, details, and item number |
| **Cart + checkout** | Opt-in store cart with mock Stripe Connect checkout (orders in Setup) |
| **Inventory** | Stock counts checked at pay; Setup fulfill / cancel |
| **Email notification** | Purchase requests → visitor confirm → creator notify (Resend); optional admin gate |
| **Phone Setup** | Yearly activation code: edit page text, add a picture, read inquiries/orders |

Intake for larger catalogs is a workbook + images on the studio Mac
(`make publish`). Cloud deploy rsyncs vsql + `data/assets/`.

## Who it replaces

- **Faulty PHP / WooCommerce** sites that need constant plugin patches, high
  memory, and a caretaker for “simple” galleries.
- **Solo / AI business builders** that generate throwaway brochure pages when
  the real need was: show the work, let people ask or buy.

Cartes keeps a human **write → review → publish** loop. Hosting and HTTPS are
part of the product story; see [notes/marketing.md](./notes/marketing.md).

## Quick start

```bash
./run.sh
# → http://127.0.0.1:8080/<shop>/
```

Shops include `quilts`, `paint`, `electric`, `roof`, `collect`, `coffee`,
`apex`, `tax`, `hearth`, `pixel`, `stamps`, `coins`, and `cards`. Public cloud
paths: `https://cartes.freeddns.org/<shop>` ([notes/app_urls.md](./notes/app_urls.md)).

## Automated testing

`make test` runs `v test tools`. When `./vsql` (or `VSQL_DIR`) is present and
`CARTES_BATCH_TEST_DSN` is unset, it starts a disposable `bin/vsqlserver` on
`127.0.0.1:55441` (a temp file, not `data/vsql/cartes.vsql`) and requires
`tools/listener/batching_database_test.v`. A pre-set `CARTES_BATCH_TEST_DSN`
is used as-is. `./run.sh` and `make publish` start the shop wire
(`bin/vsqlserver` on `data/vsql/cartes.vsql`). `make verify` is the deploy
gate: that suite, a linux/amd64 server build, deploy-script checks, and
`libpq-check`. A fresh `data/.cartes-verify.stamp` skips a repeat;
`FORCE_VERIFY=1` runs the tests again. `make clean` clears the stamp.

GitHub Actions
([`.github/workflows/vsql-compat.yml`](./.github/workflows/vsql-compat.yml))
runs on every push and pull request. The job builds V, checks out vsql `herb`,
starts `bin/vsqlserver` on a disposable database, sets
`CARTES_COMPAT_REQUIRED=1`, and runs `v test tools`.

With `./run.sh` already listening, `make smoke` is curl (`/healthz` and each
shop sitemap). `make web_test` uses Vebidor to drive headless Firefox through
the shops. It needs Firefox and `geckodriver`, writes test accounts and
cancelled orders, and is not part of `make verify` or the GitHub job. Command
details: [notes/runbook.md](./notes/runbook.md).

## Docs

| Need | Doc |
| --- | --- |
| Architecture & rules | [docs/System_Design.md](./docs/System_Design.md), [docs/Rules_and_Guardrails.md](./docs/Rules_and_Guardrails.md) |
| Project status / map | [docs/README.md](./docs/README.md) |
| Setup / env | [docs/Project_Setup.md](./docs/Project_Setup.md) |
| Deploy | [notes/runbook.md](./notes/runbook.md) |
| Product / pricing | [notes/marketing.md](./notes/marketing.md) |
| Notes index | [notes/README.md](./notes/README.md) |

## License

Copyright (c) 2026 George Shields

This project is released under the [MIT License](./LICENSE).

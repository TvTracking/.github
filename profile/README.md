<p align="center">
  <img src="logo.svg" width="80" alt="TvTracking" />
</p>

<h1 align="center">TvTracking</h1>

<p align="center">
  A self-hosted, personal-first <strong>TV Time replacement</strong> —<br/>
  own your watch history, on your own server.
</p>

---

## Why

**TV Time** — the app I used daily to track every show and movie I watched — is ending support.
Rather than hand my years of history to another closed service, **TvTracking** is my own system for it:
multi-user (register / login, each user owns their data) so it *can* grow, but built first and foremost
to **help the owner** — including importing my full TV Time GDPR export so the very first login already
shows everything, nothing lost.

## What it does

Track movies, shows, seasons and episodes with:

- **Progress** — mark episodes watched (bulk "up to here" + rewatches), movie watched status
- **Up Next** — the next unwatched, aired episode across everything you follow
- **Ratings & reactions**, **lists / collections**
- **Airing calendar** and **"where to watch"** (per-country streaming providers)
- **Personal stats** — runtime, marathons, addiction scores
- A responsive, installable **PWA** (native apps per platform come later)

## Architecture

```
Angular 21 PWA  ──REST + JWT──▶  ASP.NET Core API  ──EF Core──▶  PostgreSQL
                                       │
                                background sync/stat worker  ◀──▶  TMDB
```

A background worker keeps a **full local catalog mirror** fresh from TMDB (changes-driven refresh,
new-episode ingest, daily watch-providers) and recomputes stats — so the app serves reads from its own
database, not live TMDB. The whole stack comes up with a single `docker compose up`.

## Key decisions

- **TMDB** is the metadata backbone — not TheTVDB (pay-per-user in 2026), not OMDb/IMDb (licensing).
  Historical TV Time IDs migrate via TMDB find-by-external-id. The TMDB token is server-side only.
- **Self-hosted JWT auth** with custom aggregates (not ASP.NET Core Identity): short-lived access +
  rotating, revocable, device-scoped refresh tokens.
- **Web-first**: one Angular PWA now; truly-native shells (SwiftUI, .NET, Jetpack Compose) later.
- **Self-hosted** on Docker Compose + Postgres — portable, own your data.
- Built with **Spec-Driven Development** — specs drive the code (see the `docs` repo).

## Repositories

| Repo | What |
|------|------|
| [**api**](https://github.com/TvTracking/api) | ASP.NET Core (.NET 9) REST API — DDD / Clean Architecture, EF Core + PostgreSQL, JWT auth, TMDB integration + sync worker |
| [**web**](https://github.com/TvTracking/web) | Angular 21 standalone / zoneless **PWA** — Signals, the `.tv-*` design system as a shared component library |
| [**docs**](https://github.com/TvTracking/docs) | Specs (SDD) + the design-system brief |
| [**deploy**](https://github.com/TvTracking/deploy) | Docker Compose self-host stack (Postgres · API · worker · web · reverse proxy) |

## Status

Foundation phase. Backend (solution, EF Core + Postgres, API host) and the **full authentication
vertical** — register / login / refresh / logout / verify-email / reset-password, backend **and**
Angular UI — are done and end-to-end verified. Next up: finishing the Docker Compose self-host stack,
then the catalog, search, following, and Up Next features.

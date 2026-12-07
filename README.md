# Kelana

**Offline-First Exploration, Live Convoy Radar & Telemetry Geo-Journal App.**

> Project workspace initialized. Baca [CONTEXT.md](./CONTEXT.md) untuk blueprint lengkap, visi produk, arsitektur offline-first, skema SQLite, kontrak WebSocket, dan roadmap MVP.

## Struktur Direktori

- `apps/mobile/` — Aplikasi mobile utama (Flutter + MapLibre + Drift SQLite + Background GPS)
- `services/convoy-worker/` — Backend real-time WebSocket & sync (Cloudflare Workers + Durable Objects + R2/D1)
- `docs/` — Architecture Decision Records (ADR), diagram, dan spesifikasi protokol
- `assets/` — Brand assets, custom MapLibre style JSON, dan sample file `.gpx` untuk simulator

## Quick Next Steps

1. Buka folder `Kelana` sebagai active workspace.
2. Inisialisasi Flutter app di `apps/mobile` (`flutter create . --org dev.reycannavaro.kelana`).
3. Inisialisasi Cloudflare Worker di `services/convoy-worker` untuk Convoy Room WebSocket hub.

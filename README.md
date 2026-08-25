---
title: Rumi Server
emoji: 🀄
colorFrom: blue
colorTo: indigo
sdk: docker
app_port: 8080
pinned: false
---

# Rumi game server

Fastify + WebSocket authoritative Rummikub server. Deployed from the
`rumi` monorepo's `Dockerfile` (API-only image — the client is served
separately as a static SPA on Netlify).

Env:

- `RUMI_SESSION_SECRET` — HMAC secret for seat tokens (set as a Space secret)
- `PORT` — fixed at 8080 via `app_port`

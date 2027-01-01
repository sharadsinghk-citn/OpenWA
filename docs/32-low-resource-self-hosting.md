# 32 - Low-resource self-hosting

OpenWA's normal Compose file is sized for general use. This repository also ships an **opt-in
low-resource override** for a small self-hosted PC, a home server, or a single-node test deployment.
It reduces process and memory work without changing the default deployment or deleting message
history.

## What the preset changes

| Area                | Low-resource setting                                                                 | Why it helps                                                                         |
| ------------------- | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ |
| WhatsApp engine     | `baileys`                                                                            | No Chromium process per session; substantially less RAM/CPU than `whatsapp-web.js`.  |
| Database            | Two SQLite files under `/app/data`                                                   | No Postgres container or connection pool. Single-node only.                          |
| Storage             | Local `/app/data/media`                                                              | No MinIO/S3 sidecar.                                                                 |
| Redis, cache, queue | Disabled                                                                             | No Redis server, BullMQ workers, or Redis pub/sub fan-out.                           |
| Optional services   | MCP, global search, media conversion, chat-media archiving disabled                  | Avoids their startup work and background/index/memory cost.                          |
| Sessions            | At most 2 concurrently running/initializing sessions                                 | Bounds engine startup and reconnect work.                                            |
| In-memory state     | Bounded Baileys/contact/chat/LID maps                                                | Eviction is from memory only; persisted history is not deleted by these caps.        |
| Media               | One inbound download at a time, 10 MiB per-file cap, smaller inline response budgets | Prevents a media burst from allocating unlimited buffers/base64 responses.           |
| Webhooks            | 2 concurrent dispatches, 100 parked deliveries, 4 webhooks/session, bounded payloads | Bounds outbound sockets and per-event payload copies.                                |
| Container           | 1536 MiB RAM, 1 CPU, 512 PIDs by default                                             | Gives the whole API container a hard ceiling instead of letting it consume the host. |
| Dashboard           | Still served by the API                                                              | No second dashboard container. Swagger and update checks are off.                    |

The preset does **not** set `MESSAGE_RETENTION_DAYS` or `BAILEYS_MESSAGE_STORE_LIMIT`; it does not
choose a message-deletion policy for you. Disk usage still needs a backup and retention plan for a
long-running account.

## Start it

From the OpenWA checkout, using the production Compose file:

```bash
docker compose \
  -f docker-compose.yml \
  -f docker-compose.low-resource.yml \
  up -d --build
```

Do not add `--profile full`, `--profile postgres`, `--profile redis`, `--profile minio`, or
`--profile docker-proxy` for this preset. Those profiles start the sidecars that the preset is
intentionally avoiding. If they are already running from an earlier deployment, stop them before
switching, or use a separate Compose project/volume for the low-resource deployment.

Check the result:

```bash
docker compose -f docker-compose.yml -f docker-compose.low-resource.yml ps
docker compose -f docker-compose.yml -f docker-compose.low-resource.yml logs --tail=100 openwa-api
curl -f http://127.0.0.1:2785/api/health/ready
docker stats openwa-api
```

The dashboard and API remain on the published API port (normally `127.0.0.1:2785`). The first boot
creates the admin key at `/app/data/.api-key` in the container, as usual:

```bash
docker exec openwa-api cat /app/data/.api-key
```

### Tune the ceiling

Set the `LOW_RESOURCE_*` values in `.env` or in the shell. They are read only by the override:

```bash
LOW_RESOURCE_MEM_LIMIT=2g \
LOW_RESOURCE_CPUS=2 \
LOW_RESOURCE_PIDS_LIMIT=1024 \
docker compose -f docker-compose.yml -f docker-compose.low-resource.yml up -d --build
```

Raise the memory limit if `docker stats` shows the container being OOM-killed; do not simply remove
the limit. A busy `whatsapp-web.js` account can need several GiB, so use the normal profile for that
workload instead of expecting this preset to make it lightweight.

## Important migration warning

**Baileys and `whatsapp-web.js` do not share a session auth format.** Do not take an existing linked
WhatsApp Web session, switch this override on, and expect it to resume. Back up the data volume and
use fresh Baileys sessions (or complete the project's supported migration/re-pairing procedure).
`AUTO_START_SESSIONS=true` is convenient for a single-node Baileys deployment, but it makes that
warning important: old sessions must not be allowed to auto-start under the wrong engine.

The engine also changes WhatsApp fingerprinting and account-risk characteristics; see the engine
risk table in [README](../README.md). Use a dedicated
number and follow the safe-sending guidance there.

To return to the normal deployment, use the normal Compose file without the override:

```bash
docker compose -f docker-compose.yml up -d --build
```

Keep the same `openwa-data` volume only when you intentionally want to keep its SQLite data. Engine
and datastore changes still require the migration precautions above.

## Feature trade-offs

- Global search (`/api/search`) and MCP are disabled. Re-enable them in a later Compose override if
  `citn-web` or another client needs them; search can build and maintain indexes.
- Media conversion and chat-media archiving are disabled. Ordinary inbound/outbound media APIs stay
  available subject to the caps above.
- Webhook media above the inline cap, and payloads above the serialized cap, use OpenWA's existing
  omitted/declined-delivery behavior. Subscribe `citn-web` only to the events it needs and fetch
  media through the API when necessary.
- SQLite is intentionally single-node. Use Postgres, Redis, and the horizontal-scaling guide when
  you need HA or multiple API replicas; see [Horizontal Scaling](./13-horizontal-scaling.md).
- Disabling Redis means rate limiting/cache behavior falls back to the single-process implementation.
  That is appropriate for one API process, not for a replicated deployment.

## citn-web

The companion [citn-web integration guide](./33-citn-web-integration.md) describes the server-side
SDK and signed-webhook setup. Keep the OpenWA API key and webhook secret in `citn-web`'s server
environment; never ship either to the browser.

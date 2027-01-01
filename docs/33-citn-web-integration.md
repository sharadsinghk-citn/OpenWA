# 33 - Integrating citn-web with OpenWA

`citn-web` should talk to OpenWA **through its HTTP API from the citn-web server**, not by starting a
second WhatsApp client in the web app. This keeps the API key off the browser and lets the low-resource
OpenWA preset remain a single WhatsApp gateway.

## 1. Start OpenWA

For a small self-hosted machine, use the [low-resource preset](./32-low-resource-self-hosting.md):

```bash
docker compose -f docker-compose.yml -f docker-compose.low-resource.yml up -d --build
```

The API listens on container port `2785`. If `citn-web` is another container on the same Docker
network, its server-side base URL is:

```text
http://openwa-api:2785
```

Do not use `localhost` or `127.0.0.1` from the citn-web container: that refers to the citn-web
container itself. For two separate Compose projects, either join them to the OpenWA network or put a
TLS reverse proxy in front of OpenWA and use its public HTTPS URL.

## 2. Configure citn-web server environment

Open the OpenWA dashboard at `/sessions` and choose **citn-web setup**. It can reuse an existing
session or create `citn-web`, creates a session-scoped operator key, and displays a copy-ready
`backend/.env` block. If you create a session named `citn-web` with the ordinary **New Session**
form, the generated key popup opens automatically; other session names do not create integration
credentials implicitly. Copy the URL that is reachable **from the citn-web backend**, not the browser:

```bash
# Server-only values; never prefix these with NEXT_PUBLIC_ or expose them to browser code.
OPENWA_ENABLED=true
OPENWA_BASE_URL=http://openwa-api:2785
OPENWA_API_KEY=owa_k1_from_the_dashboard
OPENWA_SESSION_ID=replace_with_the_session_uuid
OPENWA_SESSION_NAME=citn-web
OPENWA_TIMEOUT_MS=20000
OPENWA_WEBHOOK_SECRET=replace_with_a_long_random_secret
CITN_WEB_PUBLIC_URL=https://citn-web.example.com
```

Then choose **QR login** in the setup dialog and scan the QR code from the WhatsApp account owner's
phone. Closing or cancelling the setup dialog clears its in-memory secret; it does not persist the
key in browser storage. A new dialog run creates a new key, so revoke the old key if it is no longer
needed.

For an existing local citn-web checkout, the setup script performs the OpenWA session/key part and
updates only the OpenWA keys in `backend/.env`. It preserves unrelated database/JWT settings and
writes the file with mode `0600`:

```bash
npm run setup:citn-web -- \
  --citn-web-dir /path/to/citn-web \
  --openwa-url http://openwa-api:2785 \
  --admin-key-container <openwa-api-container>

# QR login is still a dashboard action. Restart citn-web after updating its env:
cd /path/to/citn-web/backend && npm install && npm run build
# Start citn-web's backend and worker using its normal process manager; do not start a second
# WhatsApp connection in the browser.
```

Without `--admin-key-container`, the script reads the bootstrap key from `data/.api-key` or the file
passed with `--admin-key-file`. `OPENWA_ADMIN_KEY` can also supply it through the environment. Do not
print the generated key into CI logs; `--print-env` is an explicit opt-in for a private terminal.
The script is optional: the dashboard flow is sufficient and is the recommended way to perform QR
pairing.

**Current citn-web source compatibility:** the inspected upstream provider still contains legacy
`/api/messages/sendText` (or `/sendText`) calls, `to`/`content` payloads, and `/health` or
`/getConnectionState` probes. OpenWA includes credential-only compatibility aliases for those exact
text-send and health calls. They rewrite to authenticated `/api/citn-web/*` handlers, translate the
legacy body to the current `chatId`/`text` contract, and preserve idempotency and chat scoping. The
generated dashboard key is deliberately scoped to exactly one session; unscoped and multi-session
keys are refused by the compatibility guard rather than guessing an account. No citn-web provider
edit is needed for that text-send/health path. Other Easy API operations are not silently claimed as
supported; use the current SDK routes for them.

Use a key scoped to only the sessions and chats that citn-web needs where possible. Webhook
registration requires an **operator** key; a separately scoped least-privilege key can be used for
runtime reads/sends if citn-web does not need webhook administration. The webhook secret must be at
least 16 characters; generate a separate random secret rather than reusing the API key.
`OPENWA_SESSION_ID` is the UUID returned by session creation, not necessarily the session's display
name.

If citn-web runs in another container and OpenWA must POST webhooks to it, OpenWA's SSRF protection
will refuse a private/Docker address unless that exact receiver is allowlisted. For example, on a
shared network with a service named `citn-web`:

```bash
# OpenWA .env / environment, not citn-web's browser environment
SSRF_ALLOWED_HOSTS=citn-web
```

A public HTTPS webhook URL does not need this escape hatch. Do not disable SSRF protection globally
just to make a local integration work. If the receiver is reached through a reverse proxy, allowlist
the proxy hostname that OpenWA actually resolves and connects to.

## 3. Install and use the official SDK

In the citn-web server package:

```bash
npm install @rmyndharis/openwa
```

A small server-only adapter can be structured like this (adapt the exports to citn-web's framework):

```typescript
import { OpenWAClient } from '@rmyndharis/openwa';

function required(name: string): string {
  const value = process.env[name];
  if (!value) throw new Error(`Missing server environment variable: ${name}`);
  return value;
}

export const openwa = new OpenWAClient({
  baseUrl: required('OPENWA_BASE_URL'),
  apiKey: required('OPENWA_API_KEY'),
  // Keep requests bounded on a small host. Sends can still take longer; use an idempotency key when
  // retrying a logical send.
  timeoutMs: 15_000,
});

export function sendCitnWebText(chatId: string, text: string, idempotencyKey: string) {
  return openwa.messages.sendText(required('OPENWA_SESSION_ID'), { chatId, text }, idempotencyKey);
}

export async function checkOpenWA() {
  return openwa.health.ready();
}
```

Create the session once during setup, then store its UUID in `OPENWA_SESSION_ID`. A typical send is:

```typescript
await sendCitnWebText('628123456789@c.us', 'Hello from citn-web', `order-${orderId}`);
```

Reuse the same idempotency key if retrying the same logical send; use a new key for a new send. See
the [SDK README](../sdk/javascript/README.md) for media, sessions, errors, and retry semantics.

## 4. Receive events with a signed webhook

Subscribe only to the events citn-web actually uses. For a typical incoming-message integration:

```typescript
const sessionId = required('OPENWA_SESSION_ID');
const webhookUrl = `${required('CITN_WEB_PUBLIC_URL')}/api/openwa/webhook`;
const existing = await openwa.webhooks.list(sessionId);

if (!existing.some(webhook => webhook.url === webhookUrl && webhook.active)) {
  const webhook = await openwa.webhooks.create(sessionId, {
    url: webhookUrl,
    events: ['message.received', 'session.status'],
    secret: required('OPENWA_WEBHOOK_SECRET'),
  });
  // Save webhook.id if citn-web needs to update/delete it later.
  console.log(`Registered OpenWA webhook ${webhook.id}`);
}
```

Run this registration as an idempotent setup step, not on every incoming message. The low-resource
preset limits the number of webhooks per session; avoiding duplicate registrations also avoids
multiplying event work.

The receiver must preserve the **raw request body** until the HMAC has been checked. With Express,
use `express.raw({ type: 'application/json' })` on this route before the normal JSON parser. With
Next.js or another framework, use its raw-body API rather than parsing and re-serializing first.

```typescript
import { verifyWebhookSignature, type WebhookDelivery } from '@rmyndharis/openwa';

export async function acceptOpenWAWebhook(rawBody: Buffer, signature?: string) {
  const secret = required('OPENWA_WEBHOOK_SECRET');
  if (!(await verifyWebhookSignature(rawBody, signature, secret))) {
    throw new Error('Invalid OpenWA webhook signature');
  }

  // Parse only after verification. The X-OpenWA-* headers are unsigned metadata; use the verified
  // body for routing and deduplication.
  const delivery = JSON.parse(rawBody.toString('utf8')) as WebhookDelivery;

  // In citn-web's database, enforce a UNIQUE constraint on delivery.idempotencyKey and insert it
  // before doing side effects. OpenWA retries and redrives reuse that key. Then handle
  // delivery.event and delivery.data. Acknowledge only after the event is safely accepted.
  return delivery;
}
```

For a framework route, return `401` for a bad/missing signature, `200` for an event already
deduplicated, and a `2xx` only after a new event has been persisted/accepted. Do not trust
`X-OpenWA-Event` or `X-OpenWA-Idempotency-Key` instead of the verified JSON body. The complete
signature details are in [Webhook Signature Verification](./examples/webhook-signature-verification.md).

## 5. Keep the combined deployment light

- Use webhooks instead of browser polling every few seconds. Poll only for an explicit status check.
- Subscribe to `message.received` and `session.status`; add `message.ack`, `message.receipt`, or
  media events only when the UI needs them.
- Keep the OpenWA API key and webhook secret in server environment variables/secret storage. Do not
  put them in client components, public environment variables, logs, or webhook URLs.
- Do not run Chromium, another Baileys connection, Redis, or a second queue in citn-web just to proxy
  OpenWA. A small server-side SDK client and a bounded event handler are enough.
- If citn-web needs media, fetch it through OpenWA's media route instead of inlining large base64
  payloads in every webhook. The low-resource preset deliberately bounds inline media.
- If browser code must call OpenWA directly, configure an explicit `CORS_ORIGINS` for the citn-web
  origin. Server-to-server calls do not need CORS; direct browser API-key access is not recommended.

## 6. Verify the integration

```bash
# From the citn-web server environment, with OPENWA_BASE_URL/API_KEY set:
# This is a readiness check, not a WhatsApp send.
curl -f "$OPENWA_BASE_URL/api/health/ready" -H "X-API-Key: $OPENWA_API_KEY"
```

Then use the SDK's `openwa.webhooks.test(sessionId, webhookId)` after registering the webhook, and
confirm that citn-web receives one verified event and that a retry with the same `idempotencyKey` is
deduplicated. Check both sides' logs if OpenWA returns `400 Destination address is not allowed`:
that usually means the private receiver hostname needs the narrow `SSRF_ALLOWED_HOSTS` entry above.

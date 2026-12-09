# Webhook Relay

Capture inbound webhooks, fan them out to local targets, and replay any past event.

![Webhook Relay preview](preview.png)

*Real output of `node webhook_relay.ts --demo`.*

## Features

- A real HTTP server that **stores every request verbatim**: headers, body and arrival time.
- **Fans out** each request to one or more local targets.
- **Replays** any captured event byte for byte.

## How it works

"Trigger the exact webhook that broke prod at 3am" becomes a one-line replay.

## Usage

```bash
node webhook_relay.ts serve --port 8787 --forward-to http://localhost:3000/hook
node webhook_relay.ts replay --id evt_003 --to http://localhost:3000/hook
node webhook_relay.ts --demo
```

## Run it

```bash
node webhook_relay.ts --demo
```

Needs Node.js 22.18+ (or 23.6+), which runs TypeScript directly. It uses only `node:` built-ins, so there is no `npm install`.

## Files

| File | Purpose |
| --- | --- |
| [`webhook_relay.ts`](webhook_relay.ts) | The complete program |
| [`preview.png`](preview.png) | Captured output of a real run |

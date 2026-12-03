# Snapshot Review

Step through failing snapshots one at a time and accept or reject each one.

![Snapshot Review preview](preview.png)

*Real output of `node snapreview.ts --demo`.*

## Features

- Splits a wall of failures into **one diff per snapshot**, with a running tally.
- **Accepting updates only that key** in the stored file.
- Unlike a blanket `--update-snapshots`, it never approves a change you didn't look at.

## How it works

"47 snapshots failed" becomes 47 separate yes-or-no decisions.

## Usage

```bash
node snapreview.ts __snapshots__/app.snap.new
node snapreview.ts --demo
```

## Run it

```bash
node snapreview.ts --demo
```

Needs Node.js 22.18+ (or 23.6+), which runs TypeScript directly. It uses only `node:` built-ins, so there is no `npm install`.

## Files

| File | Purpose |
| --- | --- |
| [`snapreview.ts`](snapreview.ts) | The complete program |
| [`preview.png`](preview.png) | Captured output of a real run |

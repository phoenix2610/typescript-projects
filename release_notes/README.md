# Release Notes

Turn merged PR titles into release notes and publish them when a tag is created.

![Release Notes preview](preview.png)

*Real output of `node release_notes.ts --demo`.*

## Features

- Groups PRs by **Conventional Commits-style prefix** into named sections.
- Counts each contributor's PRs, so first-timers get a **"first contribution!" callout**.
- Publishes to the GitHub release for the tag.

## How it works

A release note that welcomes a first contribution is a different note from a wall of bullet points.

## Usage

```bash
node release_notes.ts publish --repo org/repo --tag v2.4.0 --token $TOKEN
node release_notes.ts --demo
```

## Run it

```bash
node release_notes.ts --demo
```

Needs Node.js 22.18+ (or 23.6+), which runs TypeScript directly. It uses only `node:` built-ins, so there is no `npm install`.

## Files

| File | Purpose |
| --- | --- |
| [`release_notes.ts`](release_notes.ts) | The complete program |
| [`preview.png`](preview.png) | Captured output of a real run |

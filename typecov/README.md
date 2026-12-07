# Type Coverage

Count implicit `any` across the project and fail the build above a threshold.

![Type Coverage preview](preview.png)

*Real output of `node typecov.ts --demo`.*

## Features

- Scores **type coverage as a percentage per file**.
- Counts explicit `: any`, **untyped parameters** and **`as any`** casts.
- `--threshold` fails the build, so coverage can **ratchet up file by file**.

## How it works

Strict mode is all or nothing. A percentage lets a codebase with three legacy files improve gradually.

## Usage

```bash
node typecov.ts ./src --threshold 95
node typecov.ts --demo
```

## Run it

```bash
node typecov.ts --demo
```

Needs Node.js 22.18+ (or 23.6+), which runs TypeScript directly. It uses only `node:` built-ins, so there is no `npm install`.

## Files

| File | Purpose |
| --- | --- |
| [`typecov.ts`](typecov.ts) | The complete program |
| [`preview.png`](preview.png) | Captured output of a real run |

# Schema to TS

Read a JSON Schema and emit TypeScript types plus a runtime validator.

![Schema to TS preview](preview.png)

*Real output of `node schema2ts.ts --demo`.*

## Features

- Emits a **`type Config = …`** for compile-time checks.
- Emits a **`validateConfig(data): Config`** that walks the value at runtime.
- The validator reports **every problem**, not just the first.

## How it works

Types alone let bad data through at the boundary, so both halves come from one schema.

## Usage

```bash
node schema2ts.ts config.schema.json
node schema2ts.ts --demo
```

## Run it

```bash
node schema2ts.ts --demo
```

Needs Node.js 22.18+ (or 23.6+), which runs TypeScript directly. It uses only `node:` built-ins, so there is no `npm install`.

## Files

| File | Purpose |
| --- | --- |
| [`schema2ts.ts`](schema2ts.ts) | The complete program |
| [`preview.png`](preview.png) | Captured output of a real run |

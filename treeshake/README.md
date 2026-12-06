# Tree-shake Audit

Compare what a bundler kept with what your source actually exports.

![Tree-shake Audit preview](preview.png)

*Real output of `node treeshake.ts --demo`.*

## Features

- Scans **every export** in your source tree.
- Greps the **built bundle** for each export name.
- Flags exports that **survived without a plausible reason**, such as a barrel re-export or a side-effect import.

## How it works

Tree-shaking failures are invisible until you look. This makes them a list.

## Usage

```bash
node treeshake.ts ./src --bundle dist/bundle.js
node treeshake.ts --demo
```

## Run it

```bash
node treeshake.ts --demo
```

Needs Node.js 22.18+ (or 23.6+), which runs TypeScript directly. It uses only `node:` built-ins, so there is no `npm install`.

## Files

| File | Purpose |
| --- | --- |
| [`treeshake.ts`](treeshake.ts) | The complete program |
| [`preview.png`](preview.png) | Captured output of a real run |

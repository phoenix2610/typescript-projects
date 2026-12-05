# Design Token Sync

Pull design tokens from a source of truth and open a PR only when a value changed.

![Design Token Sync preview](preview.png)

*Real output of `node token_sync.ts --demo`.*

## Features

- **Idempotent**: no changes upstream means zero diff, not a reformatted file.
- Generates TypeScript constants from the token JSON.
- Flags **removed tokens that your code still references**, which are builds waiting to break.

## How it works

Generated output is compared before writing, and the codebase is scanned for references to any token that would disappear.

## Usage

```bash
node token_sync.ts sync --source tokens.json --target ./src/tokens.generated.ts
node token_sync.ts --demo
```

## Run it

```bash
node token_sync.ts --demo
```

Needs Node.js 22.18+ (or 23.6+), which runs TypeScript directly. It uses only `node:` built-ins, so there is no `npm install`.

## Files

| File | Purpose |
| --- | --- |
| [`token_sync.ts`](token_sync.ts) | The complete program |
| [`preview.png`](preview.png) | Captured output of a real run |

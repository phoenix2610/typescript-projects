# Scaffold

Prompt for options and render a template tree with variable substitution.

![Scaffold preview](preview.png)

*Real output of `node scaffold.ts --demo`.*

## Features

- `{{variable}}` placeholders in **file content and file paths**.
- `{{#if flag}}…{{/if}}` guards around **whole path segments** make a file conditional.
- No separate configuration format to learn.

## How it works

A file named `{{name}}.config.ts` becomes `payments.config.ts`, and a `.github/workflows/ci.yml` only appears when `withCI` is true.

## Usage

```bash
node scaffold.ts new my-service --template node-cli
node scaffold.ts --demo
```

## Run it

```bash
node scaffold.ts --demo
```

Needs Node.js 22.18+ (or 23.6+), which runs TypeScript directly. It uses only `node:` built-ins, so there is no `npm install`.

## Files

| File | Purpose |
| --- | --- |
| [`scaffold.ts`](scaffold.ts) | The complete program |
| [`preview.png`](preview.png) | Captured output of a real run |

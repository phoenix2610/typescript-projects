# Vulnerability Digest

Roll advisories for your dependencies into one weekly summary.

![Vulnerability Digest preview](preview.png)

*Real output of `node vuln_digest.ts --demo`.*

## Features

- Queries the **OSV.dev API** (no key needed) in **one batched request**.
- Severity from **CVSS** when the advisory has it.
- Within each severity, **fixable packages come first**.

## How it works

"Upgrade now" beats "watch for a fix" when triaging, so packages with an available fix are ranked first.

## Usage

```bash
node vuln_digest.ts package.json
node vuln_digest.ts --demo
```

## Run it

```bash
node vuln_digest.ts --demo
```

Needs Node.js 22.18+ (or 23.6+), which runs TypeScript directly. It uses only `node:` built-ins, so there is no `npm install`.

## Files

| File | Purpose |
| --- | --- |
| [`vuln_digest.ts`](vuln_digest.ts) | The complete program |
| [`preview.png`](preview.png) | Captured output of a real run |

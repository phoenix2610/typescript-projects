# Report Emailer

Query a JSON data source, render an HTML report, and send it over real SMTP.

![Report Emailer preview](preview.png)

*Real output of `node report_emailer.ts --demo`.*

## Features

- Speaks **SMTP over a raw TCP socket**: EHLO, MAIL FROM, RCPT TO, DATA. No nodemailer.
- A proper **MIME multipart** message, so the HTML renders.
- **Week-over-week changes**, colour-coded.

## How it works

"$48,200" means nothing on its own, and "$48,200, up 12% from last week" is the sentence someone reads.

## Usage

```bash
node report_emailer.ts send --to ops@example.com --data metrics.json --smtp-host localhost --smtp-port 1025
node report_emailer.ts --demo
```

## Run it

```bash
node report_emailer.ts --demo
```

Needs Node.js 22.18+ (or 23.6+), which runs TypeScript directly. It uses only `node:` built-ins, so there is no `npm install`.

## Files

| File | Purpose |
| --- | --- |
| [`report_emailer.ts`](report_emailer.ts) | The complete program |
| [`preview.png`](preview.png) | Captured output of a real run |

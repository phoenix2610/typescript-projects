# Tiny CSS-in-JS

`css({...})` turns a style object into a stable hashed class and injects each rule only once.

![Tiny CSS-in-JS preview](preview.png)

*Four `css()` calls, three unique rules: the reordered style reused its class.*

## Features

- A **djb2 hash** of the style object becomes a short, deterministic class name.
- **Key order doesn't matter**, because the hash input is sorted first.
- Rules go into **one shared `<style>` sheet**, and duplicates are never injected.
- Adds `px` to numbers except **unitless properties** (opacity, zIndex, lineHeight, …).

## How it works

Two calls with the same properties resolve to the same class and inject nothing new. The demo shows 4 calls producing 3 rules.

## Usage

```ts
const btn = css({ padding: 8, background: '#3b82f6', borderRadius: 4 });
el.className = btn;
```

## Run it

```bash
npx esbuild tinyCss.ts --bundle --format=esm --outfile=tinyCss.js
```

```html
<div id="app"></div>
<script type="module">
  import { mount } from './tinyCss.js';
  mount(document.getElementById('app'));
</script>
```

There are no runtime dependencies: just the DOM and browser APIs.

## Files

| File | Purpose |
| --- | --- |
| [`tinyCss.ts`](tinyCss.ts) | Module plus a `mount()` demo |
| [`preview.png`](preview.png) | Screenshot of the running demo |

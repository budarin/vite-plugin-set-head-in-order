## vite-plugin-set-head-in-order

[Russian documentation](https://github.com/budarin/vite-plugin-set-head-in-order/blob/master/README.ru.md)

Requirements: Vite 8 or later.

A Vite plugin that reorders direct children of `<head>` according to [capo.js](https://rviscomi.github.io/capo.js/user/rules/) rules, preserving the original order within each group.

### Why

- The order of elements in `<head>` affects performance and how resources load.
- This plugin applies capo.js group ordering: `meta`, `base`, `title`, connection hints, scripts, and styles in the intended sequence, split by type.

### capo.js reference

- Ordering rules: [capo.js — User rules](https://rviscomi.github.io/capo.js/user/rules/)

### Requirements

- [Vite](https://vite.dev/) 8+
- Node.js 20.19+ (same range as Vite 8)

### Install

```bash
pnpm add -D @budarin/vite-plugin-set-head-in-order
# or
npm i -D @budarin/vite-plugin-set-head-in-order
# or
yarn add -D @budarin/vite-plugin-set-head-in-order
```

### Usage

```ts
// vite.config.ts
import { defineConfig } from 'vite';
import setHeadInOrderPlugin from '@budarin/vite-plugin-set-head-in-order';

export default defineConfig({
    plugins: [setHeadInOrderPlugin()],
});
```

### What it does

- Only processes **direct** children of `head`.
- Classifies nodes into capo.js groups and rebuilds `head`, keeping the original order **within** each group.

Important ordering details:

- Synchronous scripts (inline and plain external without `async` / `defer` / `module`) come **before** any `preload` links.
- Synchronous styles (`link[rel="stylesheet"]`, `style`) come **before** style preloads.
- Style preloads are ordered above script preloads (`modulepreload`, `preload[as="script"]`).

### Head order

1. Core metadata: charset, `http-equiv` meta tags, viewport.
2. Document base (`<base>`), then `<title>`.
3. Early module setup: import maps (`importmap`).
4. Connection hints: `preconnect`, `dns-prefetch`.
5. Styles and scripts in this order:
    - Inline scripts (classic, no `async` / `defer` / `module`).
    - Inline styles (`<style>`).
    - Style preloads (`link[rel="preload"][as="style"]`).
    - Stylesheets (`link[rel="stylesheet"]`).
    - Script preloads (`link[rel="modulepreload"]`, `link[rel="preload"][as="script"]`).
    - Scripts: plain blocking external, then `async` / ES modules, then `defer`.
6. Other preloads (fonts, images, and so on).
7. Everything else: other `meta` tags, icons, manifest, `prefetch` / `prerender`, etc.

Order **within** each group is unchanged.

### License

MIT

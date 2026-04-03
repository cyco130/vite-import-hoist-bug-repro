# Vite Optimized Dependency Static Import Hoisting Bug

This repo is a reproduction for a Vite bug. It uses `ms` ans `parse-ms` packages as examples for CommonJS and ESM dependencies respectively.

To reproduce:

```sh
pnpm install
pnpm dev
```

Then visit http://localhost:5173 and follow the instructions.

When a prebundled CommonJS dependency is used before it was imported, a `Cannot access 'ms' before initialization` error is thrown because the interop assignment is not hosted to the top of the module:

```js
console.log(ms("2 days"));
import __vite__cjsImport0_ms from "/node_modules/.vite/deps/ms.js?v=5b7f195e";
const ms = __vite__cjsImport0_ms; // <<< This should be moved to the top!
```

Other observations:

- It works after build.
- It works with ESM dependencies.

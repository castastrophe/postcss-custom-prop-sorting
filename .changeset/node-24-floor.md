---
"postcss-custom-prop-sorting": major
---

Requires Node 24 or later. `engines.node` is now `>=24` (up from `>=18`), so Node 18, 20 & 22 are no longer supported. The plugin's API, options, output & `postcss ^8.4.0` peer range are unchanged: if you already run Node 24 or later, you can upgrade with no other changes.

Why these versions, per the [Node.js release schedule](https://github.com/nodejs/release#release-schedule):

- **Node 18** reached end-of-life on 2025-04-30.
- **Node 20** reached end-of-life on 2026-04-30.
- **Node 22** has been in maintenance LTS since 2025-10-21 and reaches end-of-life on 2027-04-30.
- **Node 24** is in maintenance LTS (since 2026-10-20) until 2028-04-30.
- **Node 26** is the active LTS line (since 2026-10-28) & is now the development version for this package.

If you need Node 18, 20 or 22, stay on `postcss-custom-prop-sorting@4`.

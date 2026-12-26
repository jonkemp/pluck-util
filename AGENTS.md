# Working on pluck-util

Edit the CommonJS entry point in `index.js` and add regression cases to `test.js`.

The function maps an accessor from `@jonkemp/package-utils` over the input. Cover scalar keys and array paths. A missing intermediate value should leave an undefined entry in the original position.

## Verification

Use Node 24 for local checks. From the repository root, run `npm ci`, then `npm run lint` and `npm test`. The suite uses Mocha.

Run `npm run build` separately to verify the Rollup UMD bundle in `umd/`. Make changes in the source and regenerate the bundle.

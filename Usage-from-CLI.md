0. Ensure `spec.ts` and `typescript` exist in `devDependencies`

1. Write tests in their own `.ts` modules (import from `spec.ts`)

2. Create a `tsconfig.json` that includes your test modules

3. Add this script to your `package.json`

```sh
"test:ts": "tsc -p ./path/to/tsconfig.json --noEmit"
```

4. Run `yarn test:ts` or `npm run test:ts` in your CI
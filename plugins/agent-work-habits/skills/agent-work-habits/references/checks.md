# Turning corrections into checks

Name the mistake, find the strongest check that catches it, prove the check fires on the bad version, then clean up the
places that already break it. A check that has never been seen to fail may not be checking anything.

| The person said | Check |
|---|---|
| "Stop using that function" | Lint rule banning it, with the replacement named in the message |
| "You used the wrong currency again" | A type that carries the currency, so mixing two does not compile |
| "That date must never be before the order date" | Database constraint, and a test |
| "Don't put colours straight in the code" | Lint rule or a small script in the build that looks for raw colour values |
| "You forgot the permission check" | One wrapper every route must use, and a test that lists all routes and fails on any without it |
| "The page is broken on phones" | Browser test at 320 and 375 px wide that fails if the page scrolls sideways |
| "Don't commit that" | Ignore rule, and a scan before each commit |
| "This wording is too salesy" | A line in the rules file with one good and one bad example |

## ESLint example: banning a pattern

```js
// eslint.config.js
export default [
  {
    files: ['src/**/*.{js,jsx,ts,tsx}'],
    rules: {
      'no-restricted-imports': ['error', {
        paths: [{
          name: 'react',
          importNames: ['useEffect'],
          message: 'Derive it while rendering, or use the shared data hook. See docs/data.md.',
        }],
      }],
    },
  },
];
```

`useEffect` is only the example here; ban what your project misuses. The message matters most: it is read at the moment
of the mistake, so it should say what to do instead. TypeScript files also need the project's usual parser set up.

## When existing code already breaks the new rule

Do not switch the rule off in every old place without a word, and do not rewrite everything at once. Count today's cases,
let the build fail if the number rises, and lower it as files are touched. ESLint can record existing cases with
`--suppress-all`, which keeps them out of the way while new ones still fail.

## When not to add a check

If it happened once, is harmless, or the rule would be wrong a fifth of the time, leave it. Checks that cry wolf get
switched off, and the good ones go with them.

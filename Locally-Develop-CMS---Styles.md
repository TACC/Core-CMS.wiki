## Steps

### ❌ Using `npx link`

1. **clone [tup-ui] _to use the appropriate branch of core-styles_**
2. checkout branch that is appropriate for your development (or testing)
3. `cd tup-ui/libs/core-styles`
4. `npm ci`
    _so you can build_
5. `npm run build`
    _so you have a `dist`_
6. **return to `core-cms` clone**
7. `npm ci`
    _so you can build_
8. `npx link path-to/core-styles`
    _so app can load @tacc/core-styles from local clone_\
    <sub>e.g. `npx link ../tup-ui/libs/core-styles`</sub>
    <sub>(ignore symlink error about `cli.js`, or see "Known Issues")</sub>
9. `npm run build --project=core-cms`\
    <sub>(**requires** a project e.g. `core-cms`, `frontera-cms`, `texascale-org`)</sub>

    ❌ This currently fails with `Error: Fractal themes must inherit from the base Theme class.`

    💡 The problem seems to be with de-duping. See [#512](https://github.com/TACC/Core-CMS/pull/) "Known Issues".

[tup-ui]: https://github.com/TACC/tup-ui/
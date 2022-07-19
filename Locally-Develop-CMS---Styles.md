## Options

[tup-ui]: https://github.com/TACC/tup-ui/
[core-styles]: https://github.com/TACC/Core-Styles
[git-subtree]: https://www.atlassian.com/git/tutorials/git-subtree

### A. ✅ Using [`npm pack`](https://docs.npmjs.com/cli/v8/commands/npm-pack#description)

1. **clone [tup-ui] _to use the appropriate branch of core-styles_**
2. checkout branch that is appropriate for your development (or testing)
3. `cd tup-ui/libs/core-styles`
4. `npm ci`
    _so you can build_
5. `npm run build`
    _so you have a `dist`_
5. `npm run pack`
    _so you have a proper package to install_
6. **return to `core-cms` clone**
7. `npm ci`
    _so you can build_
8. `npm install path-to/core-styles/the-tarball.tgz`
    _so app can load @tacc/core-styles from local package_\
    <sub>e.g. `npx link ../tup-ui/libs/core-styles/tacc-core-styles-0.8.0-beta.tgz`</sub>
9. `npm run build --project=core-cms`\
    <sub>(**requires** a project e.g. `core-cms`, `frontera-cms`, `texascale-org`)</sub>

### B. ✅ Using [NPM Workspaces](https://docs.npmjs.com/cli/v8/using-npm/workspaces)

Test workspace available as a repo:
- https://github.com/wesleyboar/Core-Workspace

### C. ❌ Using [`npm link`](https://github.com/privatenumber/link)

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
    <sub>e.g. `npx link ../tup-ui/libs/core-styles`</sub>\
    <sub>(ignore symlink error about `cli.js`, or see "Known Issues")</sub>
9. `npm run build --project=core-cms`\
    <sub>(**requires** a project e.g. `core-cms`, `frontera-cms`, `texascale-org`)</sub>

    ❌ This currently fails (at `npm run build:css`) with an error about `postcss-cli` being unavailable.

    ❌ Using `npm link` [has 4 "footgun" problems](https://hirok.io/posts/avoid-npm-link#4-footguns-of-npm-link).

    ❌ Running `npm run build:demo --project=core-cms`) would cause `Error: Fractal themes must inherit from the base Theme class.`

    💡 The problem might be with [de-duping](https://github.com/frctl/fractal/issues/821#issuecomment-769168488).

### D. ❌ Using [`npx link`](https://github.com/privatenumber/link)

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

    ❌ This currently fails (at `npm run build:demo`) with `Error: Fractal themes must inherit from the base Theme class.`

    💡 The problem might be with de-duping. See [frctl/fractal#821 comment](https://github.com/frctl/fractal/issues/821#issuecomment-769168488).

### E. 👎 Using [@tacc/core-styles](https://www.npmjs.com/package/@tacc/core-styles)

1. Test a change very well.
2. Publish a new version of `@tacc/core-styles`.

> ⚠️ We should **not** publish versions just for testing!

---

The following ideas _might_ affect [tup-ui].

---

### 👎 F. Return Core-Styles to [its own repo][core-styles]

Because `core-styles` being a sub-directory makes it tricky for clients to pin, we could move core-styles to [its own repo][core-styles] again, then all clients could just test `core-styles` by installing it off the relevant branch.

❌ Seems to defeat the purpose of having a monorepo.

### ❓ G. Investigate [Git Subtree][git-subtree]

The [`git subtree`][git-subtree] feature allows cloning just a sub-directory of a repo.

> ⚠️ I do not yet know how it can help nor how to use it. — Wes B.
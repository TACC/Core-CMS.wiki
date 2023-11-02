## Overview

Within a CMS ([Core][Core-CMS], [Custom][Core-CMS-Custom], or [TUP][TUP-UI]), via the container, install Core-Styles at a specific branch (or commit or tag).

## Steps

1. Enter your [Core-Styles] clone.
2. In a branch appropriate for your development, commit and push changes.
3. Enter your CMS container i.e.
    | for this CMS | run this command |
    | - | - |
    | [Core-CMS] | `docker exec -it core_cms /bin/bash` |
    | [custom CMS][core-cms-custom] | `docker exec -it core_cms /bin/bash` |
    | [TUP-UI] | `docker exec -it tup_cms /bin/bash` |
4. Note which version of [Core-Styles] is installed e.g.\
    `npm list @tacc/core-styles`\
    <sub>Remember this. You will use it "To Revert Changes".</sub>
5. <sub>(within the container)</sub>\
   Install [Core-Styles] at your development branch e.g.\
   `npm install --save TACC/Core-Styles#name_of_your_branch`
6. <sub>(within the container)</sub>\
   Rebuild stylesheets (and collect the static files) i.e.
    | for this CMS | run this command |
    | - | - |
    | [Core-CMS] | `npm run build:css && python manage.py collectstatic --no-input` |
    | [custom CMS][core-cms-custom] | `npm run build:css --project="__CUSTOM_CMS_DIR_NAME__" && python manage.py collectstatic --no-input` |
    | | _Where `__CUSTOM_CMS_DIR_NAME__` is the name of the custom CMS directory in [Core-CMS-Custom]._ |
    | [TUP-UI] | `npm run build:css --project="tup_cms" && python manage.py collectstatic --no-input` |
7. [Open your instance of the CMS](https://localhost:8000/) and test the change.\
    <sup>You may need to clear browser cache.</sup>

### To Revert Changes

To undo your testing of Core-Styles:

1. <sub>(within the container)</sub>\
   Install Core-Styles as it was before your install e.g.\
    `npm install --save @tacc/core-styles@2.17.0`
2. <sub>(within the container)</sub>\
   Rebuild stylesheets (and collect the static files).
3. <sub>(not in the container)</sub>\
    Undo any changes to `package.json` or `package-lock.json` that you did not intend to commit.

[tup-ui]: https://github.com/TACC/tup-ui/
[core-styles]: https://github.com/TACC/Core-Styles
[core-cms]: https://github.com/TACC/Core-CMS
[core-cms-custom]: https://github.com/TACC/Core-CMS-Custom
[git-subtree]: https://www.atlassian.com/git/tutorials/git-subtree

## Archive

<details><summary>Outdated Instructions</summary>

### ☆. ✅ [`npm install`](https://docs.npmjs.com/cli/v8/commands/npm-install#description) from Core-Styles

<details><summary>Pin Core-Styles NPM install in Core-CMS at use branch, commit, tag <sub>(click to toggle steps)</sub></summary>

1. **clone [tup-ui] or [Core-Styles]**
2. checkout branch that is appropriate for your development (or testing)
3. **navigate to Core Styles clone**\
    <sub>e.g. `Core-Styles`</sub>
4. commit development
    _so you can push_
5. `git push`
    _so client can access it_
6. **navigate to Core CMS clone**\
    <sub>e.g. `cd ../Core-CMS`</sub>
7. `npm install --save-dev github:TACC/Core-Styles...`\
    _so app can load @tacc/core-styles at specific state_\
    <sub>e.g. `npm ...Core-Styles#6229442`, `npm ...Core-Styles#task/fp-123-describe-task`, `npm ...Core-Styles@v0.11.0`</sub>

<sub>⚠️ This solution is less obvious for [tup-ui]. It can be done via [obtuse command (arcane repair)](https://stackoverflow.com/a/39195334/11817077), [git submodules (team dislike)](https://git-scm.com/book/en/v2/Git-Tools-Submodules), or [third-party service (unreliable maintenance)](https://gitpkg.now.sh/) ([source](https://github.com/TACC/Core-Styles/wiki/Where-to-Maintain-This-Repo)).</sub>

</details>

### A. ✅ [`npm pack`](https://docs.npmjs.com/cli/v8/commands/npm-pack#description) in Core-Styles

<details><summary>Pack Core-Styles locally and tell Core-CMS to use local package <sub>(click to toggle steps)</sub></summary>

1. **clone [tup-ui] or [Core-Styles]**
2. checkout branch that is appropriate for your development (or testing)
3. **navigate to Core Styles clone**\
    <sub>e.g. `cd tup-ui/libs/core-styles`, `Core-Styles`</sub>
4. `npm ci`
    _so you can build_
5. `npm run build`
    _so you have a `dist`_
6. `npm run pack`
    _so you have a proper package to install_
7. **navigate to Core CMS clone**\
    <sub>e.g. `cd ../Core-CMS`</sub>
8. `npm ci`
    _so you can build_
9. `npm install --no-save path-to/core-styles/the-tarball.tgz`\
    _so app can load @tacc/core-styles from local package_\
    <sub>e.g. `npm install --no-save ../tup-ui/libs/core-styles/tacc-core-styles-0.8.0-beta.tgz`</sub>
10. `npm run build --project=core-cms`\
    <sub>(**requires** a project e.g. `core-cms`, `frontera-cms`, `texascale-org`)</sub>

</details>

### B. ✅ Using [NPM Workspaces](https://docs.npmjs.com/cli/v8/using-npm/workspaces) **and** [`npx link`](https://github.com/privatenumber/link)

<details><summary><strong>Either</strong> use a template repository <sub>(click to toggle steps)</sub></summary>

1. Clone template repository https://github.com/wesleyboar/Core-Workspace.
2. Follow the steps in its Readme.

</details>

<details><summary><strong>Or</strong> set up your own <a href="https://docs.npmjs.com/cli/v8/using-npm/workspaces">NPM workspace<a/> <sub>(click to toggle steps)</sub></summary>

1. Create a directory that has a clone of the [Core-CMS] and [tup-ui] or [Core-Styles] repos.
    - If they are already in such a parent directory, you may continue these steps from that directory.
2. Add a `package.json` into the workspace directory.
3. <details><summary>In <code>package.json</code>, add <code>workspaces</code> object of package paths. <sub>(click to toggle example)</sub></summary>

   with [tup-ui]:
    ```
      "workspaces": [
        "Core-CMS",
        "tup-ui/libs/core-styles"
      ],
    ```

   with [Core-Styles]:
    ```
      "workspaces": [
        "Core-CMS",
        "Core-Styles"
      ],
    ```
    </details>
4. In the workspace directory, run `npm ci`.
5. In the [Core-CMS] directory, run `npx link --no-save ../tup-ui/libs/core-styles`.
    - Afterward, development within [Core-CMS] should automatically use Core Styles from your local clone.
6. <details><summary>(Optional) You may add convenience scripts within the <code>package.json</code>. <sub>(click to toggle example)</sub></summary>

   with [tup-ui]:
   ```
      "scripts": {
        "core-cms:": "cd core-cms &&",
        "core-cms:demo": "npm run core-styles: npm run build:css --project=$npm_config_project && npm run core-cms: npm run build --project=$npm_config_project",
        "core-styles:": "cd tup-ui/libs/core-styles &&",
        "core-styles:demo": "npm run core-styles: npm run build:css && npm run core-styles: npm run start",
        "postinstall": "npm run core-cms: npx link ../tup-ui/libs/core-styles"
      },
    ```

   with [Core-Styles]:
   ```
      "scripts": {
        "core-cms:": "cd core-cms &&",
        "core-cms:demo": "npm run core-styles: npm run build:css --project=$npm_config_project && npm run core-cms: npm run build --project=$npm_config_project",
        "core-styles:": "cd core-styles &&",
        "core-styles:demo": "npm run core-styles: npm run build:css && npm run core-styles: npm run start",
        "postinstall": "npm run core-cms: npx link ../core-styles"
      },
    ```
    </details>

</details>

### C. ❌ Using [`npm link`](https://github.com/privatenumber/link)

<details><summary>Tell Core CMS to use your local Core Styles (via NPM) <sub>(click to toggle steps)</sub></summary>

1. **clone [tup-ui] or [Core-Styles]**
2. checkout branch that is appropriate for your development (or testing)
3. **navigate to Core Styles clone**\
    <sub>e.g. `cd tup-ui/libs/core-styles`, `cd Core-Styles`</sub>
4. `npm ci`
    _so you can build_
5. `npm run build`
    _so you have a `dist`_
6. **navigate to Core CMS clone**\
    <sub>e.g. `cd ../Core-CMS`</sub>
7. `npm ci`
    _so you can build_
8. `npm link path-to/core-styles`
    _so app can load @tacc/core-styles from local clone_\
    <sub>e.g. `npx link --no-save ../tup-ui/libs/core-styles`, `npx link --no-save ../Core-Styles`</sub>\
    <sub>(ignore symlink error about `cli.js`, or see "Known Issues")</sub>
9. `npm run build --project=core-cms`\
    <sub>(**requires** a project e.g. `core-cms`, `frontera-cms`, `texascale-org`)</sub>

    ❌ This currently fails (at `npm run build:css`) with an error about `postcss-cli` being unavailable.

    ❌ Using `npm link` [has 4 "footgun" problems](https://hirok.io/posts/avoid-npm-link#4-footguns-of-npm-link).

    ❌ Running `npm run build:demo --project=core-cms` causes `Error: Fractal themes must inherit from the base Theme class.`

    💡 The problem might be with [de-duping](https://github.com/frctl/fractal/issues/821#issuecomment-769168488).

</details>

### D. ❌ Using [`npx link`](https://github.com/privatenumber/link)

<details><summary>Tell Core-CMS to use your local Core-Styles (via third-party Node package) <sub>(click to toggle steps)</sub></summary>

1. **clone [tup-ui] or [Core-Styles]**
2. checkout branch that is appropriate for your development (or testing)
3. **navigate to Core Styles clone**\
    <sub>e.g. `cd tup-ui/libs/core-styles`, `cd Core-Styles`</sub>
4. `npm ci`
    _so you can build/pack_
5. **navigate to Core CMS clone**\
    <sub>e.g. `cd ../Core-CMS`</sub>
6. `npm ci`
    _so you can build_
7. `npx link path-to/core-styles`
    _so app can load @tacc/core-styles from local clone_\
    <sub>e.g. `npx link --no-save ../tup-ui/libs/core-styles`, `npx link --no-save ../Core-Styles`</sub>\
    <sub>(ignore symlink error about `cli.js`, or see "Known Issues")</sub>
8. `npm run build --project=core-cms`\
    <sub>(**requires** a project e.g. `core-cms`, `frontera-cms`, `texascale-org`)</sub>

    ❌ This currently fails (at `npm run build:demo`) with `Error: Fractal themes must inherit from the base Theme class.`

    💡 The problem might be with de-duping. See [frctl/fractal#821 comment](https://github.com/frctl/fractal/issues/821#issuecomment-769168488).

    ℹ️ Using `npx link` with NPM workspaces is successful.

</details>

### E. 👎 Using [@tacc/core-styles](https://www.npmjs.com/package/@tacc/core-styles)

<details><summary>Publish version to NPM just for peer testing <sub>(click to toggle steps)</sub></summary>

1. Test a change very well.
2. Publish a new version of `@tacc/core-styles`.

> ⚠️ We should **not** publish versions just for testing!

</details>

---

The following ideas _might_ affect [tup-ui].

---

### F. 💡 Return Core-Styles to [its own repo][core-styles]

<details><summary>Use Core-Styles standalone repo <sub>(click to toggle steps)</sub></summary>

Because `core-styles` being a sub-directory makes it tricky for clients to pin, we could move core-styles to [its own repo][core-styles] again, then all clients could just test `core-styles` by installing it off the relevant branch.

😕 Seems to defeat the purpose of having a monorepo.\
😕 Will not work if CMS relies on Core-Styles `dist/` (not just `source/`).¹

<sup>¹ Because `dist/` is not committed to Git, thus requires build step to create, which requires any **other** solution.</sup>

</details>

### G. ❓ Investigate [Git Subtree][git-subtree]

<details><summary>Use the Git alternative to Git submodule <sub>(click to toggle steps)</sub></summary>

The [`git subtree`][git-subtree] feature allows cloning just a sub-directory of a repo.

> ⚠️ I do not yet know how it can help nor how to use it. — Wes B.

</details>

</details>
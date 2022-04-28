## Steps

Confirm identical build output for project(s) on **default** branch versus **the branch to test**.

When checking out branches, do **not** forget to `git submodule update`, otherwise the test _will_ fail.

0. <details><summary>Clean out any previous testing following these steps.</summary>

    ```bash
    git rm -rf taccsite_cms/static/site_cms/css/build-for-compare
    rm -rf node_modules
    ```

1. <details><summary>Confirm <strong>old</strong> CSS build process works for <code>frontera-cms</code>.</summary>

	Follow `main` branch's instructions to build for Frontera CMS. (No need to `collectstatic`.)

  	</details>
2. <details><summary>Copy build output to new directory, and stage the change with Git.</summary>

    ```bash
    rm -rf taccsite_cms/static/site_cms/css/build-for-compare
    cp -r taccsite_cms/static/site_cms/css/build taccsite_cms/static/site_cms/css/build-for-compare
    git add taccsite_cms/static/site_cms/css/buid-for-compare
    ```

    </details>
3. <details><summary>Confirm <strong>new</strong> CSS build process works for <code>frontera-cms</code>.</summary>

	Follow __this__ branch's instructions to build for Frontera CMS. (No need to `collectstatic`.)

  	</details>
4. <details><summary>Replace that copied old build output with new build output (do not stage).</summary>

    ```bash
    rm -rf taccsite_cms/static/site_cms/css/build-for-compare
    cp -r taccsite_cms/static/site_cms/css/build taccsite_cms/static/site_cms/css/buid-for-compare
    ```

    </details>
5. <details><summary>Compare the build outputs via <code>git status</code>.</summary>

    ```bash
    pwd # confirm you are at CMS repo root
    git status
    ```

    </details>
6. <details><summary>Confirm you see <strong>only</strong> relevant staged changes.</summary>

    - (via `git status`) You should _only_ see "Changes to be committed" for `build-for-compare/`.
    - (via `git status`) You should _not_ see "Changes not staged for commit" for `build-for-compare/`.¹

    </details>
7. <details><summary>Clean out <strong>new</strong> build process.</summary>

    ```bash
    git rm -rf taccsite_cms/static/site_cms/css/build-for-compare
    rm -rf node_modules
    ```

8. <details><summary>Confirm <strong>old</strong> CSS build process works for <code>core-cms</code>.</summary>

	Follow `main` branch's instructions to build for Frontera CMS. (No need to `collectstatic`.)

  	</details>
9. <details><summary>Copy build output to new directory, and stage the change with Git.</summary>

    ```bash
    rm -rf taccsite_cms/static/site_cms/css/build-for-compare
    cp -r taccsite_cms/static/site_cms/css/build taccsite_cms/static/site_cms/css/build-for-compare
    git add taccsite_cms/static/site_cms/css/build-for-compare
    ```

    </details>
10. <details><summary>Confirm <strong>new</strong> CSS build process works for <code>core-cms</code>.</summary>

	Follow __this__ branch's instructions to build for Frontera CMS. (No need to `collectstatic`.)

  	</details>
11. <details><summary>Replace that copied old build output with new build output (do not stage).</summary>

    ```bash
    rm -rf taccsite_cms/static/site_cms/css/build-for-compare
    cp -r taccsite_cms/static/site_cms/css/build taccsite_cms/static/site_cms/css/build-for-compare
    ```

    </details>
12. <details><summary>Compare the build outputs via <code>git status</code>.</summary>

    ```bash
    git status
    ```

    </details>
13. <details><summary>Confirm you see <strong>only</strong> staged changes.</summary>

    - (via `git status`) You should _only_ see "Changes to be committed" for `build-for-compare/`.
    - (via `git status`) You should _not_ see "Changes not staged for commit" for `build-for-compare/`.¹

    </details>
14. Repeat as desired for each project.

---

¹ Files `taccsite_cms/settings.json` and `taccsite_cms/.env` will appear as new. You may ignore them. They are for `main` branch, but removed from **this** branch.
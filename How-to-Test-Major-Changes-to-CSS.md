## Steps

Confirm similar or identical build output for project(s) on **default** branch versus **the branch to test**.

> When checking out branches:
> - __If__ branch has change to dependency or version of dependency, __then__ run `npm ci`.
> - __If__ branch has change to `taccsite_custom`, __then__ run `git submodule update`.

0. <details><summary>Clean out any previous testing you may have done with these steps.</summary>

    ```bash
    git rm -rf taccsite_cms/static/site_cms/css/build-for-compare
    ```

1. <details><summary>Confirm CSS on <strong>default</strong> branch builds for <code>frontera-cms</code>.</summary>

	Follow **default** branch's instructions to build for Frontera CMS. (No need to `collectstatic`.)

  	</details>
2. <details><summary>Copy build output to new directory, and stage the change with Git.</summary>

    ```bash
    rm -rf taccsite_cms/static/site_cms/css/build-for-compare
    cp -r taccsite_cms/static/site_cms/css/build taccsite_cms/static/site_cms/css/build-for-compare
    git add taccsite_cms/static/site_cms/css/build-for-compare
    ```

    </details>
3. <details><summary>Confirm CSS on <strong>new</strong> branch builds for <code>frontera-cms</code>.</summary>

	Follow __new__ branch's instructions to build for Frontera CMS. (No need to `collectstatic`.)

  	</details>
4. <details><summary>Replace that copied old build output with new build output (do not stage).</summary>

    ```bash
    rm -rf taccsite_cms/static/site_cms/css/build-for-compare
    cp -r taccsite_cms/static/site_cms/css/build taccsite_cms/static/site_cms/css/build-for-compare
    ```

    </details>
5. <details><summary>Compare the build outputs via <code>git status</code>.</summary>

    ```bash
    pwd # confirm you are at CMS repo root
    git status
    ```

    </details>
6. <details><summary>Confirm you see <strong>only</strong> relevant staged changes.</summary>

    - (via `git status`) You _should_ see "Changes to be committed" for `build-for-compare/`.
    - (via `git status`) You _may_ see "Changes not staged for commit" for `build-for-compare/`.

    <br />The test instructions that led you to this document will clarify whether you should see "Changes not staged for commit" (represents build output change) and if so, what should have changed.

    </details>
7. <details><summary>Clean out <strong>new</strong> branch's built CSS.</summary>

    ```bash
    git rm -rf taccsite_cms/static/site_cms/css/build-for-compare
    npm ci
    ```

8. <details><summary>Confirm CSS on <strong>default</strong> branch builds for <code>core-cms</code>.</summary>

	Follow **default** branch's instructions to build for Frontera CMS. (No need to `collectstatic`.)

  	</details>
9. <details><summary>Copy build output to new directory, and stage the change with Git.</summary>

    ```bash
    rm -rf taccsite_cms/static/site_cms/css/build-for-compare
    cp -r taccsite_cms/static/site_cms/css/build taccsite_cms/static/site_cms/css/build-for-compare
    git add taccsite_cms/static/site_cms/css/build-for-compare
    ```

    </details>
10. <details><summary>Confirm CSS <strong>new</strong> branch builds for <code>core-cms</code>.</summary>

	Follow __new__ branch's instructions to build for Frontera CMS. (No need to `collectstatic`.)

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

    - (via `git status`) You _should_ see "Changes to be committed" for `build-for-compare/`.
    - (via `git status`) You _may_ see "Changes not staged for commit" for `build-for-compare/`.

    <br />The test instructions that led you to this document will clarify whether you should see "Changes not staged for commit" (represents build output change) and if so, what should have changed.

    </details>
14. Repeat as desired for each project.

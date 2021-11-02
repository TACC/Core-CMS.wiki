# Setup

## Notice

This setup will result in __two__ CMS instances, but __one__ CMS directory with static assets, templates, settings, et cetera.

<details>

- __one__ set of CMS static assets, templates, and settings (shared between _standalone_ CMS and _Portal_ CMS)
- __two__ sets of CMS pages (one each for _standalone_ CMS and _Portal_ CMS) i.e. two databases and `/media`'s
- __one__ Docs `/docs` (shared between _standalone_ Docs and _Portal_ Docs)
- __two__ sets of docker image layers for Docs (one each for _standalone_ Docs and _Portal_ Docs)

</details>

Consider distinguishing _standalone_ CMS and _Portal_ CMS, because they will look identical.

<details><summary>Suggestions</summary>

- in _standalone_ CMS `secrets.py`, add `INCLUDES_CORE_PORTAL = False`
- add unique homepage content to both CMS homepages
- add unique titles for pages in the navigation

</details>

## CMS

1. Have an existing [Core-CMS](https://github.com/TACC/Core-CMS) in which you know how to develop.
1. Checkout relevant branch.⁵
1. Run command `npm run build`.

### If You Did _Not_ Use a Custom Docker Compose File, Then Do So

If you used `make build` and `make start`, you are using a docker compose file with container name(s) that will conflict with Portal.

1. Copy `docker-compose.dev.yml` as `docker-compose.custom.yml`.
1. In the `docker-compose.custom.yml` file, replace `core_cms` with `sad_cms`, e.g.:
    - `core_cms` → `sad_cms`
    - `core_cms_postgres` → `sad_cms_postgres`
    - `core_cms_postgres_data` → `sad_cms_postgres_data`
    - ...
1. (If no `taccsite_cms/secrets.py` file),
    1. Create `taccsite_cms/secrets.py`.
    2. Copy `DATABASES = { ... }` from `taccsite_cms/settings.py` to `taccsite_cms/secrets.py`.
1. In the `taccsite_cms/settings.local.py` file, replace "core_cms_postgres" with "sad_cms_postgres".
1. (If docker containers are running) Stop (i.e. bring `down`) the docker containers.
1. Rebuild the `cms` docker container using custom docker compose file.

    <details><summary>Commands to Run</summary>

    - If building from a _different_ CMS image, then rebuild _without cache_ ([source][rebuild-container]):
        1. `docker-compose -f docker-compose.custom.yml build --no-cache cms`
        2. `docker-compose -f docker-compose.custom.yml up --force-recreate --no-deps -d cms`
    - If building from the _same_ CMS image, then you may simply restart containers:
        1. `docker-compose -f docker-compose.custom.yml up`

    </details>
1. In the CMS container, collect static assets.³
1. (If error contacting database) Stop (i.e. bring `down`) then Restart (i.e. bring `up`) the docker containers.⁴
1. (If building assets locally) In the CMS container, run `python manage.py collectstatic --no-input`.

> __Note__: Commands or changes that reference `core_cms` or `core_cms_...` should instead be `sad_cms` or `sad_cms_...`.

## Docs

### Method A

1. Have an existing [frontera-tech-docs](https://bitbucket.org/taccaci/frontera-tech-docs/) in which you know how to develop.
1. Checkout relevant branch.⁵
1. __For each change__, follow the next steps:
1. (may be optional) Commit change (to create a new commit has for docker to use as a tag)
1. Run `make build`.
1. Save the docker tag from the output:

    <details><summary>Truncated Example Output</summary>

    > `... taccwma/frontera-tech-docs:1234567 ...`

    Where `1234567` is a string of characters.

    </details>
1. Repeat "Portal" step 7 at "[…] Values to Change".
1. Repeat "Portal" step 9.

### Method B

> This method is newly documented, and may be unreliable or not streamlined.

1. __For each change__, follow the next steps:
1. (may be optional) Commit change (to create a new commit has for docker to use as a tag)
1. Have an existing [Frontera_Docs](https://jenkins01.tacc.utexas.edu/job/Frontera_Docs/) build to use.
1. Save the docker tag from the build output:

    <details><summary>Truncated Example Output</summary>

    > `... taccwma/frontera-docs:1234567 ...`

    Where `1234567` is a string of characters.

    </details>
1. Repeat "Portal" step 7 at "[…] Values to Change".
1. Repeat "Portal" step 9.

### Method C

> This method is the oldest Wes has documented, but it has been unreliable for him.

1. Have an existing [frontera-tech-docs](https://bitbucket.org/taccaci/frontera-tech-docs/) in which you know how to develop.
1. Checkout relevant branch.⁵
1. (might be necessary) In the relevant `docker-compose` config file, disable in the `services`:`cms`:`volumes` directories __not__ to sync.

    <details><summary>Volumes to Disable</summary>

    ```
          # - /var/www/frontera/docs:/docs/site
    ```
    > This ensures the built docs stay _within_ the current directory.

    </details>

1. __For each change__, follow the next steps:
1. In the environment\*, run `mkdocs build`.

    > \* The environment can be your local machine (a Python virtual environment is recommended) or a running docker container (but the Docs docker container is closed after build is complete—last confirmed on 2021-08).

## Portal

1. Have an existing [Core-Portal](https://github.com/TACC/Core-Portal) in which you know how to develop.
1. (If docker containers are running) Stop (i.e. bring `down`) the docker containers.
1. Ensure relevant CMS secrets are up to date and accurate.
1. Ensure specific CMS secrets are set as follows:

    - `_PORTAL = True` (so the CMS knows it is hosted with a Portal)
    - `_LDAP_ENABLED = False` (or you will be unable to login to Portal)

1. Checkout relevant branch.⁵
1. Add symlink in Portal to sync local stand-alone CMS content:

    <details><summary>Symlinks to Create</summary>

    1. Replace Directory of Volume Mounts with Symlink to Stand-Alone CMS
        ```
        rm -rf ${__PATH_TO_LOCAL_CORE_PORTAL__}/server/cms
        ln -s ${__PATH_TO_LOCAL_CORE_CMS__} ${__PATH_TO_LOCAL_CORE_PORTAL__}/server/cms-standalone
        ```

    1. Replace Directory / Volume Mounts with Symlink to Stand-Alone Docs Output
        ```
        rm -rf ${__PATH_TO_LOCAL_CORE_PORTAL__}/server/docs
        ln -s ${__PATH_TO_LOCAL_DOCS_REPO__}/site ${__PATH_TO_LOCAL_CORE_PORTAL__}/server/docs-standalone
        ```

    </details>

1. Update the relevant `docker-compose` config file to sync local stand-alone CMS content:

    <details><summary>Volumes to Change in CMS</summary>

    Make these replacements in `services`:`cms`:`volumes`:

    - `../../cms/` → `../../cms-standalone/`*

    > \* __Except__ for `../../cms/media`, because it relies on Portal-specific CMS database. Changing it may cause problems with user upload of files in CMS.

    </details>
    <details><summary>Volumes to Add to Nginx</summary>

    To ensure Nginx container has actual directory contents, not broken symlink(s).

    1. Make these replacements in `services`:`nginx`:`volumes`:

        - `../../cms/` → `../../cms-standalone/`*

        Then add `server/cms-standalone` on its own line in `.git/info/exclude`.†

        > \* __Except__ for `../../cms/media`, because it was __not__ changed in `services`:`cms`:`volumes`.\
        > † This tells Git to ignore this new directory with __no__ need to edit `.gitignore`.

    2. (If using "Docs" "Method C") Make these replacements in `services`:`nginx`:`volumes`:

        - `../../docs/` → `../../docs-standalone/`*

        Then add `server/cms-standalone` on its own line in `.git/info/exclude`.†

        > \* Doing this for other Docs methods might not be a problem.\
        > † This tells Git to ignore this new directory with __no__ need to edit `.gitignore`.

    </details>

    <details><summary>Values to Change (only for "Docs" "Method A" and "Method B")</summary>

    Replace the `services`:`docs`:`image` with the one from "Docs" "Method A/B" step 4.

    </details>

1. Rebuild the `cms` docker container _without cache_. ([source][rebuild-container])

    <details><summary>Commands to Run</summary>

    ```
    docker-compose -f server/conf/docker/docker-compose-dev.all.debug.yml up --force-recreate --no-deps -d cms
    ```

    > The `make stop` and `make start` commands are not adequate.

    </details>

1. Rebuild the `docs` docker container _without cache_. ([source][rebuild-container])

    <details><summary>Commands to Run</summary>

    ```
    docker-compose -f server/conf/docker/docker-compose-dev.all.debug.yml up --force-recreate --no-deps -d docs
    ```

    > The `make stop` and `make start` commands are not adequate.

    </details>

1. (might be necessary) (could be overkill) Rebuild the `nginx` docker container _without cache_. ([source][rebuild-container])

    <details><summary>Commands to Run</summary>

    ```
    docker-compose -f server/conf/docker/docker-compose-dev.all.debug.yml up --force-recreate --no-deps -d nginx
    ```

    </details>

1. Start (i.e. bring `up`) the docker containers.
1. (If `cms` service has error contacting database) Stop (i.e. bring `down`) then Restart (i.e. bring `up`) the docker containers.⁴

## Troubleshooting

<details><summary>Header Content Load Returns Server Error</summary>

The CMS service has likely crashed.

1. Check CMS container logs.
    - If you see `ModuleNotFoundError: No module named 'test_without_migrations'`, then continue to next step.
    - If you see `ModuleNotFoundError: No module named 'some_module.you_know_exists'`, then check `settings.py` for syntax error within `INSTALLED_APPS`.
    - If you see something else, then this document has no specific guidance.
2. `docker exec -it core_portal_cms /bin/bash`
    - `pip3 install --no-cache-dir -r requirements.txt`
    - `exit`
3. Restart the CMS service. Methods:
    - In Docker Desktop's Dashboard, in the `core_portal_cms`, click "↻" button.
    - `docker-compose -f server/conf/docker/docker-compose-dev.all.debug.yml restart cms`

</details>
<details><summary>Either <code>cep.dev</code> or <code>cep.dev/workbench</code> Returns 502 Server Error</summary>

The Nginx service has likely crashed.

1. Restart the Nginx service:
    - In Docker Desktop's Dashboard, in the `core_portal_nginx`, click "↻" button.
    - `docker-compose -f server/conf/docker/docker-compose-dev.all.debug.yml restart nginx`

</details>

## Footnotes

> ³ When you rebuild, the Node build output may be absent (because `- .:/code` entry for `volumes` overwrites containers files originating from image).
> 
> ⁴ The first start _may_ hit a database contact error, `Name or service not known`. The second start should not.
> 
> ⁵ So that the CMS test is against the correct Portal code:
> - _If_ the CMS branch has an accompanying Portal branch, _then_ checkout that accompanying Portal branch.
> - _If_ the CMS branch does __not__ have an accompanying Portal branch, _then_ checkout `main`.

[rebuild-container]: https://stackoverflow.com/a/50802581/11817077
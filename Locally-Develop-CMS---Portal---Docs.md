## Audience

Developers who already have a https://github.com/TACC/Core-Portal/ running, but want to run and develop on a https://github.com/TACC/Core-CMS/ and [taccaci/frontera-tech-docs](https://bitbucket.org/taccaci/frontera-tech-docs/) simulataneously.

## Setup

### Notice

This setup will result in __two__ CMS instances, but __one__ CMS directory with static assets, templates, settings, et cetera.

<details>

- __one__ set of CMS static assets, templates, and settings (shared between _standalone_ CMS and _Portal_ CMS)
- __two__ sets of CMS pages (one each for _standalone_ CMS and _Portal_ CMS) i.e. two databases and `/media`'s
- __one__ Docs `/docs` (shared between _standalone_ Docs and _Portal_ Docs)
- __two__ sets of docker image layers for Docs (one each for _standalone_ Docs and _Portal_ Docs)

</details>

Consider distinguishing _standalone_ CMS and _Portal_ CMS, because they will look identical.

<details><summary>Suggestions</summary>

- in _standalone_ CMS `settings_local.py`, add `INCLUDES_CORE_PORTAL = False`
- add unique homepage content to both CMS homepages
- add a link to the other CMS in the navigation of each:
    - "Portal CMS → S.A.D. CMS" (use "Advanced settings" to redirect to http://localhost:8000)
    - "S.A.D. CMS → Portal CMS" (use "Advanced settings" to redirect to https://cep.dev)
- change the logo for each using their respective `settings_local.py` files

</details>

### CMS

#### If You Did _Not_ Use a Custom Docker Compose File, Then Do So

The default docker compose file has container name(s) that will conflict with Portal's.

1. Follow [How to Use a Custom Docker Compose File](https://github.com/TACC/Core-CMS/wiki/How-to-Use-a-Custom-Docker-Compose-File).
1. (If docker containers are running) Stop (i.e. bring `down`) the docker containers.
1. Rebuild and/or Restart the `cms` docker container using custom docker compose file.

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

> __Important__: Any code or command referencing `core_cms` or `core_cms_...` must instead be `sad_cms` or `sad_cms_...`, e.g.:
> - in `docker-compose.custom.yml`
> - in `secrets.py`
> - in `README.md` (do not edit, just remember to change if copying its commands)

### Docs

#### Method A

> This method is newly documented, and may be unreliable or not streamlined.

<details>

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
1. Repeat "Portal" step 6 at "[…] Values to Change".
1. Wait for build to complete (inside Docker container).
1. (necessary?) Repeat "Portal" step 8.

</details>

#### Method B

> This method is newly documented, and may be unreliable or not streamlined.

<details>

1. __For each change__, follow the next steps:
1. (may be optional) Commit change (to create a new commit has for docker to use as a tag)
1. Have an existing [Frontera_Docs](https://jenkins01.tacc.utexas.edu/job/Frontera_Docs/) build to use.
1. Save the docker tag from the build output:

    <details><summary>Truncated Example Output</summary>

    > `... taccwma/frontera-docs:1234567 ...`

    Where `1234567` is a string of characters.

    </details>
1. Repeat "Portal" step 6 at "[…] Values to Change".
1. Wait for build to complete (inside Docker container).
1. (necessary?) Repeat "Portal" step 8.

</details>

#### Method C

1. Have an existing [frontera-tech-docs](https://bitbucket.org/taccaci/frontera-tech-docs/) in which you know how to develop.
1. Checkout relevant branch.⁵
1. Copy `docker-compose.yml` as `docker-compose.custom.yml`.
1. Add `docker-compose.custom.yml` on its own line in `.git/info/exclude`.*

    > * This tells Git to ignore this new directory with __no__ need to edit `.gitignore`.
1. In the `docker-compose.custom.yml` file, disable volume in `services`:`frontera_docs`:`volumes`.

    <details><summary>Volumes to Disable</summary>

    ```
          # - /var/www/frontera/docs:/docs/site
    ```
    > This ensures the built docs stay _within_ the current directory.

    </details>

1. __For each change__, follow the next steps:
1. Rebuild and/or Restart the `docs` docker container _without cache_. ([source][rebuild-container])

    <details><summary>Commands to Run</summary>

    - If testing a change to requirements or docker config, then rebuild _without cache_ ([source][rebuild-container]):
        1. `docker-compose -f docker-compose.custom.yml build --no-cache frontera_docs`
        2. `docker-compose -f docker-compose.custom.yml up --force-recreate --no-deps frontera_docs`
    - If testing a change to just docs and assets, then you may recreate and restart:
        1. `docker-compose -f docker-compose.custom.yml up --force-recreate --no-deps frontera_docs`

    </details>
1. Wait for build to complete.

### Portal

1. Have an existing [Core-Portal](https://github.com/TACC/Core-Portal) in which you know how to develop.
1. (If docker containers are running) Stop (i.e. bring `down`) the docker containers.
1. Ensure relevant CMS secrets are up to date and accurate.
1. Checkout relevant branch.⁵
1. Add symlink in Portal to sync local stand-alone CMS content:

    <details><summary>Symlinks to Create</summary>

    1. Replace Directory of Volume Mounts with Symlink to Stand-Alone CMS
        ```
        rm -rf ${__PATH_TO_LOCAL_CORE_PORTAL__}/server/cms
        ln -s ${__PATH_TO_LOCAL_CORE_CMS__} ${__PATH_TO_LOCAL_CORE_PORTAL__}/server/cms-standalone
        ```
        Add `server/cms-standalone` on its own line in `.git/info/exclude`.*
    2. (If using "Docs" "Method C") Replace Directory / Volume Mounts with Symlink to Stand-Alone Docs Output
        ```
        rm -rf ${__PATH_TO_LOCAL_CORE_PORTAL__}/server/docs
        ln -s ${__PATH_TO_LOCAL_DOCS_REPO__}/site ${__PATH_TO_LOCAL_CORE_PORTAL__}/server/docs-standalone
        ```
        Add `server/docs-standalone` on its own line in `.git/info/exclude`.*

    > * This tells Git to ignore this new directory with __no__ need to edit `.gitignore`.

    </details>

1. Update the relevant `docker-compose` config file to sync local stand-alone CMS content:

    <details><summary>Volumes to Add to and Change in <code>cms</code> Container</summary>

    To ensure CMS container mostly uses stand-alone CMS, not Portal's internal CMS.

    1. Add these replacements in `services`:`cms`:`volumes`:

        - `../../cms-standalone:/code`
        - `../cms/settings_local.py:/code/taccsite_cms/settings_local.py`

    2. Add new file `server/conf/cms/settings_local.py` with content
        ```
        INCLUDES_CORE_PORTAL = True
        ```

        > This tells the stand-alone CMS to provide CMS navigation markup (for the Portal).

    3. Make these replacements in `services`:`cms`:`volumes`:

        - `../../cms-standalone/static:/code/static` → `../../cms-standalone/static:/code/static`

    </details>

    <details><summary>Volumes to Add to <code>nginx</code> Container</summary>

    To ensure Nginx container has actual directory contents, not broken symlink(s).

    1. Add these volumes in `services`:`nginx`:`volumes`:

        - `../../cms-standalone/static:/srv/www/portal/server/cms/static`
        - `../../cms/media:/srv/www/portal/server/cms/media`

    2. (If using "Docs" "Method C") Add these volumes in `services`:`nginx`:`volumes`:

        - `../../docs-standalone:/srv/www/portal/server/docs`

    </details>

    <details><summary>Values to Change in <code>docs</code> Container (only for "Docs" "Method A" and "Method B")</summary>

    Replace the `services`:`docs`:`image` with the one from "Docs" "Method A/B" step 4.

    </details>

1. Restart the `cms` docker container _without cache_. ([source][rebuild-container])

    <details><summary>Commands to Run</summary>

    ```
    docker-compose -f server/conf/docker/docker-compose-dev.all.debug.yml up --force-recreate --no-deps -d cms
    ```

    > The `make stop` and `make start` commands are not adequate.

    </details>

1. Restart the `docs` docker container _without cache_. ([source][rebuild-container])

    <details><summary>Commands to Run</summary>

    ```
    docker-compose -f server/conf/docker/docker-compose-dev.all.debug.yml up --force-recreate --no-deps -d docs
    ```

    > The `make stop` and `make start` commands are not adequate.

    </details>

1. (might be necessary) (could be overkill) Restart the `nginx` docker container _without cache_. ([source][rebuild-container])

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

## Workflow Changes

### Build CMS Static Assets

To make sure Stand-Alone CMS and Portal CMS both receive re-built CSS assets, run:

```
npm run build && docker exec -it sad_cms python3 manage.py collectstatic --no-input && docker exec -it core_portal_cms python3 manage.py collectstatic --no-input
```

## Footnotes

> ³ When you rebuild, the Node build output may be absent (because `- .:/code` entry for `volumes` overwrites containers files originating from image).
> 
> ⁴ The first start _may_ hit a database contact error, `Name or service not known`. The second start should not.
> 
> ⁵ So that the CMS test is against the correct Portal code:
> - _If_ the CMS branch has an accompanying Portal branch, _then_ checkout that accompanying Portal branch.
> - _If_ the CMS branch does __not__ have an accompanying Portal branch, _then_ checkout `main`.

[rebuild-container]: https://stackoverflow.com/a/50802581/11817077
# Setup

## CMS

1. Have an existing [Core-CMS](https://github.com/TACC/Core-CMS) in which you know how to develop.
1. (If docker containers are running) Stop (i.e. bring `down`) the docker containers.
1. Checkout relevant branch.⁵
1. Run command `npm run build`.
1. (If building from a different CMS image) Rebuild the `cms` docker container _without cache_. ([source][rebuild-container])

    <details><summary>Steps to Choose</summary>

    - If you *did* change CMS image:³
        1. `docker-compose build --no-cache cms`
        2. `docker-compose up --force-recreate --no-deps -d cms`
    - If you *did __not__* change CMS image:
        1. `docker-compose -f server/conf/docker/docker-compose-dev.all.debug.yml build --no-cache cms`
        2. `docker-compose -f server/conf/docker/docker-compose-dev.all.debug.yml up --force-recreate --no-deps -d cms`

    > The `make stop` and `make start` commands are not adequate.

    </details>
1. Start (i.e. bring `up`) the docker containers.
1. (If error contacting database) Stop (i.e. bring `down`) then Restart (i.e. bring `up`) the docker containers.⁴
1. In the CMS container, run `python manage.py collectstatic --no-input`.

## Portal

1. Have an existing [Core-Portal](https://github.com/TACC/Core-Portal) in which you know how to develop.
1. (If docker containers are running) Stop (i.e. bring `down`) the docker containers.
1. Ensure relevant CMS secrets are up to date and accurate.
1. Ensure specific CMS secrets are set as follows:

    - `_PORTAL = True` (so the CMS knows it is hosted with a Portal)
    - `_LDAP_ENABLED = False` (or you will be unable to login to Portal)

1. Checkout relevant branch.⁵
1. In the relevant `docker-compose` config file, add to the `services`:`cms`:`volumes` directories to sync beyond `static` and `media`.

    <details><summary>Volumes to Add</summary>

    ```
          - ../../cms/taccsite_cms/templates:/code/taccsite_cms/templates
          - ../../cms/taccsite_custom:/code/taccsite_custom
    ```
    > You may add more volumes if you need to edit more files than these sync.

    </details>

1. Add symlinks to CMS content:

    <details><summary>Symlinks to Create</summary>

    1. Replace Auto-Generated Directories with Symlinks
        ```
        ln -Fs __PATH_TO_LOCAL_CORE_CMS__/static __PATH_TO_LOCAL_CORE_PORTAL__/server/cms/static
        ```
        > Do not replace the `media/` directory, because that is tied to the Portal's CMS database, which these instructions do not describe how to sync.

    2. Create New Symlink Directories
        ```
        ln -s __PATH_TO_LOCAL_CORE_CMS__/taccsite_cms/templates __PATH_TO_LOCAL_CORE_PORTAL__/server/cms/taccsite_cms/templates
        ln -s __PATH_TO_LOCAL_CORE_CMS__/taccsite_custom __PATH_TO_LOCAL_CORE_PORTAL__/server/cms/taccsite_custom
        ```
        > You may add more symlinks if you need to edit more files than these sync.

    </details>

1. Rebuild the `cms` docker container _without cache_. ([source][rebuild-container])

    <details><summary>Commands to Run</summary>

    1. `docker-compose -f server/conf/docker/docker-compose-dev.all.debug.yml build --no-cache cms`
    2. `docker-compose -f server/conf/docker/docker-compose-dev.all.debug.yml up --force-recreate --no-deps -d cms`

    > The `make stop` and `make start` commands are not adequate.

    </details>

1. Start (i.e. bring `up`) the docker containers.
1. (If error contacting database) Stop (i.e. bring `down`) then Restart (i.e. bring `up`) the docker containers.⁴

## Docs

1. Have an existing [frontera-tech-docs](https://bitbucket.org/taccaci/frontera-tech-docs/) in which you know how to develop.
1. Checkout relevant branch.⁵
1. In the relevant `docker-compose` config file, disable in the `services`:`cms`:`volumes` directories __not__ to sync.

    <details><summary>Volumes to Disable</summary>

    ```
          # - /var/www/frontera/docs:/docs/site
    ```
    > This ensures the built docs stay _within_ the current directory.

    </details>

1. In the environment\*, run `mkdocs build`.

    > \* The environment can be your local machine, a `venv`, or a Docker container if that is possible with the repo.

## Footnotes

> ³ __Warning__: _If_ you `-f docker-compose...yml`, _then_ the (because `- .:/code` entry for `volumes` overwrites containers files originating from image).
> 
> ⁴ The first start _may_ hit a database contact error, `Name or service not known`. The second start should not.
> 
> ⁵ So that the CMS test is against the correct Portal code:
>     - _If_ the CMS branch has an accompanying Portal branch, _then_ checkout that accompanying Portal branch.
>     - _If_ the CMS branch does __not__ have an accompanying Portal branch, _then_ checkout `main`.

[rebuild-container]: https://stackoverflow.com/a/50802581/11817077
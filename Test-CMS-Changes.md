## Via Remote CMS Docker Image on Remote Server

1. Deploy branch on available development server for the relevant project.

## Via Local CMS Docker Image on Local Standalone CMS

1. Have an existing [Core-CMS](https://github.com/TACC/Core-CMS/blob/main/README.md).
1. (If docker containers are running) Stop (i.e. bring `down`) the docker containers.
1. Checkout branch to test.
1. Run command `npm run build`.
1. Start (i.e. bring `up`) the docker containers.

## Via Remote CMS Docker Image on Local Standalone CMS

1. Have an existing [Core-CMS](https://github.com/TACC/Core-CMS).
1. (If docker containers are running) Stop (i.e. bring `down`) the docker containers.
1. Ensure CMS secrets are up to date and accurate.
1. Checkout relevant branch.¹
1. Delete local CMS `static` directory __and__ all local `build` directories.²

    <details><summary>Steps</summary>

    From repo root:
    - `rm -rf static`
    - `rm -rf taccsite_cms/static/**/build`
    - `rm -rf taccsite_custom/*/static/**/build`

    </details>

1. In the relevant `docker-compose` config file, update the `services`:`cms`:`image` value to a provided docker image tag.
1. [Rebuild the `cms` docker container _without cache_][rebuild-container].

    <details><summary>Steps</summary>

    1. `docker-compose build --no-cache cms` (beware of `-f`)³
    1. `docker-compose up --force-recreate --no-deps -d cms` (beware of `-f`)³

    </details>

1. Start (i.e. bring `up`) the docker containers.
1. (If error contacting database) Stop (i.e. bring `down`) then Restart (i.e. bring `up`) the docker containers.⁴
1. In the CMS container, run `python manage.py collectstatic --no-input`.

## Via Remote CMS Docker Image on Local Portal (with CMS)

> ⚠️ __Warning__: These steps have __not__ been thoroughly verified.

1. Have an existing [Core-Portal](https://github.com/TACC/Core-Portal).
1. (If docker containers are running) Stop (i.e. bring `down`) the dockers.
1. Checkout relevant branch.⁵
1. Ensure CMS secrets are up to date and accurate.
1. Delete local CMS `static` directory.²

    <details><summary>Steps</summary>

    From repo root:
    - `rm -rf server/cms/static`

    </details>

1. In the relevant `docker-compose` config file, update the `services`:`cms`:`image` value to a provided docker image tag.
1. [Rebuild the `cms` docker container _without cache_][rebuild-container].

    <details><summary>Steps</summary>

    ```
    docker-compose -f server/conf/docker/docker-compose-dev.all.debug.yml up --force-recreate --no-deps -d cms
    ```

    </details>

1. Start (i.e. bring `up`) the docker containers.
1. (If error contacting database) Stop (i.e. bring `down`) then Restart (i.e. bring `up`) the docker containers.⁴
1. In the CMS container, run `python manage.py collectstatic --no-input`.

---

<details><summary>Footnotes</summary>

1. Which branch?
    - For testing changes to *any files __except__ `secrets.py`*, checkout `main` as a precaution to avoid an inaccurate test.
      > The files to test _should_ come from the image, not your local machine. If you have locally checked out `main`, and any files in the docker are _unintentionally_ synced from your local environment to the docker, then they are the _wrong_ files, thus more likely to cause a test failure.
    - For testing changes to *`secrets.py`*, checkout relevant branch __and__ edit `volumes` in relevant `docker-compose` files to sync the `secrets.py` file:

      ```
            - ${PWD}/taccsite_cms/secrets.py:/code/taccsite_cms/secrets.py
      ```

2. Why delete? To be sure that any static files in the CMS docker container originate from the image and were not synced from your local environment.
3. __If__ you intend to test a remote image _**without** local modification_, __then__ do __not__ use `-f docker-compose.dev.yml` (nor `docker-compose.custom.yml` based on `docker-compose.dev.yml`), because the `- .:/code` entry for `volumes` will overwrite the containers files originating from the image.
4. The first start _may_ hit a database contact error, `Name or service not known`. The second start should not.
5. So that the CMS test is against the correct Portal code:
    - _If_ the CMS branch has an accompanying Portal branch, _then_ checkout that accompanying Portal branch.
    - _If_ the CMS branch does __not__ have an accompanying Portal branch, _then_ checkout `main`.

</details>

## Via Local CMS on Local Portal

Advanced. See [[Locally Develop CMS + Portal + Docs]].




[rebuild-container]: https://stackoverflow.com/a/50802581/11817077
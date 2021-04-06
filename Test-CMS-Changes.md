# Via Local CMS Docker Image on Local Standalone CMS

1. Have an existing [Core-CMS](https://github.com/TACC/Core-CMS/blob/main/README.md).
1. (If docker containers are running) Stop (i.e. bring `down`) the docker containers.
1. Checkout relevant branch.
1. Run command `npm run build`.
1. Start (i.e. bring `up`) the docker containers.

# Via Remote CMS Docker Image on Local Standalone CMS

> __Warning__: These steps have __not__ been thoroughly verified.

1. Have an existing [Core-CMS](https://github.com/TACC/Core-CMS).
1. (If docker containers are running) Stop (i.e. bring `down`) the docker containers.
1. Checkout relevant branch.
1. Delete `/static` directory.
1. Delete local `build` directories:
    - `rm -rf taccsite_cms/static/*/css/build`
    - `rm -rf taccsite_custom/*/static/*/css/build`
1. In the relevant `docker-compose` config file, update the `services`:`cms`:`image` value to a provided docker image tag.
1. [Rebuild the `cms` docker container _without cache_][rebuild-container].
    1. `docker-compose build --no-cache cms` (beware of `-f`)¹
    1. `docker-compose up --force-recreate --no-deps -d cms` (beware of `-f`)¹
    1. Start (i.e. bring `up`), stop (i.e. bring `down`), then re-start (i.e. bring `up`) the docker containers.²

1. Start (i.e. bring `up`) the docker containers.
1. In the CMS container, run `python manage.py collectstatic --no-input`.

<details><summary>Footnotes</summary>

1. Do __*NOT*__ use `-f docker-compose.dev.yml` (nor `docker-compose.custom.yml` based on `docker-compose.dev.yml`), because the `- .:/code` entry for `volumes` will overwrite the Docker's freshly, internally built `build` directories (with the emptied directories in step 5).
2. The first start may hit a database contact error, `Name or service not known`. The second start should not.

</details>

# Via Remote CMS Docker Image on Local Portal (with CMS)

> __Warning__: These steps have __not__ been thoroughly verified.

1. Have an existing [Core-Portal](https://github.com/TACC/Core-Portal).
1. (If docker containers are running) Stop (i.e. bring `down`) the dockers.
1. Checkout relevant branch.
1. Delete `/server/cms/static` directory.
1. In the relevant `docker-compose` config file, update the `services`:`cms`:`image` value to a provided docker image tag.
1. [Rebuild the `cms` docker container _without cache_][rebuild-container].
1. Start (i.e. bring `up`) the docker containers.
1. In the CMS container, run `python manage.py collectstatic --no-input`.

[rebuild-container]: https://stackoverflow.com/a/50802581/11817077
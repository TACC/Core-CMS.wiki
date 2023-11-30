## Overview

In [Core-CMS] make changes. Snapshot the container. In [TUP-UI], use the local CMS image.

## Steps

[tup-ui]: https://github.com/TACC/tup-ui/
[core-cms]: https://github.com/TACC/Core-CMS

### TACC/Core-CMS

> **Note**
> If another CMS container is running, shut it down.

> **Important**
> If you have changed any dependencies (e.g. [Locally Develop CMS and Styles](https://github.com/TACC/Core-CMS/wiki/Locally-Develop-CMS-and-Styles)), pin those changes via appropriate lock file (e.g. `npm install --save …`); otherwise the `build` step will overwrite those changes.

1. `docker-compose -f docker-compose.dev.yml build --build-arg BUILD_ID="my-local-build-N"`\
    <sub>Where `my-local-build` should be unique each time, to trigger a new stylesheet build.</sub>
2. `docker-compose -f docker-compose.dev.yml up --detach`
3. `docker exec -it core_cms sh -c "python manage.py collectstatic --no-input"`
4. (optional) Verify your change is present on your Core-CMS.
5. `docker commit core_cms`\
    <sub>The output (with or without `sha256:`) is your `__IMAGE_ID__`.</sub>
6. `docker tag __IMAGE_ID__ __LOCAL_TAG_NAME__`\
    <sub>You may choose any name you would like for `__LOCAL_TAG_NAME__`.</sub>
7. `docker-compose -f docker-compose.dev.yml stop`

<sup>The container snapshot steps are a streamlined version of [(internal) How to Create Docker Image from Local Container](https://confluence.tacc.utexas.edu/x/FgDbDQ).</sup>

### TACC/tup-ui

> **Note**
> If another CMS container is running, shut it down.

8. Open `apps/tup-cms/Dockerfile` for editing.
9. Change `FROM taccwma/core-cms:...` to `FROM __LOCAL_TAG_NAME__`.\
    <sub>Or the tag name of any other image you want to test.</sub>
10. `docker-compose -f apps/tup-cms/docker-compose.dev.yml build --no-cache`
11. `npx nx serve tup-cms`
12. Verify your change is present on your tup-ui.

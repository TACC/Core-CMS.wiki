## Overview

In [Core-CMS] make changes. Snapshot the container. In [TUP-UI], use the local CMS image.

## Steps

[tup-ui]: https://github.com/TACC/tup-ui/
[core-cms]: https://github.com/TACC/Core-CMS

### TACC/Core-CMS

> **Note**
> If another CMS container is running, shut it down.

1. `docker-compose -f docker-compose.dev.yml build`\
    <sub>For **every** test of [TACC/Core-CMS][core-cms] change on [TACC/tup-ui][tup-ui], this is (unexpectedly) required.\
    For **initial** setup of [TACC/Core-CMS][core-cms] for testing, if image is not already built, this is necessary.</sub>
2. `docker-compose -f docker-compose.dev.yml up --detach`
3. `docker exec -it core_cms /bin/bash`
4. `npm run build:css && python manage.py collectstatic --no-input`
5. `exit`
6. `docker commit core_cms`\
    <sub>Of the output `sha256:f33...`, copy the `f33...`. It is your `__IMAGE_ID__`.</sub>
7. `docker tag __IMAGE_ID__ __LOCAL_TAG_NAME__`\
    <sub>You may choose any name you would like for `__LOCAL_TAG_NAME__`.</sub>

<sup>The container snapshot steps are a streamlined version of [(internal) How to Create Docker Image from Local Container](https://confluence.tacc.utexas.edu/x/FgDbDQ).</sup>

### TACC/tup-ui

> **Note**
> If another CMS container is running, shut it down.

8. Edit `apps/tup-cms/Dockerfile`.
9. Change `FROM taccwma/core-cms:...` to `FROM __LOCAL_TAG_NAME__`.
    <sub>Or the tag name of any other image you want to test.</sub>
10. `docker-compose -f apps/tup-cms/docker-compose.dev.yml build --no-cache`
11. `npx nx serve tup-cms`

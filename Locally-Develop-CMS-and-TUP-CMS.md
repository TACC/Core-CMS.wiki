## Overview

In [Core-CMS] make changes. Build a CMS image. In client repo, use the CMS image snapshot.

## Steps

[tup-ui]: https://github.com/TACC/tup-ui/
[core-cms]: https://github.com/TACC/Core-CMS
[core-cms-custom]: https://github.com/TACC/Core-CMS-Custom

### First, In [Core-CMS] Clone

Build and save a CMS container image.

<details><summary><strong>Build a CMS Image Remotely</strong> (Requires Access)</summary>

Follow [(internal) How To Docs - How To Build & Deploy a CMS Website - Core-CMS](https://tacc-main.atlassian.net/wiki/x/YAVv).

</details>

<details><summary><strong>Build a CMS Image Locally</strong> (More Steps)</summary>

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

<sup>The container snapshot steps are a streamlined version of [(internal) How to Create Docker Image from Local Container](https://tacc-main.atlassian.net/wiki/x/qRlv).</sup>

</details>

### Then, In Client Repo Clone

Use the CMS container image.

#### [TUP-UI]

> **Note**
> If another CMS container is running, shut it down.

8. Open `apps/tup-cms/Dockerfile` for editing.
9. Change `FROM taccwma/core-cms:...` to `FROM __LOCAL_TAG_NAME__`.\
    <sub>Or the tag name of any other image you want to test.</sub>
10. `docker-compose -f apps/tup-cms/docker-compose.dev.yml build --no-cache`
11. `npx nx serve tup-cms`
12. Verify your change is present.

#### [Core-CMS-Custom]

Undocumented.

#### a Different Client of [Core-CMS]

Refer to client repo documentation.
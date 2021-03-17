> **Draft**: These instructions are a bare-bones unpolished set of steps that point to some available resources.

# Via Local CMS Docker Image on Local Standalone CMS

0. Stop (i.e. bring `down`) the docker containers.
1. Have an existing [Core-CMS](https://github.com/TACC/Core-CMS/blob/main/README.md).
2. Checkout relevant branch.
3. Run command `npm run build`.
4. Start (i.e. bring `up`) the docker containers.

# Via Remote CMS Docker Image on Local Standalone CMS

> These steps have not been thoroughly verified.

0. Have an existing [Core-CMS](https://github.com/TACC/Core-CMS).
1. (If docker containers are running) Stop (i.e. bring `down`) the dockers.
2. Checkout relevant branch.
3. Delete `/static` directory.
4. In the relevant `docker-compose` config file, update the `services`:`cms`:`image` value to a provided docker image tag.
5. Start (i.e. re-`build` and bring `up`) the docker containers.

# Via Remote CMS Docker Image on Local Portal (with CMS)

> These steps have not been thoroughly verified.

0. Have an existing [Core-Portal](https://github.com/TACC/Core-Portal).
1. (If docker containers are running) Stop (i.e. bring `down`) the dockers.
2. Checkout relevant branch.
3. Delete `/server/cms/static` directory.
4. In the relevant `docker-compose` config file, update the `services`:`cms`:`image` value to a provided docker image tag.
5. Start (i.e. re-`build` and bring `up`) the docker containers.
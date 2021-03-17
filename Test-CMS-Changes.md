> **Draft**: These instructions are a bare-bones unpolished set of steps that point to some available resources.

# Via Local CMS Docker Image

0. Stop (i.e. bring `down`) the dockers.
1. Have an existing [Core-CMS](https://github.com/TACC/Core-CMS/blob/main/README.md).
2. Checkout relevant branch.
3. Delete `/static` directory.
4. Start (i.e. `up`) the dockers.

# Via Remote CMS Docker Image

0. Stop (i.e. bring `down`) the dockers.
1. Have an existing [Core-CMS](https://github.com/TACC/Core-CMS/blob/main/README.md).
2. Update the relevant `docker-compose` config file `services`:`cms`:`image` value to point to a provided image tag.
3. Delete `/static` directory.
4. Start (i.e. bring `up`) the dockers.
> **Draft**: These instructions are a bare-bones unpolished set of steps that point to some available resources.

# Via Local CMS Docker Image on Local Machine

0. Stop (i.e. bring `down`) the dockers.
1. Have an existing [Core-CMS](https://github.com/TACC/Core-CMS/blob/main/README.md).
2. Checkout relevant branch.
3. Run command `npm run build`.
4. Start (i.e. `up`) the dockers.

# Via Remote CMS Docker Image on Local Machine

> These steps have not been thoroughly verified.

0. Stop (i.e. bring `down`) the dockers.
1. Have an existing [Core-CMS](https://github.com/TACC/Core-CMS/blob/main/README.md).
2. Checkout relevant branch.
3. Delete `/static` directory.
4. Start (i.e. `up`) the dockers.
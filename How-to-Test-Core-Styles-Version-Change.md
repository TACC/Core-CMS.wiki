## Steps

1. See how many stylesheets are built on `main` branch:
    1. `git checkout main`
    1. `npm ci`
    1. `npm run build --project=frontera-cms`
    1. `find taccsite_cms/static/site_cms/css/build -type f | wc -l`
1. Clear CSS build output:
    1. `rm -rf taccsite_cms/static/site_cms/css/build`
    1. `git restore taccsite_cms/static/site_cms/css/build/README.md` — ℹ️  this file is committed
3. See how many stylesheets are built on __this__ branch:
    1. `git checkout task/tup-271-move-core-styles-to-monorepo`
    1. `npm ci`
    1. `npm run build --project=frontera-cms` — ❗️ verify **no error** occurs
    1. `find taccsite_cms/static/site_cms/css/build -type f | wc -l`
4. Verify same number of files is output as before this PR.
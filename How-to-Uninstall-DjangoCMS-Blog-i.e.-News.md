<details><summary>Legend</summary>

1. Step to perform:

    __`input`__

    ```shell
    output
    ```

    > ☑ Note

</details>

## Steps

> ☑ The `djangocms-blog` _package_ and all its dependencies are installed in Core CMS by default.⁰

0. Confirm `djangocms_blog` _app_ is installed and active.

    1. Open CMS Pages admin UI. Blog/News page has 🧩. icon?﹡
    2. Open Blog/News page while logged in. Admin toolbar has "Blog" link?
    3. Open CMS Administation UI. Section "DJANGO CMS BLOG" exists?

    <br />

    > ﹡ In same column where Home page has 🏠. icon.

1. (Optional) Confirm "apphooks" are in place:

    __`python3 manage.py cms list apphooks`__

    ```shell
    BlogApp[instance: ...] (draft/published)
    ```

2. Uninstall relevant "apphooks":

    __`python3 manage.py cms uninstall apphooks BlogApp --noinput`__

    ```shell
    2 'BlogApp' apphooks uninstalled
    ```

    > ⚠ If settings has `BLOG_AUTO_SETUP = True`, then do __not__ `… list apphooks` again or else "apphooks" will be recreated.

3. (Optional) Confirm "apphooks" are missing.

    __`python3 manage.py cms uninstall apphooks BlogApp --noinput`__

    ```shell
    no 'BlogApp' apphooks found
    ```

    0. Restart server.²
    1. Open CMS Pages admin UI. Blog/News page has __no__ 🧩. icon.﹡
    2. Open Blog/News page while logged in. Admin toolbar has __no__ "Blog" link.

    <br />

    > ﹡ In same column where Home page has 🏠. icon.

4. Reverse migrations for `djangocms_blog` _app_.¹

    __`python3 manage.py migrate djangocms_blog zero`__

    ```shell
    Operations to perform:
      Unapply all migrations: djangocms_blog
    Running migrations:
      Rendering model states... DONE
      ...
      Unapplying djangocms_blog.0003_auto_20141201_2252... OK
      Unapplying djangocms_blog.0002_post_sites... OK
      Unapplying djangocms_blog.0001_initial... OK
    ```

5. Delete the Blog/News page.

   > ⚠ If you skip this step, _then **re-install** blog_, you **might** have an error about a missing `BlogConfig`.

6. Remove "NEWS / BLOG" settings. (Restart server.)﹡

    > ﹡ Just editting a `settings_custom.py` __might__ be adequate to restart server.²

    > ⚠ If settings has `BLOG_AUTO_SETUP = True`, then do __not__ do anything to restart server or else "apphooks" will be recreated.

7. Confirm `djangocms_blog` _app_ is __not__ installed __nor__ active.

    1. Open CMS Pages admin UI. Blog/News page has __no__ 🧩. icon.﹡
    2. Open Blog/News page while logged in. Admin toolbar has __no__ "Blog" link.
    3. Open CMS Administation UI. Section "DJANGO CMS BLOG" __absent__.

---

⁰ After [FP-1487], the _package_ `djangocms_blog` might __not__ be installed by default.

¹ Reverse migrations __before__ removing `djangocms_blog` from `INSTALLED_APPS` (which should happen as a result of removing "NEWS / BLOG" settings) or else migrations can not be reversed (because `djangocms_blog` will not exist in the project to provide the migrations to be reversed).

² Remote servers deployed with a build system can be restarted by re-deploying. Remote servers deployed manually can be restarted by commands specific to the machine. Local servers can be restarted by making noop change to `settings.py` (ex: save file in editor or `touch taccsite_cms/settings.py`).

[FP-1487]: https://jira.tacc.utexas.edu/browse/FP-1487

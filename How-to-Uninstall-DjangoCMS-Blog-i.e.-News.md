## Steps

<details><summary>Legend</summary>

1. Step to perform:

    __`input`__

    ```shell
    output
    ```

    > ☑ Note

</details>

### Steps

0. (Optional) Confirm "app" is installed and active.

    1. Open CMS Pages admin UI. News page has 🧩. icon?﹡
    2. Open News page while logged in. Admin toolbar has "Blog" link?
    3. Open CMS Administation UI. Section "DJANGO CMS BLOG" exists?

    <br />

    > ﹡ In same column where Home page has 🏠. icon.

1. Confirm "apphooks" are installed:

    __`python3 manage.py cms list apphooks`__

    ```shell
    BlogApp[instance: Blog] (draft/published)
    ```

2. Uninstall relevant "apphooks":

    __`manage.py cms uninstall apphooks BlogApp --noinput`__

    ```shell
    2 'BlogApp' apphooks uninstalled
    ```

    > ⚠ If settings has `BLOG_AUTO_SETUP = True`, then do __not__ `… list apphooks` again or else "apphooks" will be recreated.

3. (Optional) Confirm "apphooks" are missing.

    __`manage.py cms uninstall apphooks BlogApp --noinput`__

    ```shell
    no 'BlogApp' apphooks found
    ```

    1. Open CMS Pages admin UI. News page has __no__ 🧩. icon.﹡
    2. Open News page while logged in. Admin toolbar has __no__ "Blog" link.

    <br />

    > ﹡ In same column where Home page has 🏠. icon.

4. Reverse migrations for `djangocms_blog`.¹

    __`manage.py cms uninstall apphooks BlogApp --noinput`__

    ```shell
    no 'BlogApp' apphooks found
    ```

5. Remove "NEWS / BLOG" settings. (Restart server.)﹡

    3. Open CMS Administation UI. Section "DJANGO CMS BLOG" absent.

    <br />

    > ﹡ Just editting a `settings_custom.py` __might__ be adequate to restart server.²

    > ⚠ If settings has `BLOG_AUTO_SETUP = True`, then do __not__ do anything to restart server or else "apphooks" will be recreated.

---

¹ Reverse migrations __before__ removing `djangocms_blog` from `INSTALLED_APPS` (which should happen as a result of removing "NEWS / BLOG" settings) or else migrations can ot be reversed (because `djangocms_blog` will not exist in the project to provide the migrations to be reversed).

² Remote servers deployed with a build system can be restarted by re-deploying. Remote servers deployed manually can be restarted by commands specific to the machine. Local servers can be restarted by making noop change to `settings.py` (ex: save file in editor or `touch taccsite_cms/settings.py`).

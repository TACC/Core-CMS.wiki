<details><summary>Legend</summary>

1. Step to perform:

    __`input`__

    ```shell
    output
    ```

    > ℹ️ Note

</details>

## Steps

> ℹ️ The `djangocms-blog` _package_ and all its dependencies are installed in Core CMS by default.⁰

0. Confirm _app_ is __not__ installed __nor__ active.

    1. Open CMS Administation UI. Section "DJANGO CMS BLOG" __absent__.
    2. (if Blog/News page present) Open Blog/News page while logged in. Admin toolbar has __no__ "Blog" link.
    3. (if Blog/News page present) Open CMS Pages admin UI. Blog/News page has __no__ 🧩. icon.﹡

    <br />

    > ﹡ In same column where Home page has 🏠. icon.

1. Add ["NEWS / BLOG" settings](https://github.com/TACC/Core-CMS/blob/main/taccsite_cms/settings_custom.example.py#L81-L83)﹡. (Restart server.)†

    > ﹡ Settings may have moved since reference commit.\
    > † Just editing a `settings_custom.py` __might__ be adequate to restart server.²

2. Add [taggit entry](https://github.com/TACC/Core-CMS/blob/main/taccsite_cms/settings_custom.example.py#L100-L103)﹡ to URLs config. (Restart server.)†

    > ﹡ URLs config example may have moved since reference commit.\
    > † Just editing a `settings_custom.py` __might__ be adequate to restart server.²

3. Confirm `djangocms_blog` _app_ is installed.

    1. Open CMS Administation UI. Section "DJANGO CMS BLOG" exists?

    Also, if any CMS page is opened, there is a `djangocms_blog...` error.

4. (In CMS container) Migrate `djangocms_blog` _app_.¹

    __`python3 manage.py migrate`__

    ```shell
    Operations to perform:
      Apply all migrations: djangocms_blog
    Running migrations:
      Applying djangocms_blog.0001_initial... OK
      Applying djangocms_blog.0002_post_sites... OK
      Applying djangocms_blog.0003_auto_20141201_2252...
      ...
    ```

    > ℹ️ If settings has `BLOG_AUTO_SETUP = True`, then skip to step 8.

5. Add Blog config i.e. "apphook" config.

    1. Open CMS Administation UI.
    2. In section "DJANGO CMS BLOG", add a Blog config.
    3. Talk a CMS admin aware of the client needs³ to set the following values:
        - INSTANCE NAME: Uncertain. Set to the same value as "APPLICATION TITLE". (default: "Blog", suggested: ? )
        - APPLICATION TITLE: Title of the `BlogConfig` instance created by Auto setup. (default: "Blog", suggested: "News")
        - OBJECT NAME: The CMS name for a Blog item. (default: "Article")
    4. (Optional) Ask a CMS admin aware of the client needs³ for remaining values.

6. Add Blog instance i.e. "apphook" to a Page.

    1. Open CMS Administation UI.
    2. In section "DJANGO CMS", add a Page.
    3. Talk a CMS admin aware of the client needs³ to set the following values:
        - TITLE
        - SLUG
    4. Save the page.
    5. Edit the Page's Advanced Settings.
    6. Set the following values:
        - ATTACHED MENU: "Blog menu"
        - APPLICATION: "Blog"
        - APPLICATION CONFIGURATIONS: (appears only after choosing APPLICATION)
          _(Check whether auto-set value is accurate.)_
    7. Publish page.*
    8. Restart server.*

    <br />

    > ﹡ Page must be published before server restart. Otherwise, new page will not render blog content.

7. (Optional) Confirm Blog is configured i.e. "apphooks" are in place:

    __`python3 manage.py cms list apphooks`__

    ```shell
    BlogApp[instance: ...] (draft/published)
    ```

8. Confirm `djangocms_blog` _app_ is installed and active.

    1. Open CMS Pages admin UI. Blog/News page has 🧩. icon?﹡
    2. Open Blog/News page while logged in. Admin toolbar has "Blog" link?
    3. Open CMS Administration UI. Section "DJANGO CMS BLOG" exists?

    <br />

    > ﹡ In same column where Home page has 🏠. icon.

9. Confirm new Blog instance is working.

    1. Add and publish an article. Article shows up on new page?
    2. Open new page while logged in. Page shows "No articles found"?

    <br />

    > ℹ️ If article is not published, it will not show.


---

⁰ After [FP-1487](https://jira.tacc.utexas.edu/browse/FP-1487), the _package_ `djangocms_blog` might __not__ be installed by default.

¹ Migrate __after__ adding `djangocms_blog` to `INSTALLED_APPS` (which should happen as a result of adding "NEWS / BLOG" settings) or else migrations can not occur (because `djangocms_blog` will not exist in the project to provide the migrations).

² See [How to Restart the CMS Server](https://github.com/TACC/Core-CMS/wiki/How-to-Restart-the-CMS-Server).

³ A CMS admin on the CMD staff usually serves this role. Or maybe you serve this role.

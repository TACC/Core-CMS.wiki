## Steps

1. <details><summary>(Optional) Check whether blog is already installed.</summary>

    1. Open CMS Admin UI. Is section "DJANGO CMS BLOG" present?
    2. If so, a blog is already installed and active.
    3. Proceed to next step to check whether blog is configured.

    </details>

2. <details><summary>(Optional) Check whether blog is already configured.</summary>

    1. Open Blog/News page while logged in. Does admin toolbar have "Blog" link?
    2. If so, open CMS Pages in the Admin UI. Does Blog/News page have a 🧩.﹡
    3. If so, a blog is already configured.
    4. If not, proceed to next step to configure the blog.

    <br />

    > ﹡ In same column where Home page has 🏠. icon.

    </details>

3. Add [`DJANGOCMS_BLOG` settings](https://github.com/TACC/Core-CMS/blob/v4.39.2/taccsite_cms/settings/settings_custom.example.py#L101-L110) to project's CMS `settings_custom.py`.

4. Add [`DJANGOCMS_BLOG` URL suite](https://github.com/TACC/Core-CMS/blob/v4.39.2/taccsite_cms/urls_custom.example.py#L8-L9) to project's CMS `url_custom.py`.

5. Add [`DJANGOCMS_BLOG` app suite](https://github.com/TACC/Core-CMS/blob/v4.39.2/taccsite_cms/custom_app_settings.example.py#L6-L11) to project's CMS `custom_app_settings.py`.

6. Restart server (if not already restarted automatically after having edited `settings_custom.py`).²

7. <details><summary>Run migrations for the <code>djangocms_blog</code> app.¹</summary>

    `docker exec -it core_cms sh -c "python manage.py migrate"`

    ```shell
    Operations to perform:
      Apply all migrations: djangocms_blog
    Running migrations:
      Applying djangocms_blog.0001_initial... OK
      Applying djangocms_blog.0002_post_sites... OK
      Applying djangocms_blog.0003_auto_20141201_2252...
      ...
    ```

    </details>

8. <details><summary>Confirm <code>djangocms_blog</code> app is now installed.</summary>

    1. Open CMS Administation UI. Section "DJANGO CMS BLOG" exists?

    Also, if any CMS page is opened, there is a `djangocms_blog...` error.

    </details>

9. If `settings_local.py` has `BLOG_AUTO_SETUP = True`, then skip to step 12.

10. <details><summary>Add Blog config i.e. "apphook" config.</summary>

    1. Open CMS Administation UI.
    2. In section "DJANGO CMS BLOG", add a Blog config.
    3. Talk a CMS admin aware of the client needs³ to set the following values:
        - INSTANCE NAME: Uncertain. Set to the same value as "APPLICATION TITLE". (default: "Blog", suggested: ? )
        - APPLICATION TITLE: Title of the `BlogConfig` instance created by Auto setup. (default: "Blog", suggested: "News")
        - OBJECT NAME: The CMS name for a Blog item. (default: "Article")
    4. (Optional) Ask a CMS admin aware of the client needs³ for remaining values.

    </details>

11. <details><summary>Add Blog instance i.e. "apphook" to a Page.</summary>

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

    </details>

12. <details><summary>(Optional) Confirm Blog is configured i.e. "apphooks" are in place.</summary>

    __`python3 manage.py cms list apphooks`__

    ```shell
    BlogApp[instance: ...] (draft/published)
    ```

    </details>

13. <details><summary>Confirm <code>djangocms_blog</code> app is now installed and active.</summary>

    1. Open CMS Pages admin UI. Blog/News page has 🧩. icon?﹡
    2. Open Blog/News page while logged in. Admin toolbar has "Blog" link?
    3. Open CMS Administration UI. Section "DJANGO CMS BLOG" exists?

    <br />

    > ﹡ In same column where Home page has 🏠. icon.

    </details>

14. <details><summary>Confirm new Blog instance is working.</summary>

    1. Add and publish an article. Article shows up on new page?
    2. Open new page while logged in. Page shows "No articles found"?

    <br />

    > ℹ️ If article is not published, it will not show.

    </details>

---

⁰ After [FP-1487](https://jira.tacc.utexas.edu/browse/FP-1487), the _package_ `djangocms_blog` might __not__ be installed by default.

¹ Migrate __after__ adding `djangocms_blog` to `INSTALLED_APPS` (which should happen as a result of adding "NEWS / BLOG" settings) or else migrations can not occur (because `djangocms_blog` will not exist in the project to provide the migrations).

² See [How to Restart the CMS Server](https://github.com/TACC/Core-CMS/wiki/How-to-Restart-the-CMS-Server).

³ A CMS admin on the CMD staff usually serves this role. Or maybe you serve this role.

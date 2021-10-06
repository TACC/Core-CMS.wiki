This page describes how to use a DjangoCMS plugin originally created for https://github.com/TACC/Core-CMS.

---

# Basic Steps

> ℹ &thinsp; A "\_\_PLUGIN_APP_NAME\_\_" and a `__PLUGIN_REPO_NAME__` should be provided by or determined from the plugin repo.

1. Add a reference to \_\_PLUGIN_APP_NAME\_\_ in your Django project's dependency list e.g., `requirements.txt`, `pyproject.toml`.

    <details><summary>(use appropriate commit as needed)</summary>

    ```
    ... -e https://github.com/TACC/Core-CMS-Plugin-__PLUGIN_REPO_NAME__.git@870ad79#egg=__PLUGIN_APP_NAME__
    ```
  
    </details>

2. Add `__PLUGIN_APP_NAME__` to your `INSTALLED_APPS` setting:

    ```
    INSTALLED_APPS = [
        ...
        '__PLUGIN_APP_NAME__',
    ]
    ```

3. Run `python manage.py migrate __PLUGIN_APP_NAME__` to create the \_\_PLUGIN_APP_NAME\_\_ models.

4. Visit [http://\_\_YOUR_APP_URL\_\_/](http://127.0.0.1:8000/ "The URL for your environment may be different than this.") and test the plugin. 

# More Steps

Some plugins may require one or more extra steps, which should be called out in their repository Readme file.

<details><summary>Examples</summary>

- Add a URLconf in your Django project's `urls.py` like this:

    ```
        url(r'^sysmon/', include('sysmon.urls')),
    ```

- Add a property and value to your Django project's settings:

    ```
    PLUGIN_NAME_URL = 'specific_value'
    ```

</details>
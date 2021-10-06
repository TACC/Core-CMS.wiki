This page describes how to use a DjangoCMS plugin originally created for https://github.com/TACC/Core-CMS.

> ℹ &thinsp; The `__PLUGIN_APP_NAME__` and `__PLUGIN_REPO_NAME__` come from the plugin repository.

# Basic Steps

1. Add a reference to the plugin in your Django project's dependency list e.g., `requirements.txt`, `pyproject.toml`.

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

3. Run `python manage.py migrate __PLUGIN_APP_NAME__` to create the plugin models.

# More Steps

Some plugins may require one or more extra steps, which should be called out in their repository Readme file.

<details><summary>4. (Examples)</summary>

- Add a URLconf in your Django project's `urls.py` like this:

    ```
        url(r'^sysmon/', include('\_\_PLUGIN_APP_NAME\_\_.urls')),
    ```

- Add a specific property and value to your Django project's settings:

    ```
    __PLUGIN_NAME_SOME_PROP__ = 'specific_value'
    ```

</details>

# Final Step

5. Visit [http://\_\_YOUR_APP_URL_HOST\_\_/](http://127.0.0.1:8000/ "The URL for your environment may be different than this.") and test the plugin.

The plugin repository Readme file should describe how to test or use the plugin.
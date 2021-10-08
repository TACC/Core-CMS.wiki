This page describes how to develop a DjangoCMS plugin for https://github.com/TACC/Core-CMS.

> ℹ &thinsp; The `__PLUGIN_APP_NAME__` and `__PLUGIN_REPO_NAME__` come from the plugin repository.

# Steps

1. Update `setup.py`.

    1. Update placeholder values and values inaccurate to your plugin, such as:

        - `name`
        - `description`
        - `url`
        - `author`
        - `author_email`

    2. Add any relevant `classifiers`. See https://pypi.org/classifiers/.

2. …
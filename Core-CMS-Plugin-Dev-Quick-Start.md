This page describes how to develop a DjangoCMS plugin for https://github.com/TACC/Core-CMS.

# Steps

## 1. Update `setup.py` `setup()` Arguments

1. Update placeholder values and values inaccurate to your plugin, such as:

    - `name`
    - `description`
    - `url`
    - `author`
    - `author_email`

2. Add any relevant `classifiers`. For options, https://pypi.org/classifiers/.

## 2. Update `requirements.txt` Dependency Versions

- You may reference [TACC/Core-CMS:`requirements.txt`](https://github.com/TACC/Core-CMS/blob/main/requirements.txt) to set versions for common dependencies.
- You may update version of taccsite-cms dependency to match https://github.com/TACC/Core-CMS.
    <details>

    This may come from https://github.com/TACC/Core-CMS/releases (minus the `v`) until a proper Python-based version exists.

    </details>

## 3. Update `MANIFEST.in` Dependency Versions

- Change `__PLUGIN_DIR_NAME__` to the name of the directory that has your plugin's files.
- Remove/Add entries to accurately define what parts of your plugin need to be in the distribution. For help, see [Python's guide](https://packaging.python.org/guides/using-manifest-in/).
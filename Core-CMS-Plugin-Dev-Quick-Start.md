This page describes how to develop a DjangoCMS plugin for https://github.com/TACC/Core-CMS.

# Steps

## 1. Rename the `__PLUGIN_DIR__` Directory

The name should match the `name` value in `setup.py`'s `setup()`.

## 2. Update `setup.py`'s `setup()` Arguments

1. Update placeholder values and values inaccurate to your plugin, such as:

    - `name`
    - `description`
    - `url`
    - `author`
    - `author_email`

2. Add any relevant `classifiers`. For options, https://pypi.org/classifiers/.
    - The `License :: OSI Approved :: …` must match the `LICENSE` used. For help, see #5.

## 3. Update `requirements.txt` Dependency Versions

- You may reference [TACC/Core-CMS:`requirements.txt`](https://github.com/TACC/Core-CMS/blob/main/requirements.txt) to set versions for common dependencies.
- You may update version of taccsite-cms dependency to match https://github.com/TACC/Core-CMS.
    <details>

    This may come from https://github.com/TACC/Core-CMS/releases (minus the `v`) until a proper Python-based version exists.

    </details>

## 4. Update `MANIFEST.in` Dependency Versions

- Change `__PLUGIN_DIR__` to the name of the directory that has your plugin's files.
- Remove/Add entries to accurately define what parts of your plugin need to be in the distribution. For help, see [Python's guide](https://packaging.python.org/guides/using-manifest-in/).

## 5. Confirm the `LICENSE` Used & the Copyright

After more research, this step should be updated or removed.

<details><summary>Resources</summary>

- https://guides.lib.utexas.edu/copyright/implementpolicy
- https://research.utexas.edu/otc/for-inventors/software-open-source-copyright-licensing/
- https://www.utsystem.edu/offices/general-counsel/intellectual-property
- https://www.utsystem.edu/documents/docs/general-counsel-documents/2010/software-standard-agreements

</details>

## 6. Develop & Document Your Plugin

Remember to update the `README.md` (after "Quick Start" → "Next") with any steps specific to your plugin.
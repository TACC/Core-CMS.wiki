## Steps

1. Create a file `taccsite_cms/settings_local.py` (if you do not already have one).
2. In that file, add what you want from these options (and more, see docs).

    _Refer to [Django Cache Docs](https://docs.djangoproject.com/en/2.2/topics/cache/#dummy-caching-for-development) for [our version (find `Django`)](https://github.com/TACC/Core-CMS/blob/main/requirements.txt)._
    ```
    CACHES = {
        'default': {
            'BACKEND': 'django.core.cache.backends.dummy.DummyCache',
        }
    }
    ```
    _Refer to [Django-CMS Configuration Docs](https://docs.django-cms.org/en/latest/reference/configuration.html#cms-page-cache) for [our version (find `django-cms`)](https://github.com/TACC/Core-CMS/blob/main/requirements.txt)._
    ```
    CMS_PAGE_CACHE = False
    CMS_PLACEHOLDER_CACHE = False
    CMS_PLUGIN_CACHE = False
    ```
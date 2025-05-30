After a user logs in via Portal, they cannot immediately login to CMS. Their user must be given "Staff status".

### Steps

#### via Django CMS Admin (as another admin)

0. Login.
1. Visit Django CMS admin.
2. Find and edit the user to become staff.
3. Check the "Staff status" checkbox.
4. Save.

#### via Console (as an authorized developer)

0. Completely shut down all of your containers and restart them.

1. Login to docker shell:

    ```
    docker exec -it core_portal_cms /bin/bash
    ```

2. Enter python shell:
    ```
    python manage.py shell
    ```

3. Find & Update your user:
    ```
    from django.contrib.auth import get_user_model
    my_user = get_user_model().objects.get(username="my_username")
    # Set your local user to be "staff" or "superuser"
    my_user.is_staff = True
    my_user.is_superuser = True
    my_user.save()
    ```

4. (If needed) Inspect `SetupEvent`s to view logs
    ```
    from portal.apps.onboarding.models import SetupEvent
    # Get your user model (change "my_username" to your username)
    # Inspect your user setup events, if things go wrong and we need additional debugging data
    events = SetupEvent.objects.all().filter(user=my_user)
    print(events)
    ```

### Related

- [TACC/Core-Portal: How to Set Your User as Staff or Superuser](https://github.com/TACC/Core-Portal/wiki/How-to-Set-Your-User-as-Staff-or-Superuser)
- [DesignSafe-CI/portal: How to Set Your User as Staff or Superuser](https://github.com/DesignSafe-CI/portal/wiki/How-to-Set-Your-User-as-Staff-or-Superuser)
- [Confluence: CMS Setup & Configuration](https://confluence.tacc.utexas.edu/pages/viewpage.action?pageId=61833231)
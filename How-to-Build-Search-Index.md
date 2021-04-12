Site search requires an index of content available to search.

### Steps

#### CMS

0. Completely shut down all of your containers and restart them.

1. Login to docker shell:

    ```
    docker exec -it core_portal_cms /bin/bash
    ```

2. Index all searchable content:
    ```
    python manage.py rebuild_index
    ```

#### Portal

See [Core-Portal/wiki: How to Build Search Index](https://github.com/TACC/Core-Portal/wiki/How-to-Build-Search-Index).

### Reference

- Source: [instructions in Slack](https://tacc-team.slack.com/archives/GQW4Q8HLG/p1612287062066000) and [clarification in Slack](https://tacc-team.slack.com/archives/GQW4Q8HLG/p1612307516087200?thread_ts=1612293964.074900&cid=GQW4Q8HLG)
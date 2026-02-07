# Ressources and Links
## [www.wizmo.co.uk](https://www.wizmo.co.uk/blog/blog.htm?url=migrating_ha_sqlite_to_timescaledb.md)
This guide describes how to migrate only long-term statistics but discanrds short-term history to start fresh. It details a specific workflow using DB Browser for SQLite to manually strip the database before import and provides the manual SQL commands required to fix sequence ID errors that often cause issues after using pgloader.

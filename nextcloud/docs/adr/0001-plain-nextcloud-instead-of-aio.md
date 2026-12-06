# Plain Nextcloud instead of Nextcloud AIO

Nextcloud is a file drive only: no Office, Talk, or other extras. We run the official `nextcloud` image with PostgreSQL and Redis, and Ansible manages all of it. We rejected Nextcloud AIO, because its mastercontainer keeps most of its configuration, updates, and backups in its own web UI, outside of Ansible. The main advantage of AIO is the easy setup of the extras, which we do not use.

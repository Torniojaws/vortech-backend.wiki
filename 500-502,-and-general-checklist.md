If you start to get 500/502 from it, go through these first:

1. The first thing to check is the uWSGI log: `/srv/vortech-backend/uwsgi.log` and check for errors
1. Make sure the file `html/settings/secret.cfg` exists and has correct values (defined in Ansible vault)
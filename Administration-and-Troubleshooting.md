The environment variable `$GITHUB_SUPER_ADMINS` contains comma-separated github user handles who can administer the triagit installation.

Ensure you are logged in as an admin. The links will appear in the navigation bar as well.

### Admin Panel

Visit `https://<triagit-url>/admin`.

This uses the excellent [ActiveAdmin](https://github.com/activeadmin/activeadmin) library.

![Repos](https://github.com/triagit/triagit/blob/master/docs/screenshots/repos.jpg)

![Events](https://github.com/triagit/triagit/blob/master/docs/screenshots/events.jpg)

### Redis Jobs

Visit `https://<triagit-url>/admin/jobs`.

This uses the excellent [resque](https://github.com/resque/resque) and [resque-web](https://github.com/resque/resque-web) libraries.

![Jobs](https://github.com/triagit/triagit/blob/master/docs/screenshots/jobs.jpg)

### Health

Visit `https://<triagit-url>/health`. This ensures that application is configured correctly and connection to GitHub/Redis/Postgres is intact.
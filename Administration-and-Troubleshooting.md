The environment variable `$GITHUB_SUPER_ADMINS` contains comma-separated github user handles who can administer the triagit installation.

### Admin Panel

Visit `https://<triagit-url>/admin` (ensure you're logged in as one of `$GITHUB_SUPER_ADMINS`).

This uses the excellent [ActiveAdmin](https://github.com/activeadmin/activeadmin) library.

### Redis Jobs

Visit `https://<triagit-url>/admin/jobs` (ensure you're logged in as one of `$GITHUB_SUPER_ADMINS`).

This uses the excellent [resque](https://github.com/resque/resque) and [resque-web](https://github.com/resque/resque-web) libraries.

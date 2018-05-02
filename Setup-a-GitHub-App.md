Triagit works as a custom GitHub app. Follow the [official GitHub guide](https://developer.github.com/apps/building-github-apps/creating-a-github-app/) to create a GitHub app, and use the following configuration.

* `User authorization callback URL`: Enter the URL as `https://<your-triagit-deployment-url>/auth/github/callback`. If you have not deployed triagit yet, don't worry, just enter some URL here. You can come back and edit this after you have deployed triagit

* `Webhook URL`: `https://<your-triagit-deployment-url>/github/webhook`

* `Webhook secret`: Give any random secret value here. The same has to be used when deploying triagit as well.

* `Permissions`:
  * `Read-write` for `Issues`, `Pull requests`, `Commit statuses`, `Repository projects`
  * `Read-only` for everything else
  * **Remember:** Triagit is deployed by you. So these permissions are safe and stay within your control. The above are recommended ones, but feel free to grant more/less as you see fit.

* `Subscribe to events`:
  * Easy/Recommended: Check all

Rest of the options are up to you. You can make this as a private app or a public app, based on what you are planning to do.

Proceed to: [[Deploying Triagit]]
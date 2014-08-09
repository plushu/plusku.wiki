These are the Plushu plugins that make up the App Ecosystem implemented by Plusku.

See [[Additional Plugins]] for plugins you can install to add extra functionality.

See [[Alternative Core Plugins]] for plugins that can be used to supplement or replace these plugins.

## Dependency / Integration plugins

- [docker](https://github.com/plushu/plushu-docker)
  - Provides Plushu integration with Docker.
- [nginx](https://github.com/plushu/plushu-nginx)
  - Provides Plushu integration with Nginx.
- [git-hooking](https://github.com/plushu/plushu-git-hooking)
  - Implements git-shell commands for git repositories, setting them up so they will call out to hooks for other plugins.

## Core App Ecosystem plugins

App ecosystem plugins that deal with [[App Container]]s depend on [docker](https://github.com/plushu/plushu-docker).

- [config](https://github.com/plushu/plushu-config)
  - Provides configurable environment variables for apps.
- [git-receive-app](https://github.com/plushu/plushu-git-receive-app)
  - Calls the `build`, `release`, and `deploy` hooks when a plugin is received via Git.
  - Depends on [plushu/plushu-git-hooking](https://github.com/plushu/plushu-git-hooking)
- [buildstep](https://github.com/plushu/plushu-buildstep)
  - Builds an [[App Container]] by loading a tarfile into [progrium/buildstep](https://github.com/progrium/buildstep).
- [release-env](https://github.com/plushu/plushu-release-env)
  - Adds a sourceable file of environment variables to .profile.d in an [[App Container]].
- [start-web-deploy](https://github.com/plushu/plushu-start-web-deploy)
  - Runs a built [[App Container]] locally.
- [nginx-app-vhosts](https://github.com/plushu/plushu-nginx-app-vhosts)
  - Configures Nginx to provide virtual host interfaces for locally-running [[App Container]]s.
- [domains](https://github.com/plushu/plushu-domains)
  - Configures domains to make apps available on.
- [app-name-domain](https://github.com/plushu/plushu-app-name-domain)
  - Provides the default domain for an app based on its name.
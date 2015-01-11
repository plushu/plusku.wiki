The following is an in-depth guide to the implementation differences from Dokku in how Plushu plugins, such as those bundled by Plusku, handle parts of the app lifecycle.

See the [Plushu Differences from Dokku](https://github.com/plushu/plushu/wiki/Differences-from-Dokku/) page for differences in the ways other things are implemented between Plushu and Dokku.

## Docker behaviors

- Plushu app plugins run Docker containers in attached mode where possible (such as in `buildstep` and `release-env`), using cidfiles to track the container ID.
  - Dokku runs containers detached so their IDs will be returned via stdout, then waits/attaches to the container afterward.
- Plushu app plugins save image IDs to identify images.
  - Dokku saves images with "dokku/" + the name of the app.
- Plushu app plugins clean up images/containers as soon as possible.
  - Dokku creates several images and containers in the course of receiving an app, then "cleans up" by deleting all exited containers or unnamed images the next time a build starts.

## Git behaviors

- plushu-git-receive-app listens on the `update` hook, and only starts the app lifecycle for code pushed on the "master" branch. For any other branches, it accepts the push and does nothing else with it.
  - Dokku uses the pre-receive hook, and prints a "deploy did not complete" warning for *every* branch it receives that *isn't* master.
  - See [plushu/plushu-git-receive-app#1](https://github.com/plushu/plushu-git-receive-app/issues/1).
  - The plushu-git-receive-warn-no-master plugin adds a similar warning to Plushu. While it is not included as a part of plushu-plusku, it *is* included as part of plushu-dokku.

## File locations and contents

- Plushu app plugins keeps app info in an app directory under $PLUSHU_ROOT/apps.
  - Dokku keeps app info in files within the git directory for an app.
- plushu-config and plushu-release-env use a Docker/systemd/Foreman-compatible env list (named "config.env") for the configured environment.
  - Dokku uses a script with a series of "export" statements (named "ENV").

## Run structure

- Plushu app plugins specify the domains to virtual-host an app on via hook. The domain, or list of domains, can be read by running `plushu domains:all`. Plushu does not write these domains to a file beyond plushu-nginx-app-vhosts writing them in the app's nginx.conf.
  - Dokku, in its post-deploy configuration for an app, chooses a single domain, akin to the default name defined by plushu-app-name-domain, and writes this to `$DOKKU_ROOT/$APP/URL`. Running `dokku url $APP` will read the contents of this file.
  - Running `"$PLUSHU_ROOT/plugins/app-name-domain/hooks/apps-domains" "$app"` will give the default domain for an app, akin to what would be written to `$DOKKU_ROOT/$APP/URL` in Dokku. However, that would be extremely brittle, so you should never actually do it. (If you need a single domain for the app, that's a sign you're doing something wrong.)
- plushu-app-name-domain [only tries to use app names that are valid domains or subdomains as domains](https://github.com/plushu/plushu-domains/issues/3).
  - Dokku converts slashes in names to hyphens, and will then break when names contain any other invalid characters. (Plushu would likely fail if an app were to have a multi-level name, as [the apps dir is assumed to be flat](https://github.com/plushu/plushu-deploy-app-local-container/issues/7).) 
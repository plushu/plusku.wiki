Here are some core features of Plushu that improve on Dokku (beyond the architectural changes detailed on the Plushu wiki's [Differences from Dokku](https://github.com/plushu/plushu/wiki/Differences-from-Dokku) page):

- Plushu includes plugin management commands such as `plugins:install`.
- Plushu's `help` command opens the README for any given plugin - no more half-assed usage messages.

And here are some improvements that come with the Plusku base ecosystem:

## Interface

- Plusku often more closely matches the Heroku Toolbelt's command structure: see [[Plusku Rosetta Stone]].
- Plusku supports an `--app` option, that you can configure an alias to specify automatically for all commands, that allows you to omit the name of the app when running a command that would otherwise need it specified.

## Flow

- Plusku allows you to create an app and configure it before you first push and deploy it.
- Plusku doesn't accept Git pushes for apps that don't exist (although this mild misfeature can be re-added by installing the `git-receive-init` plugin).
- Plusku doesn't print a warning when pushing non-master branches. (Installing the `git-receive-warn-no-master` plugin will add a warning if a push includes *no* master branch updates).

## Building

- Plusku can be configured to make your app's Git directory included in its runtime image, if your code wants deep introspection on its own version history.
- Similar to plugin management, Plusku includes management commands for installing and replacing buildpacks, ie. `buildpacks:install`.

## Deployment

- Plusku runs Nginx inside a Docker container, rather than prying it into the host environment.
- Plusku comes with a `domains` plugin out of the box that lets you configure additional domains for an app.
- The plushu-nginx-app-vhosts plugin used by Plusku can handle several different SSL certificates for each app, and automatically matches them to domains the app is hosted on.
- App containers have their hostname set to their default domain name (where relevant) via the plushu-app-name-domain plugin. This is useful for services like New Relic that monitor a system based on its hostname (see [progrium/dokku#637](https://github.com/progrium/dokku/issues/637)).

## In progress

- Plusku will support addon containers for apps to provide services like datastores (Redis, RethinkDB, MongoDB, PostgreSQL, etc).
- Plusku will have a build step that doesn't have buildpacks built in.


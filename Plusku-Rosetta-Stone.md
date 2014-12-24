This is a quick reference sheet for analogous commands between Plusku, [Dokku][], and the Heroku Toolbelt.

[Dokku]: https://github.com/progrium/dokku

Note that this is **not** a series of find-and-replace rules. You should understand the differences in semantics before trying to translate from one to another.

## Environment

[pluchu]: https://github.com/plushu/pluchu

### heroku

Heroku toolbelt commands that deal with apps will read the app specified by the "heroku" Git remote in the current repo: You can use the `--app` or `-a` command-line option after the command to explicitly specify the app to operate on. (You can also use `--remote` to specify an alternate remote to pick the app from.)

Some commands (such as `fork` and `apps:destroy`) will prompt you to confirm, which can be skipped by specifying the app name with the `--confirm <app>` option.

### dokku

`dokku` commands are assumed to either be run as a logged-in user on the server, or on a client where `dokku` is some kind of alias for running `dokku` commands on the server. See [pluchu][] or the [Client](https://github.com/plushu/plushu/wiki/Client) page on the Plushu wiki.

Dokku does not support an `--app` option, so the app must be explicitly specified as a positional argument to each Dokku command that deals with apps.

The listed operations for managing plugins in Dokku are performed as root, with `/var/lib/dokku/plugins` as the working directory.

### plushu

`plushu` commands are written as they would be run by a client using the [pluchu][] script, which, like the Heroku toolbelt, specifies the app based on the remote specified ("plushu" by default).

If run on the server, or on a client with a simpler alias, the app needs to be explicitly specified for commands that interact with apps, either as the first argument (like the commands as used by Dokku), or with an `--app` option before the command.

Note that, with Plusku, the `--app` option only works *before* the command is specified, unlike Heroku. Also, Plusku does *not* come with `-a` as an alias for `--app`, although this can be added by installing the plushu-app-short-opt plugin.

## Commands

| heroku | dokku | plushu |
| --- | --- | --- |
| `heroku plugins:install <url>` | `git clone <url> <plugin> && dokku plugins-install` | `plushu plugins:install <url>` |
| `heroku plugins:uninstall <plugin>` | `rm -rf <plugin>` | `plushu plugins:uninstall <plugin>...` |
| `heroku plugins:update [<plugin>]` | `GIT_DIR=<plugin> git pull` | `plushu plugins:update [<plugin>...]` |
| `heroku domains` | `dokku url <app>` | `plushu domains:all` |
| `heroku config --shell ` | `dokku config --shell <app>` | `plushu config` |
| `heroku config` | `dokku config <app>` | `plushu config:pretty` |
| `heroku fork <destapp>` | *none* | `plushu apps:fork <destapp>` |
| `heroku apps:destroy` | `dokku delete <app>` | `plushu apps:destroy <app>` |
| `heroku apps:open` | `xdg-open http://$(dokku url <app>)` | <code>xdg-open $(plushu domains:link &#124; head -n 1)</code> |
| `heroku addons:list` | *none* | `plushu services` |
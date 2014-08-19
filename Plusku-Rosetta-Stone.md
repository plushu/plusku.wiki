This is a quick reference sheet for analogous commands between Plusku, [Dokku][], and the Heroku Toolbelt.

[Dokku]: https://github.com/progrium/dokku

Note that this is **not** a series of find-and-replace rules. You should understand the differences in semantics before trying to translate from one to another.

## Environment

`plushu` and `dokku` commands are based on an alias or script for sending commands to the server: see [pluchu][] or the [Client](https://github.com/plushu/plushu/wiki/Client) page on the Plushu wiki.

[pluchu]: https://github.com/plushu/plusku

`plushu` and `heroku` commands assume the app is being implicitly specified (both [pluchu][] and the Heroku toolbelt determine this based on the Git repository used by the remote). In both of these, you may use the `--app` command-line option to explicitly specify an app. Dokku does not support an `--app` option, so the app must be explicitly specified as a positional argument to each Dokku command that deals with apps.

Dokku commands dealing with plugins are performed as root with `/var/lib/dokku/plugins` as the working directory. 

## Commands

| heroku | dokku | plushu |
| --- | --- | --- |
| `heroku plugins:install <url>` | `git clone <url> <plugin> && dokku plugins-install` | `plushu plugins:install <url>` |
| `heroku plugins:uninstall <plugin>` | `rm -rf <plugin>` | `plushu plugins:uninstall <plugin>...` |
| `heroku plugins:update [<plugin>]` | `GIT_DIR=<plugin> git pull` | `plushu plugins:update [<plugin>...]` |
| `heroku domains` | `dokku url <app>` | `plushu domains:all` |
| `heroku config --shell ` | `dokku config --shell <app>` | `plushu config` |
| `heroku config` | `dokku config <app>` | `plushu config:pretty` |
| `heroku fork --confirm <srcapp> <destapp>` | *none* | `plushu apps:fork <srcapp> <destapp>` |
| `heroku apps:destroy --confirm <app>` | `dokku delete <app>` | `plushu apps:destroy <app>` |
| `heroku apps:open` | `xdg-open http://$(dokku url <app>)` | <code>xdg-open $(plushu domains:link &#124; head -n 1)</code> |
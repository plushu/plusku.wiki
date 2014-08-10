This is a quick reference sheet for analogous commands between Plusku, [Dokku][], and the Heroku Toolbelt.

[Dokku]: https://github.com/progrium/dokku

Note that this is **not** a series of find-and-replace rules. You should understand the differences in semantics before trying to translate from one to another.

Dokku commands dealing with plugins are performed as root with `/var/lib/dokku/plugins` as the working directory. `plushu` and `dokku` commands are based on an alias or script for sending commands to the server: see the [Client](https://github.com/plushu/plushu/wiki/Dokku-Rosetta-Stone) page on the Plushu wiki.

| heroku | dokku | plushu |
| --- | --- | --- |
| `heroku plugins:install <url>` | `git clone <url> <plugin> && dokku plugins-install` | `plushu plugins:install <url>` |
| `heroku plugins:uninstall <plugin>` | `rm -rf <plugin>` | `plushu plugins:uninstall <plugin>` |
| `heroku plugins:update [plugin]` | `GIT_DIR=<plugin> git pull` | `plushu plugins:update <plugin>` |
| `heroku domains -a <app>` | `dokku url <app>` | `plushu domains:all <app>` |
| `heroku config --shell -a <app>` | `dokku config --shell <app>` | `plushu config <app>` |
| `heroku config -a <app>` | `dokku config <app>` | `plushu config:pretty <app>` |
| `heroku fork -a <srcapp> --confirm <srcapp> <destapp>` | *none* | `plushu apps:fork <srcapp> <destapp>` |
| `heroku apps:destroy -a <app> --confirm <app>` | `dokku delete <app>` | `plushu apps:destroy <app>` |
| `heroku apps:open -a <app>` | `xdg-open $(dokku url <app>)` | <code>xdg-open $(plushu domains:link &lt;app&gt; &#124; head -n 1)</code> |
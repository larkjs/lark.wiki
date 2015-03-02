## Where is my config

See the main script file of your app. If you saw something like this ,

    var app = lark({ directory : 'my_configs' });

Then your config files lies under `app_dir/my_configs`.

_Note that in apps with some versions of lark, `directory` contains `app_dir` as well_

By default, the directory is `app_dir/config`

## How does it work

Briefly speaking, you'll get `app.config`(global) or `this.config`(in middlewares) when your app runs, and each attribute of `app.config` corresponds to a file in your config directory.

If content of `app_dir/config/whatever` is

    module.exports = {
        hello : "world",
        foo   : "bar",
    };

Then content of `app.config.whatever` should be

    {
        hello : "world",
        foo   : "bar"
    }

You can custom your own configs through this method. But remember, config directories are not supported yet.

## Lark configs

### env

_to be continued..._
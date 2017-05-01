## How to configure `contrail`:

### Note about TOML

`contrail` uses [TOML](https://github.com/toml-lang/toml) as its config file format. *Please be sure* that your file is syntactically correct, otherwise `contrail` will simply crash when you try to run it. Unfortunately, the code that crashes isn't part of this program, so we can't display a good error message when this happens.

### General structure

Look in the `example` folder for more examples of valid config files.

`contrail` expects its config file to look something like this:

```toml
[global]
# global options go here

    [modules]

        [modules.modulename1]
        # Options for modulename1

            [modules.modulename1.style]
            # Background, foreground, etc.

        [modules.modulename2]
# etc...
```

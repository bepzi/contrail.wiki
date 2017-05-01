## How to configure `contrail`:

### Note about TOML

`contrail` uses [TOML](https://github.com/toml-lang/toml) as its config file format. *Please be sure* that your file is syntactically correct, otherwise `contrail` will simply crash when you try to run it. Unfortunately, the code that crashes isn't part of this program, so we can't display a good error message when this happens.

### General structure

Look in the `example` folder for more examples of valid config files.

`contrail` expects the config file to look something like this:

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

In general, `[modules.modulename]` refers to settings that change the way the module behaves, and `[modules.modulename.style]` changes the way the module looks when it is printed.

Every module accepts an `output` parameter that overrides the original output. For example, if you wanted to make the "prompt" module output "µ" instead of the default "$", you would do:

```toml
# rest of config
[modules.prompt]
output = "µ"
```

**A word of caution:** Since this text gets directly assigned to the `PS1` variable (in BASH), it's possible to execute arbitrary shell commands via this option. Don't do anything stupid like `output = "rm -rf $HOME"`.

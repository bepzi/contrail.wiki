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

### Global options

Currently there is only one global option: `modules`, which takes an array of strings representing the names of the modules you want to display in your prompt. By default this is `["cwd", "git", "prompt"]`, but if you wanted to have (for example) the exit code of the last executed command, the current working directory, and the prompt *only*, you could do:

```toml
[global]
modules = ["exit_code", "cwd", "prompt"]
```

### Custom outputs

Every module accepts an `output` parameter that overrides the original output. For example, if you wanted to make the "prompt" module output "µ" instead of the default "$", you would do:

```toml
# rest of config
[modules.prompt]
output = "µ"
```

**A word of caution:** Since this text gets directly assigned to the `PS1` variable (in BASH), it's possible to execute arbitrary shell commands. Don't do anything stupid like `output = "$(rm -rf $HOME)"`. However, this also means it's possible to write your own shell scripts and have them show up in their own module.

### Custom modules

There are two ways to get custom modules into the program:

1. Hack on the source code and add it (and if you do, please submit a pull request!)

2. Define a module in the `global.modules` option, then set the new module's `output` to some string.

An example of the second:

```toml
[global]
modules = ["my_custom_module", "cwd", "prompt"]

    [modules]

        [modules.my_custom_module]
        output = "This is a custom module!"

            [modules.my_custom_module.style]
            # Set the foreground, background, etc...
```

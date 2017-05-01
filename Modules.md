## Modules

Below are the current modules that can be configured and put into your prompt.

### prompt

Typically the last part of your prompt. This module is in charge of two things: changing colors depending on the exit code of the last-executed command, and printing out a simple "$".

`modules.prompt.style` is redundant for this module and won't do anything.

* `modules.prompt.style_success` - How the module looks for an exit code of zero. Same structure as any other `style` option.
* `modules.prompt.style_error` - How the module looks for non-zero exit codes. Same structure as any other `style` option.

### cwd

Displays the current working directory.

* `modules.cwd.max_depth` - the number of directory levels to show before truncating them with `...` (by default 4).

### git

Displays information about the current Git repository, if any. Displays nothing if not currently in a Git repository, or if the repository has no HEAD.

### exit_code

Displays the exit code of the last-executed command, and changes colors in the same way as the "prompt" module.

`modules.exit_code.style` is redundant for this module and won't do anything.

* `modules.exit_code.style_success` - How the module looks for an exit code of zero. Same structure as any other `style` option.
* `modules.exit_code.style_error` - How the module looks for non-zero exit codes. Same structure as any other `style` option.
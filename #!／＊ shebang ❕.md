# `#!` shebang
> When trying to run an executable file, the [`execve`](http://man7.org/linux/man-pages/man2/execve.2.html) program is called to replace the current process (`bash` shell if we’re using Terminal) with a new one plus decide how exactly that should be done…
> 
> If trying to run a text file, `execve` expects the first two characters of the file to be “`#!`” (read “shebang” or “hashbang”), followed by a path to the interpreter that will be used to interpret the rest of the script…
### `sh` shell script EXAMPLE:
```sh
!/bin/sh
echo "Hello, ${USER}"
```
* `/bin/sh` is actually the symlink to _an_ [`sh`](http://man7.org/linux/man-pages/man1/sh.1p.html)-compatible implementation of `sh` (“Shell” Command Language).
  - In most cases, that’ll default to [`bash`](http://man7.org/linux/man-pages/man1/bash.1.html) (“𝐁ourne-𝐀gain 𝐒𝐇ell”), but if wanting to secure portability, one should use that symlink…
  - Also remember that the script must be executable in order for this to work; when creating a new script file, the [`chmod`](http://man7.org/linux/man-pages/man2/chmod.2.html) command will make it executable: `chmod +x name_of_the_file`
### OTHER interpreters:
* It’s easy to write executable scripts using different interpreters besides `sh`
  - In fact, we can use any [`ELF`](https://en.wikipedia.org/wiki/Executable_and_Linkable_Format) executable… For example, the following is a technically correct (although arguably not very useful) script that will print itself upon execution:
```sh
!/bin/cat
Hello World!
```
### `$USER` `$PATH` variable:
* Utilize the [`env`](http://man7.org/linux/man-pages/man1/env.1.html) program to pass the name of the target interpreter as its argument, then `env` will look up the interpreter in the user’s `$PATH` variable… For example using `Node`:
```node
!/usr/bin/env node
console.log('Hello World!');
```
---
## `bash` EXAMPLES:
* `#!/usr/bin/bash` defines an absolute path `/usr/bin/bash` to the “Bash” shell. This is usually the default location of that shell in almost all Unix-based operating systems… as `which bash` can typically confirm.
* The `#!/usr/bin/bash` shebang line can also pass extra parameters to the shell interpreter: e.g. `!/usr/bin/bash -r` (`-r` option enables restricted shell mode)
> The `#!/usr/bin/bash` shebang is recommended when we want to accurately point to an interpreter’s absolute path. It also has relatively high security, plus it can pass additional parameters. However, it has poor portability because different systems could have interpreters installed in different locations; it can also be difficult to remember the absolute path of all common interpreters, especially in systems that have several interpreters installed, such as: `python`, `zsh`, `csh`, `ksh`, `sh`, `tcsh`, etc.
### `#!/usr/bin/env bash`
* uses the [`env`](https://man7.org/linux/man-pages/man1/env.1.html) command to display the environment variables present in the system then execute commands with the defined interpreter by instructing the system to look for the specified interpreter through the [`$PATH`](http://www.linfo.org/path_env_var.html#:~:text=PATH%20is%20an%20environmental%20variable,commands%20issued%20by%20a%20user.) variable and use the first occurrence found. It’s traditionally located in the “/usr/bin/env” directory in Unix-based systems… as `which env` can typically confirm.
#### run `env` to display all current environment variables…
#### run `env | grep PATH` to display `$PATH` from the `env` command…
* This shows that `$PATH` contains symlinks to `/bin` et al. directories, separated by colons…
> Running script files through `/usr/bin/env` has the advantage of automatically searching for the default version of an interpreter in the current environment; this way, there is no need to search for it at a specific location within the system, as the paths may be different on some systems… plus this approach can even specify a particular version of the interpreter to be used… for example: `!/usr/bin/env bashX.x`
> 
> Unfortunately, the `/usr/bin/env` approach doesn’t support multiple parameters; this is because the declared interpreter and its option are parsed as one argument… Additionally, it can be error-prone in instances where there is more than one version of an interpreter in an environment because it defaults the first instance of `bash` found in `$PATH`…

| `#!/usr/bin/bash` | `#!/usr/bin/env bash` |
| :--- | :--- |
| more security |  more portability |
| more specific exact path to interpreter | automatically searches for first occurrence of an interpreter in `env` |
| supports extra parameters passed after declaration of interpreter | cannot support extra parameters because the system reads them as a single command |



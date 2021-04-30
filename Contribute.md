# Contribute

If you want to help you are more than welcome.

## Join the project

Here are the first steps to your first contributions. You can either use the command line or GitHub Desktop:

- [GitHub - First Contributions](https://github.com/firstcontributions/first-contributions)
- [GitHub Desktop - First Contributions](https://github.com/firstcontributions/first-contributions/blob/master/gui-tool-tutorials/github-desktop-tutorial.md)

### Editor

We use [![Visual Studio Code](https://img.shields.io/badge/Visual_Studio_Code-0078D4?style=flat-square&logo=visual%20studio%20code&logoColor=white)](https://code.visualstudio.com/) to develop this project.

### Extensions

We use those extensions:

- [markdownlint](https://marketplace.visualstudio.com/items?itemName=DavidAnson.vscode-markdownlint)
- [ShellCheck](https://marketplace.visualstudio.com/items?itemName=timonwong.shellcheck)

Some other useful extensions:

- [Guides](https://marketplace.visualstudio.com/items?itemName=spywhere.guides)
- [TODO Parser](https://marketplace.visualstudio.com/items?itemName=minhthai.vscode-todo-parser)
- [Trailing Spaces](https://marketplace.visualstudio.com/items?itemName=shardulm94.trailing-spaces)

### Settings

We use those settings (store in `.vscode/settings.json`):

```js
{
    // Global > Ruller
    "workbench.colorCustomizations": {
        "editorRuler.foreground": "#333"        // rulers color
    },
    // Global > EOL > LF
    "files.eol": "\n",
    // shellscript
    "[shellscript]": {
        // Ruller
        "editor.rulers": [
            48,                                 // default comment
            80,                                 // maximum code length, 2nd comment line
            120                                 // maximum line length
        ],
        // Tab
        "editor.insertSpaces": true,
        "editor.tabSize": 4,
        // EOL > LF
        "files.eol": "\n"
    },
    // Extension - markdownlint > https://marketplace.visualstudio.com/items?itemName=DavidAnson.vscode-markdownlint
    "markdownlint.config": {
        "default": true,
        "MD033": false,                         // https://github.com/DavidAnson/markdownlint/blob/main/doc/Rules.md#md033
        "MD036": false,                         // https://github.com/DavidAnson/markdownlint/blob/main/doc/Rules.md#md036
        "MD041": false                          // https://github.com/DavidAnson/markdownlint/blob/main/doc/Rules.md#md041
    },
    // Extension - shellcheck > https://marketplace.visualstudio.com/items?itemName=timonwong.shellcheck
    "shellcheck.customArgs": [
        "-x"                                    // https://github.com/koalaman/shellcheck/wiki/SC1091
    ],
    "shellcheck.exclude": [
        "1090",                                 // https://github.com/koalaman/shellcheck/wiki/SC1090
        "1091",                                 // https://github.com/koalaman/shellcheck/wiki/SC1091
        "2034",                                 // https://github.com/koalaman/shellcheck/wiki/SC2034
        "2154",                                 // https://github.com/koalaman/shellcheck/wiki/SC2154
        "3057",                                 // https://github.com/koalaman/shellcheck/wiki/SC3057
        "3060"                                  // https://github.com/koalaman/shellcheck/wiki/SC3060
    ]
}
```

## Clean code

The principles of [Clean Code](https://www.pearson.com/us/higher-education/program/Martin-Clean-Code-A-Handbook-of-Agile-Software-Craftsmanship/PGM63937.html) apply to Bash as well. It really helps having a robust script.

> Many people hack together shell scripts quickly to do simple tasks, but these soon take on a life of their own. Unfortunately shell scripts are full of subtle effects which result in scripts failing in unusual ways. It’s possible to write scripts which minimise these problems.

*[source](https://www.davidpashley.com/articles/writing-robust-shell-scripts/)*

### Markdown - MarkdownLint

It's a bit useless, but well, if we are trying to do robust code, why not having robust Markdown too?

We are using [MarkdownLint](https://marketplace.visualstudio.com/items?itemName=DavidAnson.vscode-markdownlint). Please try to have 0 warning / error in the code.

I did remove some rules because they are too restrictive for a good looking ReadMe on GitHub:

- [MD033](https://github.com/DavidAnson/markdownlint/blob/main/doc/Rules.md#md033): As you know, Markdowwn can't center elements... so we are using HTML instead.
- [MD036](https://github.com/DavidAnson/markdownlint/blob/main/doc/Rules.md#md036): Without removing it you can't do `**Lorem ipsum dolor sit amet**`.
- [MD041](https://github.com/DavidAnson/markdownlint/blob/main/doc/Rules.md#md041): We are using HTML header because it's sexy instead of the classic `# AFK-Daily`.

### Shell - ShellCheck

We are using [ShellCheck](https://github.com/koalaman/shellcheck). Please try to have 0 warning / error in the code.

If you need to remove rules, please be certain that is your only choice. Here the list of the already removes rules:

- [1090](https://github.com/koalaman/shellcheck/wiki/SC1090): Can't follow non-constant source
- [1091](https://github.com/koalaman/shellcheck/wiki/SC1091): Not following (Source not found) -> link to the previous one
- [2034](https://github.com/koalaman/shellcheck/wiki/SC2034): foo appears unused. Verify it or export it
- [2154](https://github.com/koalaman/shellcheck/wiki/SC2154): var is referenced but not assigned -> link to the previous one
- [3057](https://github.com/koalaman/shellcheck/wiki/SC3057): In POSIX sh, string indexing is undefined (Well, it works)
- [3060](https://github.com/koalaman/shellcheck/wiki/SC3060): In POSIX sh, string replacement is undefined (Well, it works)

### Best Practices

Here is the [source](https://www.javacodegeeks.com/2013/10/shell-scripting-best-practices.html) of my best practices. I did edit some of it for more portability and maintainability.

1. Use functions

    > Unless you’re writing a very small script, use functions to modularise your code and make it more readable, reusable and maintainable.

    ```sh
    myfunc() {
        if [ $DEBUG -ge 3 ]; then echo "[DEBUG] myfunc" >&1; fi

    }
    ```

    If you want more info: [source](https://unix.stackexchange.com/questions/73750/difference-between-function-foo-and-foo).

2. Document your functions

    > Add sufficient documentation to your functions to specify what they do and what arguments are required to invoke them.

    Please complete this comment to explain every function:

    ```sh
    # ##############################################################################
    # Function Name  : myfunc
    # Description    : Test function
    # Args           :
    # Return         :
    # Author         : kevingrillet
    # ##############################################################################
    myfunc() {
        if [ $DEBUG -ge 3 ]; then echo "[DEBUG] myfunc" >&1; fi
        clicTruc 800 600            # clic on button test
    }
    ```

    Or at least:

    ```sh
    # myfunc <Args>
    # description if not explicit name
    # return values
    myfunc() {
        if [ $DEBUG -ge 3 ]; then echo "[DEBUG] myfunc" >&1; fi
        clicTruc 800 600            # clic on button test
    }
    ```

    - Try to comment everything, every click / condition / loop, it really helps maintain the code.
    - Try to align comments, it help for the visibility of them.

3. ~~Use `shift` to read function arguments~~
4. *Declare your variables*

    Instead of `local`, prefix your var with the name of the function (`local` is undefined in `sh`).

    ```sh
    myfunc() {
        _myfunc_local=0
    }
    ```

5. Quote all parameter expansions

    > To prevent word-splitting and file globbing you must quote all variable expansions. In particular, you must do this if you are dealing with filenames that may contain whitespace (or other special characters).

6. ~~Use arrays where appropriate~~
7. Use `"$@"` to refer to all arguments

    > Don’t use `$*`.

    The only exception is a direct output like in Debug (`$@` is an array where `$*` is a string).

8. Use uppercase variable names for environment variables only

    > My personal preference is that all variables should be lowercase, except for environment variables. For example:

9. Prefer shell builtins over external programs

    > The shell has the ability to manipulate strings and perform simple arithmetic...

10. Avoid unnecessary pipelines

    > Pipelines add extra overhead to your script so try to keep your pipelines small. Common examples of useless pipelines are `cat` and `echo`...

11. ~~Avoid parsing ls~~
12. ~~Use globbing~~
13. ~~Use null delimited output where possible~~
14. Don’t use backticks

    > Use `$(command)` instead of `` `command` `` because it is easier to nest multiple commands and makes your code more readable.

15. ~~Use process substitution instead of creating temporary files~~
16. Use mktemp if you have to create temporary files

    > Try to avoid creating temporary files. If you must, use `mktemp` to create a temporary directory and then write your files to it. Make sure you remove the directory after you are done.

17. ~~Use [[ and (( for test conditions~~

    > Note that if you desire portability, you have to stick to the old-fashioned `[ ... ]`

    If you want more info: [source](https://unix.stackexchange.com/questions/382003/what-are-the-differences-between-and-in-conditional-expressions).

18. Use commands in test conditions instead of exit status

    > If you want to check whether a command succeeded before doing something, use the command directly in the condition of your if-statement instead of checking the command’s exit status.

19. ~~Use set -e~~
20. Write error messages to stderr

    > Error messages belong on stderr not stdout.

    ```sh
    echo "[ERROR]" >&2
    ```

Some other useful documentation:

- [The Art of Command Line](https://github.com/jlevy/the-art-of-command-line#the-art-of-command-line)
- [Pure Bash Bible](https://github.com/dylanaraps/pure-bash-bible#pure-bash-bible)

*If you have any doubt, just ask, there will be always someone to answer (well, I hope so)*

<hr>

[Previous](https://github.com/zebscripts/AFK-Daily/wiki/Troubleshooting)
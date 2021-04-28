If you want to help you are more than welcome.

## Join the project
Here are the first steps to your first contributions. You can either use the command line or GitHub Desktop:
- [GitHub - First Contributions](https://github.com/firstcontributions/first-contributions)
- [GitHub Desktop - First Contributions](https://github.com/firstcontributions/first-contributions/blob/master/gui-tool-tutorials/github-desktop-tutorial.md)

### Editor
We use [![Visual Studio Code](https://img.shields.io/badge/Visual_Studio_Code-0078D4?style=flat-square&logo=visual%20studio%20code&logoColor=white)](https://code.visualstudio.com/) to develop this project. 

#### Extensions
We use those extensions:
- [markdownlint](https://marketplace.visualstudio.com/items?itemName=DavidAnson.vscode-markdownlint)
- [ShellCheck](https://marketplace.visualstudio.com/items?itemName=timonwong.shellcheck)

Some other useful extensions:
- [Guides](https://marketplace.visualstudio.com/items?itemName=spywhere.guides)
- [TODO Parser](https://marketplace.visualstudio.com/items?itemName=minhthai.vscode-todo-parser)
- [Trailing Spaces](https://marketplace.visualstudio.com/items?itemName=shardulm94.trailing-spaces)


#### Settings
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
        "2119",                                 // https://github.com/koalaman/shellcheck/wiki/SC2119
        "2154",                                 // https://github.com/koalaman/shellcheck/wiki/SC2154
        "3053",                                 // https://github.com/koalaman/shellcheck/wiki/SC3053
        "3057",                                 // https://github.com/koalaman/shellcheck/wiki/SC3057
        "3060"                                  // https://github.com/koalaman/shellcheck/wiki/SC3060
    ]
}
```
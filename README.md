# PowerShell Snippets for VS Code

Write PowerShell scripts, functions, pipelines, and Pester tests with templates that expand in the editor. Nothing runs until you run your script.

## Get started

1. Install [PowerShell Snippets for VS Code](https://marketplace.visualstudio.com/items?itemName=emanuelebartolesi.powershell-snippets-vscode). This snippet pack requires VS Code 1.75 or later. For cmdlet IntelliSense and debugging, install the [PowerShell extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode.PowerShell) too.
2. Open a PowerShell file, type a trigger such as `ps-filter`, and select the snippet from IntelliSense. You can also browse snippets with **Insert Snippet** in the Command Palette.
3. Press **Tab** to move through editable fields. To expand a trigger directly with Tab, set `editor.tabCompletion` to `on`.

## Snippet shortcuts

| What you want to write | Triggers |
| --- | --- |
| Functions and help | `func`, `funcadv`, `help` |
| Branches and loops | `if`, `elseif`, `else`, `switch`, `cond`, `condsqstr`, `conddqstr`, `condexpr`, `foreach`, `for`, `forr`, `while`, `dowh`, `doun` |
| Error handling | `try`, `trycf`, `tryf` |
| Classes and types | `class`, `enum`, `meth`, `prop`, `proph` |
| Pipelines | `ps-filter`, `ps-map`, `ps-parallel` |
| Objects, parameters, and JSON | `ps-object`, `ps-splat`, `ps-json-read`, `ps-json-write` |
| Pester blocks | `ps-describe`, `ps-beforeall`, `ps-it` |

`ps-parallel` requires PowerShell 7 or later. `ps-json-write` replaces the contents of the destination file. Running the test snippets requires [Pester 5](https://pester.dev/docs/introduction/installation).

## Start a new file

Open an empty `.ps1` or `.Tests.ps1` file and run **Snippets: Fill File with Snippet** (called **Populate File from Snippet** in older VS Code versions). Select `ps-script` for a script with a required parameter or `ps-pester` for a test suite. This command replaces the file's contents.

See the [changelog](CHANGELOG.md) for what changed.

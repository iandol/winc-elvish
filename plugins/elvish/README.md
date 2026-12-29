# Elvish for Winc

Elvish language support for [Winc](https://winc.si). It adds syntax
highlighting, snippets, run and compile-check commands, and wires up the
language server built into Elvish itself (`elvish -lsp`).

## Features

- **Syntax highlighting** for Elvish scripts (`.elv`) and Elvish transcripts
  (`.elvts`), using Winc's own limn grammar format. The grammar is ported from
  the Elvish VS Code extension:
  - keywords (`var`, `set`, `tmp`, `with`, `del`, `fn`, `use`, `pragma`, `for`,
    `while`, `try`, `if`, `elif`, `else`, `catch`, `finally`), operator words
    (`and`, `or`, `coalesce`) and the standard builtin functions
  - `$variables` (including `$@list` and `$E:NAME`), options (`&name`), numbers
    (decimal, hex, octal, binary, floats and rationals such as `1/2`),
    double-quoted strings with the full escape syntax (`\x41`, `\101`,
    `\u0041`, `\^I`, `\cI`, …) and raw single-quoted strings (including `''`
    escapes)
  - barewords (including digit-leading names like `2to3` or `7z`), wildcards
    (`*`, `?`, `**`) and their modifiers (`*[set:abc]`, `**[type:dir]`)
  - qualified names are split into parts: the module prefix (`edit:`, `str:`,
    `cmds:`, …) uses the namespace colour and the member uses the function
    colour — or the variable colour on the left-hand side of `set`/`var`/… —
    with nested namespaces such as `edit:insert:binding` colouring each prefix
  - module specs after `use` (including an alias), lambda signatures with
    options and default values (`|&opt=value @rest|`) and the names defined by
    `edit:add-var name~`
  - lambda signatures (`{|a b ... }`), variable declarations and `for`/`catch`
    bindings, comments, operators and separators
- **Language server**: starts `elvish -lsp`, Elvish's built-in LSP server, which
  provides diagnostics, completion and hover. Winc shows language server
  features only while the Language Servers module is on and servers are enabled
  for the project.
- **Snippets** from the Elvish VS Code extension plus additions: `lambda`,
  `var`, `set`, `tmp`, `if`, `if-else`, `if-elif`, `while`, `while-else`, `for`,
  `for-else`, `try-catch`, `try-catch-else-finally`, `try-finally`, `fn`,
  `pragma`, `use`, `use-relative`, `use-alias`, `with`, `del`, `exc` (exception
  capture `?(…)`) and `edit:add-var`.
- **Run Elvish File** runs the current file with `elvish` in the terminal;
  errors reported as `file:line:column` are matched to the Problems list.
- **Check Elvish File** runs `elvish -compileonly` in the background and turns
  compilation errors into problems without executing the script.
- **Editor defaults**: `#` line comments, indentation after `{`, `[` and `(`,
  single-quote pairing, Elvish name characters (`:`, `~`, `-`), and folding of
  adjacent `use` lines.

## Requirements

- **Elvish 0.18 or later** on `PATH` for running files, compile checks and the
  language server. Install it from <https://elv.sh/get/>; syntax highlighting
  works without it.
- Winc `0.3.978` or later.

## Installing

The plugin is a standard declarative Winc plugin.

1. Open **Settings → Plugins → Add Plugin → Load Development Plugin** and
   choose this `plugins/elvish` folder, or install a packed ZIP with
   **Choose ZIP Archive**.
2. Enable the plugin and approve the `elvish` program permission.
3. Open a `.elv` file. To use the language server, make sure **Settings →
   Modules → Language Servers** is on and enable the server for the project when
   Winc asks. If the status bar shows "Not found", check that `elvish -lsp` runs
   in a terminal (it should wait for JSON-RPC input on stdin). When Winc is
   started from the Dock and `elvish` lives in `/usr/local/bin` or
   `/opt/homebrew/bin`, Winc may not see that directory on `PATH`; in that case
   set **Settings → Language Servers → Elvish → Custom Command** to the full
   path, for example `/usr/local/bin/elvish -lsp`.

## Notes and limitations

- The Elvish VS Code extension also injects Elvish highlighting into fenced
  code blocks in Markdown (` ```elvish `). Winc plugin grammars cannot inject
  into another language, so that part is not included.
- The extension's programmatic Styledown support is not included; Winc plugins
  are declarative and cannot ship custom editor code.
- The language server is registered for `elvish` files. Transcript files
  (`.elvts`) are highlighted but are not sent to `elvish -lsp`, matching the
  VS Code extension.

## License

BSD-2-Clause. The grammar and snippets are derived from the Elvish VS Code
extension (`elves/elvish`, BSD-2-Clause).

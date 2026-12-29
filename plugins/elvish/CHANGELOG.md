# Changelog

## 1.0.3

- Syntax highlighting: rational numbers (`1/2`, `0x10/100`), the full set of
  double-quoted escapes (`\x41`, `\101`, `\u0041`, `\^I`, `\cI`, …),
  digit-leading barewords (`2to3`, `7z`, `2024-01-01`) and wildcard modifiers
  (`*[set:abc]`, `**[type:dir]`) now keep their colours; wildcard modifiers no
  longer look like `namespace:function` names.
- Snippets: add `use` (plain, relative and alias), `with`, `del`, `if-elif`,
  the full `try`/`catch`/`else`/`finally` form, exception capture `?(…)` and
  `edit:add-var`; fix the `fn` snippet so the name and argument list are
  separate tab stops; add descriptions to all snippets.

## 1.0.2

- Fix the `lhs` mode staying open after `}` and `)`: in
  `try { del x } catch e { echo $e }` the `catch`, `e` and `echo` tokens keep
  their keyword, variable and builtin colours instead of turning into variable
  names, and the same applies to code after `}`/`)` on the same line.
- The `use` path mode also pops on `}`/`)`, so `try { use str } catch e { … }`
  no longer colours the rest of the line as a namespace.

## 1.0.1

- Fix syntax highlighting leaking between lines: the declaration, `for`,
  `catch` and `fn` name modes no longer stay open when a line contains
  brackets, quotes or pipes, so `set edit:abbr['||'] = '| less'` and following
  lines keep their colours.
- Highlight qualified names by part: the module prefix (`edit:`, `str:`,
  `cmds:`, …) uses the namespace colour and the member (`add-var`, `abbr`)
  the function or variable colour, including nested namespaces such as
  `edit:insert:binding`.
- Highlight module specs after `use`, lambda option defaults (`&opt=value`)
  and names defined with `edit:add-var name~`.

## 1.0.0

- Initial release.
- Syntax highlighting for Elvish (`.elv`) and Elvish transcripts (`.elvts`) with
  Winc limn grammars ported from the Elvish VS Code extension.
- Built-in Elvish language server (`elvish -lsp`) integration.
- Snippets for lambdas, declarations, control flow and functions.
- Run Elvish File and Check Elvish File (`elvish -compileonly`) commands with
  problem matching.

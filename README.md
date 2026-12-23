# winc-elvish

Declarative [Winc](https://winc.si) plugin providing Elvish language support.

- Plugin folder: [`plugins/elvish`](plugins/elvish)
- Features: syntax highlighting for `.elv` and `.elvts`, Elvish built-in language
  server (`elvish -lsp`), snippets, run and compile-check commands.
- Requirements: Elvish 0.18+ on `PATH`; Winc 0.3.978+.

## Install

**In Winc:** Settings → Plugins → Add Plugin → **Load Development Plugin** →
choose `plugins/elvish`. Enable the plugin and approve the `elvish` program.

**Or install a packed ZIP:** run `winc plugin pack plugins/elvish`, then
Settings → Plugins → Add Plugin → **Choose ZIP Archive** and pick the generated
`iandol.elvish-1.0.0.zip`.

## Development

```sh
winc plugin check plugins/elvish
winc plugin pack plugins/elvish -o iandol.elvish-1.0.0.zip
```

See [`plugins/elvish/README.md`](plugins/elvish/README.md) for details, notes
and limitations.

## License

BSD-2-Clause. Grammar and snippets are derived from the Elvish VS Code
extension (`elves/elvish`, BSD-2-Clause).

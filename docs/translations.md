# Interface Languages

Back to [README](../README.md).

Gitpane shows English by default and includes Traditional Chinese (`zh-TW`).

## Choosing a language

| Where | How |
|-------|-----|
| TUI | Press `L` (unless a custom keybinding uses it), set `[ui] language` in `config.toml`, or pass `--lang` for one run |
| VS Code | Set `gitpane.language`; open views reload when it changes |

Both accept `en`, `zh-TW`, or `auto`. In the TUI, `auto` follows `LC_ALL`,
`LC_MESSAGES`, or `LANG`; in VS Code it follows the display language.
Unsupported languages use English.

## What stays in English

- Command-line output outside the TUI: `--help`, `update`, `themes`, and
  `diagnostic`, plus errors printed before the TUI starts.
- Logs and the VS Code output channel.
- Messages from Git, `gh`, multiplexers, and the `gitpane serve` backend,
  including where a translated sentence quotes them.
- Internal protocol and request lifecycle errors, and errors about an invalid
  `placement` or launch command in `config.toml`.
- An error already on screen when the language changes keeps its text until it is
  shown again.
- VS Code command names, setting descriptions, and view names follow VS Code's
  own display language, because VS Code does not let a setting change them.

## Adding a language

Text lives in resource files; code refers to it by key. A missing key falls back
to English, then to the key itself.

1. TUI: copy `src/i18n/locales/en.toml` to `<tag>.toml`, translate the values, and
   add one entry to `LOCALES` in `src/i18n/mod.rs`.
2. VS Code: copy `vscode-extension/src/i18n/locales/en.json` to `<tag>.json`,
   add the tag to `gitpane.language` in `package.json`, and add any tag aliases
   in `src/i18n/index.js`.
3. VS Code menus: copy `vscode-extension/package.nls.json` to
   `package.nls.<vs-code-locale>.json`, for example `package.nls.zh-tw.json`.

Keep `{placeholder}` names unchanged; their order may change. Keys ending in
`.one` and `.other` are plural forms, and languages without plurals define only
`.other`. The tests check that every language has the same keys and
placeholders, and that every key used in code exists.

When adding interface text, use `t!("key")` or `t_count!("key", count)` in Rust
and `t('key')` or `tn('key', count)` in JavaScript, with literal keys. Webview
scripts may only use keys that start with `view.`. In the TUI, measure text with
`text_width`, not `len()` or `chars().count()`, since East Asian characters take
two cells.

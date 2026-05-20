# SwissJS TextMate Grammar

TextMate grammar for SwissJS (`.ui` / `.uix`) component files.

Used by the [SwissJS VS Code extension](https://github.com/kibologic/swiss-devtools) and GitHub Linguist.

## Scope name

```
source.swissjs
```

## File types

| Extension | Description |
|---|---|
| `.ui` | SwissJS UI component (template-first) |
| `.uix` | SwissJS UIX component (JSX-first) |

## What it covers

- `component`, `state`, `reactive`, `computed` keywords
- `mount`, `unmount`, `effect` lifecycle hooks
- `@requires`, `@capability` decorators with capability string highlighting
- `html\`...\`` and `css\`...\`` tagged template literals with embedded language injection
- `v-if`, `v-for`, `v-bind` directives

## License

MIT

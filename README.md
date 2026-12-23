# extensions

Extensions for editors, launchers and more, in one Turborepo.

## Extensions

### VS Code

- [`markslate`](packages/markslate) — a live-preview markdown editor: tables, callouts, math, and mermaid diagrams, all editable in place · [Marketplace](https://marketplace.visualstudio.com/items?itemName=trenaryja.markslate)
- [`multi-cursor-magic`](packages/multi-cursor-magic) — multi-cursor transformation tools for dates, numbers, geographic data, and more · [Marketplace](https://marketplace.visualstudio.com/items?itemName=trenaryja.multi-cursor-magic)
- [`hearsay`](packages/hearsay) — dictation that runs entirely on your machine, for the editor and the terminal

### Raycast

- [`hear-yourself`](packages/hear-yourself) — hear your microphone in your headphones in real time, from the macOS menu bar
- [`narrate`](packages/narrate) — hear Claude Code's responses, or any selected text, read aloud

### Android

- [`glyphary`](packages/glyphary) — an Android icon pack with every react-icons icon and a searchable picker

## Shared packages

- [`@repo/vscode-utils`](packages/vscode-utils) — command registry, webview scaffolding, contributes codegen, esbuild config, and headless Chromium helpers for screenshots and demo GIFs
- [`template-vscode-extension`](packages/template-vscode-extension) — the starting point for new extensions (`bun run new:vscode-extension`)

## Development

```sh
bun install
bun run chk     # typecheck, format check, lint
bun run fix     # apply formatting and lint fixes
```

Releases are per-package: conventional commits, git-cliff changelogs, and `<package>-v<version>` tags.

## License

MIT

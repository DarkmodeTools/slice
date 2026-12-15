# Slice

A lightweight macOS menu bar companion for Tart. List, start and stop local virtual machines and remember launch options.

**Status:** Planning / pre-implementation.

## Scope

Local VM management using [tart-driver](https://github.com/DarkmodeTools/tart-driver). Proposed stack: Rust, Tauri 2, Svelte 5 and TypeScript.

See [definition of done](docs/definition-of-done.md) and [engineering rules](AGENTS.md).

## Development

Prefer simple solutions and standard libraries. Run `cargo fmt --all` and `cargo fmt --all -- --check` before committing Rust changes. The formatting bot requires a repository secret named `FORMAT_BOT_TOKEN`. CI is intentionally lightweight; real Tart tests are opt-in.

## License

[Zero-Clause BSD (0BSD)](LICENSE).

## Engineering standards

This repository follows the [DarkmodeTools engineering standards](https://github.com/DarkmodeTools/engineering-standards). The local [AGENTS.md](AGENTS.md) combines the common rules and applicable language-specific instructions. Testing is part of the definition of done.

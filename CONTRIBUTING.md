# Contributing to Mythos

Thanks for your interest in contributing! Mythos is early-stage and
maintained by a small team, so a bit of process up front saves everyone time.

## Before you write code

- **Bug fixes and small improvements** — feel free to open a PR directly.
- **New features or architectural changes** — please open an issue or start a
  Discussion first. Some areas (core file format, indexing engine, the
  boundary between the free core and Pro features) are intentionally
  conservative about outside changes; checking first avoids wasted work on
  either side.
- Check the [Mythos Roadmap](https://github.com/orgs/mythoside/projects/2), existing issues, and [Discussions](https://github.com/orgs/mythoside/discussions) before starting, to avoid duplicate
  effort.

## Development setup

Mythos is split into two main repositories:

- **Engine ([`mythoside-core`](https://github.com/mythoside/mythoside-core))** — Rust workspace (`cargo`):
  ```bash
  cargo build   # build library and the mythoside-core binary
  cargo test    # run format, watcher, and JSON-RPC tests
  ```
- **Desktop app ([`mythoside-ts`](https://github.com/mythoside/mythoside-ts))** — Tauri v2 + Next.js (Node.js & Rust toolchain; on Linux, install the [Tauri WebKitGTK prerequisites](https://v2.tauri.app/start/prerequisites/#linux)):
  ```bash
  npm install
  npm run tauri dev     # starts Next.js dev server and opens the desktop app
  npm run tauri build   # builds installable bundles
  ```

## Pull request guidelines

- Keep PRs focused — one logical change per PR is easier to review than a
  bundle of unrelated fixes.
- Add or update tests where it makes sense for the change.
- Describe *why* the change is needed, not just *what* changed.
- Be patient — this is a small team, review may take a few days.

## Contributor License Agreement

We may introduce a lightweight CLA before merging external contributions, to
keep licensing (see [LICENSE.md](https://github.com/mythoside/mythoside-core/blob/main/LICENSE.md)) unambiguous for everyone. If
so, this section will be updated with the process.

## Code of conduct

Be respectful and constructive. Disagreements about technical direction are
fine and expected; personal attacks, harassment, or bad-faith arguing are not,
and may result in removal from the project's spaces.

## Questions

Open a [Discussion](https://github.com/orgs/mythoside/discussions) — general questions don't need to be
issues.

# CLAUDE.md

Guidance for working in this repository.

## What this is

`nix3.el` is an Emacs interface to experimental Nix commands (flakes).
It enables working across multiple projects by supporting local and remote
flakes: showing outputs/inputs, initializing from templates, and integrating
with Magit.

Key interactive commands:

- `nix3-transient` — transient dispatch for the current flake
- `nix3-flake-show` / `nix3-flake-show-url` — display flake info
- `nix3-flake-init` / `nix3-flake-new` — initialize/create from templates
- `magit-nix3-flake-mode` — adds flake sections to `magit-status`

## Fork / branch model

This is a fork of `emacs-twist/nix3.el`.

- **`master`** — a pure mirror of `upstream/master`. Do **not** commit here;
  only fast-forward it from upstream.
- **`develop`** — personal integration branch carrying all local changes.
  Rebase onto `master` when upstream moves.
- **topic branches** (`fix/...`, `feat/...`, `docs/...`) — branched off
  `master`, one change each, kept PR-ready for upstream. Merged into `develop`.

`upstream` remote: `https://github.com/emacs-twist/nix3.el`.

## Layout

| Path          | Contents                                              |
|---------------|-------------------------------------------------------|
| `nix3.el`     | Core library and entry point                          |
| `nix3-*.el`   | Feature modules (flake, transient, registry, etc.)    |
| `extra/`      | Optional packages depending on `nix3.el` (magit-nix3) |
| `flake.nix`   | Package metadata for elisp-rice                       |
| `justfile`    | Development tasks (test, lock update)                 |

## Commands

Run tests via just:

```sh
just test
```

## Conventions

- Emacs Lisp files follow standard elisp conventions.
- `extra/` packages are optional and not loaded by default.

# SigmaOS-repo-remove

Remove packages from a local pacman repository. Inspired by Arch Linux `repo-remove` from `pacman-contrib`.

## Overview

`sigmaos-repo-remove` removes packages from a local pacman repository. It removes package files and updates the repository database, allowing you to maintain local package repositories.

## Features

- **Package removal**: Remove .pkg.tar.zst packages from repository
- **Database update**: Automatically update repo.db
- **Custom paths**: Support for custom repository locations
- **Verbose output**: Detailed operation information

## Installation

```bash
./tools-sigmaos.sh install
```

## Usage

```bash
# Remove single package
sigmaos-repo-remove /path/to/package.pkg.tar.zst

# Remove multiple packages
sigmaos-repo-remove pkg1.pkg.tar.zst pkg2.pkg.tar.zst

# Custom repository path
sigmaos-repo-remove --repo /custom/repo package.pkg.tar.zst
```

## Options

| Option | Description |
|--------|-------------|
| `-r, --repo <path>` | Repository directory (default: /srv/repo) |
| `-d, --dbpath <path>` | Package database path |
| `-v, --verbose` | Verbose output |
| `-h, --help` | Show this help |

## What's next

- Declared next milestone: Integration with sigmaos-repo-add
- Regression-watch: keep parity audits green, respond to fleet issues, and document behavior changes in `wiki/`.
- Agent entry points: `AGENTS.md` (rules), `STATUS.md` (current state + fleet connections), `COMPONENT.toml` (contract), `wiki/` (full docs).

## See Also

- [SigmaOS-pacman](https://github.com/AaryanSinghChauhan09/SigmaOS-pacman) - Pacman wrapper
- [SigmaOS-repo-add](https://github.com/AaryanSinghChauhan09/SigmaOS-repo-add) - Add packages to repository
- [SigmaOS-pacman-contrib](https://github.com/AaryanSinghChauhan09/SigmaOS-pacman-contrib) - pacman-contrib utilities

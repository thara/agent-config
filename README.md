# agent-config

Runtime configuration for agent harnesses: global instructions, models,
permissions, and harness-specific settings.

Reusable skills live in a separate repository (agent-skills) and are
not managed here.

## Requirements

- [mise](https://mise.jdx.dev/) 2026.10.18 or newer

## Usage

```sh
mise trust
mise bootstrap --only dotfiles --dry-run  # Preview
mise bootstrap --only dotfiles
mise dot status
```

Files are linked one by one (`symlink-each`). Re-run bootstrap after adding a
file.

Do not use `mise dot apply --prune` here. mise keeps one deployment record per
user, so pruning from this repository also removes links deployed by other
repositories (such as dotfiles). After renaming or deleting a source file,
remove the broken links instead:

```sh
find ~/.claude ~/.config/opencode ~/.config/herdr -type l ! -exec test -e {} \; -print  # List
find ~/.claude ~/.config/opencode ~/.config/herdr -type l ! -exec test -e {} \; -delete # Remove
```

## Layout

| Directory   | Deployed to                                      |
| ----------- | ------------------------------------------------ |
| `claude/`   | `~/.claude/` (CLAUDE.md, settings, agents, rules) |
| `opencode/` | `~/.config/opencode/`                            |
| `herdr/`    | `~/.config/herdr/`                               |
| `codex/`    | `~/.claude/agents/`, `~/.config/opencode/agents/` (requires the `codex` CLI) |

Each directory is one group in `mise.toml`. To deploy only some of them (for
example, to skip `codex` where `codex` is not installed), create
`mise.local.toml` (ignored by Git):

```toml
[bootstrap]
dotfile_groups = ["claude", "opencode"]
```

Secrets, credentials, history, and caches written by the harnesses stay in the
home directory and must not be added here.

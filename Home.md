# simple-note.nvim wiki

Local-first note workflow for Neovim: vault, daily notes, templates, TOML frontmatter, and a Snacks dashboard entry.

## Start here

- [Commands](Commands) — every `:Snote` subcommand and its arguments
- [Configuration](Configuration) — all options and defaults
- [Templates](Templates) — variables, `basename`, and merge rules
- [Troubleshooting](Troubleshooting) — common failures

## What it does

```vim
:Snote vault
:Snote today
:Snote daily 0 review
:Snote new Project/Idea
:Snote ntemplate project "New Project"
:Snote template meeting
:Snote frontmatter
```

- `:Snote vault` prefers recent files in your vault
- Daily notes use a configurable offset
- New notes can use subdirectories and templates
- `:Snote template` merges TOML frontmatter and appends body text
- The dashboard entry opens the vault/today/homepage depending on config

## Design

- Light startup module: `config`, `commands`, `welcome`
- `simple-note.core` and `simple-note.templates` load on first real use
- Templates are Markdown files under `Templates/`
- Frontmatter is TOML (`+++`), not YAML
- Templates are data, not code: only `{{...}}` variables are rendered

## Install

```lua
{
  "isaccseter/simple-note.nvim",
  name = "simple-note.nvim",
  main = "simple-note",
  lazy = false,
  opts = {
    vault = vim.fn.expand "~/your-vault",
    welcome = true,
    welcome_action = "today",
  },
}
```

See the [README](https://github.com/isaccseter/simple-note.nvim#readme) for the full installation and configuration reference.

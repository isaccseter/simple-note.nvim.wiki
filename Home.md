# simple-note.nvim wiki

中文版于底部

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

---

Neovim 本地笔记工作流：vault、日记、模板、TOML frontmatter 和 Snacks dashboard 入口。

## 从这里开始

- [命令](Commands)：全部 `:Snote` 子命令和参数
- [配置](Configuration)：所有选项和默认值
- [模板](Templates)：变量、`basename` 和合并规则
- [故障排查](Troubleshooting)：常见问题

## 它做什么

```vim
:Snote vault
:Snote today
:Snote daily 0 review
:Snote new Project/Idea
:Snote ntemplate project "New Project"
:Snote template meeting
:Snote frontmatter
```

- `:Snote vault` 优先打开 vault 内最近文件
- 日记支持可配置的天数偏移
- 新建笔记支持子目录和模板
- `:Snote template` 合并 TOML frontmatter 并追加正文
- dashboard 入口按配置打开 vault/今天/homepage

## 设计

- 启动只加载轻量模块：`config`、`commands`、`welcome`
- `simple-note.core` 和 `simple-note.templates` 首次实际使用才加载
- 模板是 `Templates/` 下的 Markdown 文件
- frontmatter 是 TOML（`+++`），不是 YAML
- 模板只渲染 `{{...}}` 变量，不执行代码

## 安装

```lua
{
  "isaccseter/simple-note.nvim",
  name = "simple-note.nvim",
  main = "simple-note",
  lazy = false,
  opts = {
    vault = vim.fn.expand "~/SCH",
    welcome = true,
    welcome_action = "today",
  },
}
```

完整安装和配置参考 [README](https://github.com/isaccseter/simple-note.nvim#readme)。

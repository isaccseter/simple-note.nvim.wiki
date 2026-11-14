## Dashboard entry is missing

Check:

```lua
opts = { welcome = true }
```

- `snacks.nvim` must be installed and loaded.
- If Snacks loads after setup, SNn retries on `VimEnter`.
- `welcome = false` disables the entry and the missing-Snacks notice.
- `:Snote reload` does not re-add the entry; restart Neovim.

If Snacks is missing, SNn notifies once (unless `notice_missing_welcome = false`).

## `:Snote <Tab>` shows nothing

- Ensure the Lazy spec has `cmd = { "Snote" }` when `welcome = false`.
- The first Tab may load the plugin; that is expected.
- Template completion loads the core and scans `Templates/`.

## `Snote: usage: ...`

You ran `:Snote` with no subcommand. Use one of:

```text
vault today daily homepage frontmatter new ntemplate template reload
```

## `unknown subcommand`

The name is misspelled or not supported. Use Tab completion.

## `daily n must be an integer`

`n` must be a whole number:

```vim
:Snote daily 0
:Snote daily -1
```

Not:

```vim
:Snote daily 1.5
:Snote daily today
```

## Daily date is wrong

Date formatting is literal token replacement:

- `YYYY`, `YY`, `MM`, `DD`, `HH`, `mm`, `ss`

There is no validation or repair. Check `date_format`.

## `daily template not found`

- Custom `daily_template` must already exist under `Templates/`.
- Only the default `daily.md` is auto-created.
- Use the template's relative path/name.

## `template not found`

- Templates live under `Templates/` in the vault.
- `.md` is optional in the command; the plugin adds it if missing.
- A missing `ntemplate` template is **not** auto-created.

## `template is only available inside the vault`

`:Snote template` requires the current buffer to be inside the vault. Open a note under the vault first.

## `YAML frontmatter is not supported`

Only TOML is supported:

```markdown
+++
title = "x"
+++
```

A file starting with `---` is rejected. Convert it to `+++` first.

## `unterminated frontmatter`

The file has an opening `+++` but no closing `+++`. Add the closing delimiter before running the command.

## `filename cannot start with .`

The final file name is hidden. This can come from:

- a title starting with `.`
- a template `basename` rendering to `.something`
- a daily `basename`

Change the title/template.

## `title: ... is not allowed`

Absolute paths and `..` are rejected. Use a relative title:

```vim
:Snote new "Project/Idea"
```

## Duplicate file got `-1`

`new`/`ntemplate` avoid overwriting existing notes by appending `-1`, `-2`, ...

This is expected.

## `:Snote template` changed the buffer but not the file

The command edits the buffer only. Review the result and run:

```vim
:write
```

## `:Snote reload` did not refresh welcome

By design. Restart Neovim to rebuild the dashboard entry.

## Reload did not reload MFC

`:Snote reload` reloads MFC only if it can require `markdown-frontmatter-complete`. Check that MFC is installed and loaded.

---

## 欢迎页没有入口

检查：

```lua
opts = { welcome = true }
```

- `snacks.nvim` 必须安装并加载。
- Snacks 在 setup 之后才加载时，SNn 会在 `VimEnter` 重试。
- `welcome = false` 会关闭入口和缺 Snacks 提示。
- `:Snote reload` 不会重新添加入口；重启 Neovim。

Snacks 缺失时，SNn 默认提示一次（除非 `notice_missing_welcome = false`）。

## `:Snote <Tab>` 没有结果

- `welcome = false` 时 Lazy spec 需要有 `cmd = { "Snote" }`。
- 第一次 Tab 可能加载插件，这是预期行为。
- 模板补全会加载核心并扫描 `Templates/`。

## `Snote: usage: ...`

你运行了无参数 `:Snote`。可用子命令：

```text
vault today daily homepage frontmatter new ntemplate template reload
```

## `unknown subcommand`

名字拼错或不存在；用 Tab 补全。

## `daily n must be an integer`

`n` 必须是整数：

```vim
:Snote daily 0
:Snote daily -1
```

不要：

```vim
:Snote daily 1.5
:Snote daily today
```

## 日记日期不对

日期格式是字面 token 替换：

- `YYYY`、`YY`、`MM`、`DD`、`HH`、`mm`、`ss`

没有校验或修复。检查 `date_format`。

## `daily template not found`

- 自定义 `daily_template` 必须已存在于 `Templates/`。
- 只有默认 `daily.md` 会自动创建。
- 使用模板的相对路径/名称。

## `template not found`

- 模板在 vault 的 `Templates/` 下。
- 命令里的 `.md` 可带可不带；不带时自动加。
- 缺失的 `ntemplate` 模板**不会**自动创建。

## `template is only available inside the vault`

`:Snote template` 要求当前 buffer 在 vault 内。先打开 vault 下的笔记。

## `YAML frontmatter is not supported`

只支持 TOML：

```markdown
+++
title = "x"
+++
```

首行 `---` 会被拒绝。先转成 `+++`。

## `unterminated frontmatter`

文件有开头 `+++` 但没有收尾 `+++`。先补收尾再运行命令。

## `filename cannot start with .`

最终文件名是隐藏文件。可能来自：

- title 以 `.` 开头
- 模板 `basename` 渲染成 `.something`
- 日记 `basename`

改 title/模板。

## `title: ... is not allowed`

绝对路径和 `..` 会被拒绝。使用相对 title：

```vim
:Snote new "Project/Idea"
```

## 重名文件变成 `-1`

`new`/`ntemplate` 避免覆盖已有笔记，会追加 `-1`、`-2`……

这是预期行为。

## `:Snote template` 改了 buffer 但没改文件

命令只编辑 buffer。检查结果后：

```vim
:write
```

## `:Snote reload` 没刷新欢迎页

设计如此。重启 Neovim 才会重建 dashboard 入口。

## `:Snote reload` 没重载 MFC

只有当 `markdown-frontmatter-complete` 可以被 require 时才会重载。检查 MFC 是否安装并加载。

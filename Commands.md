All commands start with `:Snote`. Arguments are space-separated; quote titles containing spaces.

## `:Snote vault`

- No arguments.
- Looks for recently used files inside the configured vault.
- If none exists, opens `Untitle.md` (creating it if needed).
- Changes cwd to the vault root.
- Opens the file in a new tab.

## `:Snote today [input]`

- Creates/opens today's daily note.
- `input` is optional.
- Only the last path segment is used as the input suffix.
- `input = "morning"` → `basename` template sees `input=morning`, `hinput=-morning`.

## `:Snote daily [n] [input]`

- `n` must be an integer offset from today.
- Default `n = -1` (yesterday).
- `0` = today, `1` = tomorrow, `-2` = two days ago.
- `input` is optional and uses the last path segment.
- Extra arguments are rejected.

Examples:

```vim
:Snote daily
:Snote daily 0
:Snote daily 1 review
:Snote daily -1
```

## `:Snote homepage`

- No arguments.
- Opens `homepage` from config.
- Changes cwd to the homepage's directory.
- Opens in a new tab.
- If `homepage` is unset or the file is missing, it notifies and does nothing.

## `:Snote frontmatter`

- No arguments.
- Requires a Markdown file (configurable extensions).
- If the file has no frontmatter, inserts:

```markdown
+++

+++
```

at the top.
- If frontmatter already exists, keeps it and reuses the blank line after `+++`.
- Puts the cursor on the blank line.
- YAML (`---` on line 1) is rejected.
- An unterminated `+++` block is rejected.
- Does not save the file.

## `:Snote new [title]`

- Creates a note from `defaultnew_template`.
- `title` is optional.
- A `/` in `title` creates subdirectories under the vault.
- Title segments are sanitized.
- The template's `basename` can override the file name.
- Duplicate names get `-1`, `-2`, ...
- Final names starting with `.` are rejected.
- Absolute paths and `..` are rejected.
- Opens in a new tab with cwd at the vault root.
- Cursor goes to the last line.

Examples:

```vim
:Snote new
:Snote new "Project/Idea"
:Snote new "Meeting notes"
```

## `:Snote ntemplate <template> [title]`

- Same as `new`, but uses the named template.
- `<template>` is required.
- The template is resolved under `Templates/`; `.md` is optional.
- If the template is missing, it notifies and does **not** create it.
- `title` is optional and follows the same path rules as `new`.

```vim
:Snote ntemplate project
:Snote ntemplate project "New Project"
:Snote ntemplate meeting "Weekly sync"
```

## `:Snote template <template>`

- Applies a template to the **current file**.
- The current file must be inside the vault.
- Merges the template frontmatter into the current file; appends template body.
- The template's `basename` is ignored (it is template-only metadata).
- The current file's `basename`, if any, is retained.
- YAML frontmatter is rejected on either side.
- Malformed/unterminated frontmatter is rejected before modification.
- Does not save automatically.
- See [Templates](Templates) for merge rules.

```vim
:Snote template meeting
```

## `:Snote reload`

- Reloads `simple-note.*` modules.
- Re-applies the saved opts.
- Rescans templates on next core load.
- Reloads/rebuilds MFC if it is installed.
- Does **not** refresh the welcome page entry.

## Loading behavior

- `:Snote` with no args prints usage.
- Invalid subcommands notify and do not load the core.
- `:Snote <Tab>` returns subcommands without loading core.
- Template-name completion loads the core and template index, then lists templates.

---

所有命令以 `:Snote` 开头。参数用空格分隔；含空格的 title 需要引号。

## `:Snote vault`

- 无参数。
- 在配置的 vault 内查找最近打开的文件。
- 没有记录时打开 `Untitle.md`（不存在则创建）。
- `cd` 到 vault 根目录。
- 在新 tab 打开。

## `:Snote today [input]`

- 创建/打开今天的日记。
- `input` 可选。
- 只使用最后一个路径段作为 input 后缀。
- `input = "morning"` 时，`basename` 模板拿到 `input=morning`、`hinput=-morning`。

## `:Snote daily [n] [input]`

- `n` 必须是整数偏移。
- 默认 `n = -1`（昨天）。
- `0` 今天，`1` 明天，`-2` 前天。
- `input` 可选，只取最后一段。
- 多余参数会报错。

示例：

```vim
:Snote daily
:Snote daily 0
:Snote daily 1 review
:Snote daily -1
```

## `:Snote homepage`

- 无参数。
- 打开配置里的 `homepage`。
- `cd` 到 homepage 所在目录。
- 在新 tab 打开。
- 未配置或文件不存在时只提示，不做其他操作。

## `:Snote frontmatter`

- 无参数。
- 需要 Markdown 文件（后缀由配置决定）。
- 没有 frontmatter 时在顶部插入：

```markdown
+++

+++
```

- 已有 frontmatter 时保留，并复用 `+++` 后的空行。
- 光标移到中间空行。
- 首行 `---`（YAML）会被拒绝。
- 未闭合的 `+++` 会被拒绝。
- 不会自动保存。

## `:Snote new [title]`

- 从 `defaultnew_template` 创建笔记。
- `title` 可选。
- `title` 中的 `/` 会在 vault 下创建子目录。
- title 各段会清洗。
- 模板的 `basename` 可以覆盖文件名。
- 重名时追加 `-1`、`-2`……
- 最终文件名以 `.` 开头会被拒绝。
- 绝对路径和 `..` 会被拒绝。
- 在新 tab 打开，cwd 在 vault 根目录。
- 光标在最后一行。

示例：

```vim
:Snote new
:Snote new "Project/Idea"
:Snote new "Meeting notes"
```

## `:Snote ntemplate <template> [title]`

- 同 `new`，但使用指定模板。
- `<template>` 必填。
- 模板在 `Templates/` 下解析；`.md` 可带可不带。
- 模板不存在时提示，**不会**自动创建。
- `title` 可选，路径规则同 `new`。

```vim
:Snote ntemplate project
:Snote ntemplate project "New Project"
:Snote ntemplate meeting "Weekly sync"
```

`new_from_template` 已取消，不作为命令保留。

## `:Snote template <template>`

- 对**当前文件**套用模板。
- 当前文件必须在 vault 内。
- 合并模板 frontmatter，并追加模板正文。
- 模板的 `basename` 会被忽略（它只是模板元数据）。
- 当前文件已有的 `basename` 保留。
- 两边首行是 YAML 都会拒绝。
- frontmatter 格式错误/未闭合时，在修改前中止。
- 不会自动保存。
- 合并规则见 [模板](Templates)。

```vim
:Snote template meeting
```

## `:Snote reload`

- 重载 `simple-note.*` 模块。
- 重新应用保存的 opts。
- 下次核心加载时重扫模板。
- 已安装 MFC 时重载/重建。
- **不会**刷新欢迎页条目。

## 加载行为

- `:Snote` 无参数打印用法。
- 非法子命令只提示，不加载核心。
- `:Snote <Tab>` 返回子命令，不加载核心。
- 模板名补全会加载核心和模板索引，然后列出模板。

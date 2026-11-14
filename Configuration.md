All options are passed to `setup()` / Lazy `opts`.

```lua
require("simple-note").setup {
  vault = vim.fn.expand "~/SCH",
  welcome = true,
  welcome_action = "today",
}
```

## Core paths

| Option | Default | Description |
| --- | --- | --- |
| `vault` | `nil` | Vault root. Empty/nil falls back to `~/Vault`. |
| `homepage` | `nil` | Relative path used by `:Snote homepage`. |
| `daily_dir` | `"Daily"` | Daily notes directory under the vault. |
| `templates_dir` | `"Templates"` | Template directory under the vault. |
| `daily_template` | `"daily.md"` | Default daily template; auto-created if missing. |
| `defaultnew_template` | `"default-new.md"` | Default new-note template; auto-created if missing. |
| `frontmatter_extensions` | `{ "md" }` | Extensions accepted by `:Snote frontmatter`. |

Path options are relative to the vault and are validated:

- absolute paths are rejected
- `..` is rejected

The vault, `Daily/`, and `Templates/` directories are created on first use, not at startup.

## Welcome page

| Option | Default | Description |
| --- | --- | --- |
| `welcome` | `true` | Add a Snacks dashboard entry. |
| `welcome_action` | `"today"` | `today`, `homepage`, or `last` (vault). |
| `welcome_key` | `"v"` | Dashboard key. |
| `welcome_label` | `"Open My Vault"` | Dashboard label. |
| `welcome_icon` | `"󰉋"` | Dashboard icon. |
| `notice_missing_welcome` | `true` | Notify if Snacks is unavailable. |

If Snacks is not loaded at setup, SNn retries on `VimEnter`. `welcome = false` disables the entry and the notice.

`:Snote reload` does not refresh the welcome entry; restart Neovim to change it.

## Template merge

| Option | Default | Description |
| --- | --- | --- |
| `substitute_key` | `{ "status", "created", "type" }` | Keys always replaced by the template value. |

These keys take priority over boolean/array/scalar merge rules.

## Date and time

| Option | Default | Description |
| --- | --- | --- |
| `date_format` | `"YYYY-MM-DD"` | Format used by `{{date}}` and daily target dates. |
| `time_format` | `"HH:mm"` | Format used by `{{time}}`. |
| `timestamp_format` | `"YYYY-MM-DD HH:mm"` | Format used by `{{timestamp}}`. |

Formatting is literal token replacement:

| Token | Meaning |
| --- | --- |
| `YYYY` | 4-digit year |
| `YY` | 2-digit year |
| `MM` | month |
| `DD` | day |
| `HH` | hour (24h) |
| `mm` | minute |
| `ss` | second |

Invalid format strings are not validated or repaired; unknown text is left as-is.

## Examples

### Minimal

```lua
opts = {
  vault = vim.fn.expand "~/SCH",
}
```

### Vault + homepage + custom dirs

```lua
opts = {
  vault = vim.fn.expand "~/notes",
  homepage = "Home.md",
  daily_dir = "Journal/Daily",
  templates_dir = "Journal/Templates",
  date_format = "YYYY/MM/DD",
}
```

### No dashboard entry, Lazy command loading

```lua
{
  "isaccseter/simple-note.nvim",
  lazy = true,
  cmd = { "Snote" },
  opts = { vault = vim.fn.expand "~/SCH", welcome = false },
}
```

### Custom dashboard action

```lua
opts = {
  vault = vim.fn.expand "~/SCH",
  welcome = true,
  welcome_key = "n",
  welcome_label = "Notes",
  welcome_icon = "",
  welcome_action = "last",
}
```

`welcome_action = "last"` opens the vault, preferring recent files.

---

所有选项传给 `setup()` / Lazy `opts`。

```lua
require("simple-note").setup {
  vault = vim.fn.expand "~/SCH",
  welcome = true,
  welcome_action = "today",
}
```

## 核心路径

| 配置 | 默认 | 说明 |
| --- | --- | --- |
| `vault` | `nil` | vault 根目录。nil/空回退到 `~/Vault`。 |
| `homepage` | `nil` | `:Snote homepage` 使用的相对路径。 |
| `daily_dir` | `"Daily"` | vault 下的日记目录。 |
| `templates_dir` | `"Templates"` | vault 下的模板目录。 |
| `daily_template` | `"daily.md"` | 默认日记模板；缺失时自动创建。 |
| `defaultnew_template` | `"default-new.md"` | 默认新建模板；缺失时自动创建。 |
| `frontmatter_extensions` | `{ "md" }` | `:Snote frontmatter` 接受的后缀。 |

路径选项相对 vault，并会校验：

- 绝对路径拒绝
- `..` 拒绝

vault、`Daily/`、`Templates/` 在首次使用时创建，不在启动时创建。

## 欢迎页

| 配置 | 默认 | 说明 |
| --- | --- | --- |
| `welcome` | `true` | 添加 Snacks dashboard 入口。 |
| `welcome_action` | `"today"` | `today`、`homepage` 或 `last`（vault）。 |
| `welcome_key` | `"v"` | 按键。 |
| `welcome_label` | `"Open My Vault"` | 文字。 |
| `welcome_icon` | `"󰉋"` | 图标。 |
| `notice_missing_welcome` | `true` | Snacks 不可用时提示。 |

Snacks 在 setup 时未加载，会在 `VimEnter` 重试。`welcome = false` 同时关闭入口和提示。

`:Snote reload` 不刷新欢迎页；要改配置请重启 Neovim。

## 模板合并

| 配置 | 默认 | 说明 |
| --- | --- | --- |
| `substitute_key` | `{ "status", "created", "type" }` | 总是被模板值替换的 key。 |

这些 key 优先于 boolean/数组/标量合并规则。

## 日期和时间

| 配置 | 默认 | 说明 |
| --- | --- | --- |
| `date_format` | `"YYYY-MM-DD"` | `{{date}}` 和日记目标日期使用。 |
| `time_format` | `"HH:mm"` | `{{time}}` 使用。 |
| `timestamp_format` | `"YYYY-MM-DD HH:mm"` | `{{timestamp}}` 使用。 |

格式化是字面 token 替换：

| Token | 含义 |
| --- | --- |
| `YYYY` | 四位年 |
| `YY` | 两位年 |
| `MM` | 月 |
| `DD` | 日 |
| `HH` | 小时（24h） |
| `mm` | 分 |
| `ss` | 秒 |

无效格式不会校验或修复；未知文本原样保留。

## 示例

### 最小配置

```lua
opts = {
  vault = vim.fn.expand "~/SCH",
}
```

### vault + homepage + 自定义目录

```lua
opts = {
  vault = vim.fn.expand "~/notes",
  homepage = "Home.md",
  daily_dir = "Journal/Daily",
  templates_dir = "Journal/Templates",
  date_format = "YYYY/MM/DD",
}
```

### 关闭欢迎页，使用 Lazy 命令加载

```lua
{
  "isaccseter/simple-note.nvim",
  lazy = true,
  cmd = { "Snote" },
  opts = { vault = vim.fn.expand "~/SCH", welcome = false },
}
```

### 自定义 dashboard action

```lua
opts = {
  vault = vim.fn.expand "~/SCH",
  welcome = true,
  welcome_key = "n",
  welcome_label = "Notes",
  welcome_icon = "",
  welcome_action = "last",
}
```

`welcome_action = "last"` 打开 vault，优先最近文件。

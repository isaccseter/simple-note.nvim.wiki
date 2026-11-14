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

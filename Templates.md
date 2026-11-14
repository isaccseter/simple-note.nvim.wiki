Templates are Markdown files under `Templates/` in the vault.

```markdown
+++
type = "project"
created = {{date}}
tags = ["project"]
basename = "{{title}}"
+++

## Goal
```

- Frontmatter is TOML delimited by `+++`.
- YAML (`---` on line 1) is rejected.
- The body is ordinary Markdown.

## Variables

| Variable | Available in | Meaning |
| --- | --- | --- |
| `{{date}}` | all | Current date using `date_format`. |
| `{{date:FORMAT}}` | all | Current date using a custom token format. |
| `{{time}}` | all | Current time using `time_format`. |
| `{{time:FORMAT}}` | all | Current time using a custom token format. |
| `{{timestamp}}` | all | Current time using `timestamp_format`; no argument. |
| `{{input}}` | `basename` only (`new`, `ntemplate`, `today`, `daily`) | Input suffix/title segment. |
| `{{hinput}}` | `basename` only | `-input`, or empty when input is empty. |
| `{{uinput}}` | `basename` only | `_input`, or empty when input is empty. |
| `{{title}}` | target known | File stem. |
| `{{daily_date}}` | `today`, `daily` | Target date; literal elsewhere. |

Unknown variables and invalid forms remain as literal `{{...}}` text.

**`{{input}}` / `{{hinput}}` / `{{uinput}}` are only rendered inside `basename`.** In frontmatter or body, they remain literal text. This is intentional: `input` is a file-name concern, not a document variable.

## `basename`

`basename` is template-only metadata:

- Removed from the generated note's frontmatter.
- Controls the file name for `new`, `ntemplate`, `today`, and `daily`.
- Rendered with the same variables.
- Sanitized; final names starting with `.` are rejected.
- If absent:
  - `new` / `ntemplate` use the title, or `Untitle`
  - daily uses the target date

The current file's `basename` is retained by `:Snote template`; only the template's `basename` is metadata.

## Input

- `:Snote today morning` → input `morning`
- `:Snote daily 0 review` → input `review`
- `:Snote new "Project/Idea"` → input `Idea`
- `:Snote ntemplate project "New Project"` → input `New Project`

For `today`/`daily`, only the last path segment is used.

These values are not exposed to frontmatter/body variables; they only affect `basename`.

## Applying a template

`:Snote template <name>` modifies the current file inside the vault.

### Current file has no frontmatter

- Template has a `+++` block: create one at the top. It may contain zero keys.
- A blank line is inserted between the new block and the original content.
- Template has no block: no frontmatter is added.

### Current file has frontmatter

For each template key:

| Situation | Result |
| --- | --- |
| Missing in current | Add it before the first table header. |
| Key in `substitute_key` | Replace with template value. |
| Boolean on either side | Replace with template value. |
| Both arrays | Append template elements. |
| Current array, template scalar | Append the scalar. |
| Current scalar, template array | Convert to array, append elements. |
| Both scalars | Convert to array, append template scalar. |
| Current value complex | Skip. |
| Template value complex | Skip. |

Complex values include:

- nested arrays
- inline tables
- multi-line strings
- table headers
- dotted/quoted keys

Duplicate keys: last one wins in the parsed view.

### Body

Template body is appended after the merged file:

- If the result is non-empty and does not already end with a blank line, insert one blank line.
- Empty file/frontmatter-only file follows the same rule.
- Template body is appended verbatim after variable rendering.

### Safety

- YAML frontmatter is rejected on both sides.
- Malformed/unterminated frontmatter is rejected before changes.
- The buffer is not saved automatically; review and `:write`.
- `:Snote template` only works inside the vault.

## Examples

### Daily

```markdown
+++
type = "daily"
created = {{date}}
basename = "{{daily_date}}{{hinput}}"
+++

## What did I do today?
```

- `:Snote daily 0` → `Daily/2026-11-14.md`
- `:Snote daily 0 review` → `Daily/2026-11-14-review.md`

### Project

```markdown
+++
type = "project"
created = {{date}}
status = "active"
tags = ["project"]
basename = "{{input}}"
+++

## Next actions
```

```vim
:Snote ntemplate project "Website redesign"
```

→ `Website redesign.md` (sanitized as needed).

### Apply to existing note

```vim
:Snote template meeting
```

Existing `title`, `tags`, etc. are merged according to the table above.

---

模板是 vault 的 `Templates/` 下的 Markdown 文件。

```markdown
+++
type = "project"
created = {{date}}
tags = ["project"]
basename = "{{title}}"
+++

## Goal
```

- frontmatter 是 `+++` 包裹的 TOML。
- 首行 `---` 的 YAML 会被拒绝。
- 正文是普通 Markdown。

## 变量

| 变量 | 可用位置 | 含义 |
| --- | --- | --- |
| `{{date}}` | 全部 | 当前日期，使用 `date_format`。 |
| `{{date:格式}}` | 全部 | 当前日期，自定义 token 格式。 |
| `{{time}}` | 全部 | 当前时间，使用 `time_format`。 |
| `{{time:格式}}` | 全部 | 当前时间，自定义 token 格式。 |
| `{{timestamp}}` | 全部 | 当前时间，使用 `timestamp_format`；无参数。 |
| `{{input}}` | **仅 `basename`**（`new`/`ntemplate`/`today`/`daily`） | 输入后缀/title 段。 |
| `{{hinput}}` | **仅 `basename`** | `-input`；input 为空时为空。 |
| `{{uinput}}` | **仅 `basename`** | `_input`；input 为空时为空。 |
| `{{title}}` | 目标确定后 | 文件名主干。 |
| `{{daily_date}}` | `today`/`daily` | 目标日期；其他命令原样保留。 |

未知变量和无效形式原样保留为 `{{...}}`。

**`{{input}}` / `{{hinput}}` / `{{uinput}}` 只在 `basename` 内渲染。** 出现在 frontmatter 或正文中时，保持字面文本。这是有意的：input 是文件名关注点，不是文档字段。

## `basename`

`basename` 是模板专用元数据：

- 从生成笔记的 frontmatter 中删除。
- 决定 `new`、`ntemplate`、`today`、`daily` 的文件名。
- 用同样的变量渲染。
- 清洗；最终名以 `.` 开头会被拒绝。
- 省略时：
  - `new` / `ntemplate` 用 title，或 `Untitle`
  - 日记用目标日期

当前文件的 `basename` 在 `:Snote template` 中保留；只有模板的 `basename` 是元数据。

## Input

- `:Snote today morning` → input `morning`
- `:Snote daily 0 review` → input `review`
- `:Snote new "Project/Idea"` → input `Idea`
- `:Snote ntemplate project "New Project"` → input `New Project`

`today`/`daily` 只取最后一段路径。

这些值不会暴露给 frontmatter/正文变量，只影响 `basename`。

## 套用模板

`:Snote template <name>` 修改 vault 内的当前文件。

### 当前文件没有 frontmatter

- 模板有 `+++` 块：在顶部创建；可以为空。
- 新块和原内容之间插入一个空行。
- 模板没有块：不添加 frontmatter。

### 当前文件已有 frontmatter

对每个模板 key：

| 情况 | 结果 |
| --- | --- |
| 当前缺少 | 在第一个 table header 之前添加。 |
| 在 `substitute_key` 中 | 替换为模板值。 |
| 任一侧是 boolean | 替换为模板值。 |
| 两边都是数组 | 追加模板元素。 |
| 当前数组、模板标量 | 追加标量。 |
| 当前标量、模板数组 | 转数组，追加元素。 |
| 两边都是标量 | 转数组，追加模板标量。 |
| 当前值为复杂值 | 跳过。 |
| 模板值为复杂值 | 跳过。 |

复杂值包括：

- 嵌套数组
- 内联表
- 多行字符串
- 表头
- 点号/引号 key

重复 key：解析视图里最后一个生效。

### 正文

模板正文追加到合并后的文件：

- 结果非空且末尾不是空行时，先补一个空行。
- 空文件/只有 frontmatter 的文件同样处理。
- 模板正文在变量渲染后原样追加。

### 安全

- 两边首行是 YAML 都会拒绝。
- frontmatter 格式错误/未闭合时，在修改前中止。
- 不会自动保存；检查后 `:write`。
- `:Snote template` 只在 vault 内可用。

## 示例

### 日记

```markdown
+++
type = "daily"
created = {{date}}
basename = "{{daily_date}}{{hinput}}"
+++

## What did I do today?
```

- `:Snote daily 0` → `Daily/2026-11-14.md`
- `:Snote daily 0 review` → `Daily/2026-11-14-review.md`

### 项目

```markdown
+++
type = "project"
created = {{date}}
status = "active"
tags = ["project"]
basename = "{{input}}"
+++

## Next actions
```

```vim
:Snote ntemplate project "Website redesign"
```

→ `Website redesign.md`（按需清洗）。

### 对已有笔记套用

```vim
:Snote template meeting
```

已有 `title`、`tags` 等按上面的表合并。

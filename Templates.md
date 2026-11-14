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

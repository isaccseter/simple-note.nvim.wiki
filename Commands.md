# Commands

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

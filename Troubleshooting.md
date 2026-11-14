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

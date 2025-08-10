# Editing Primitives

- Think in _operator + motion/object + count_
- Be fluent with _indent/format, join, case, block edits, and paste control_

## Core

- Delete, Change, Yank
  - `d`, `c`, `y` - Eg: `dw`, `ci"`, `yip`

- Linewise
  - `dd`, `cc`, `yy`
  - With counting: `3dw`, `2cc`

- End-of-line - `D`, `C`
  - Notice that the `d/D` commands delete and keep you in normal mode. `c/C` are for change, so you immediately land in insert mode.

- Indent/outdent/reindent
  - `gq{motion}`
  - `>>`
  - `<<`
  - `==`
  - `=ap`
  - `gg=G`

- Case changes
  - `g~` - swap case
  - `gu` - lower
  - `gU` - upper
    Eg: `gUw`, `guap`

- Join
  - `J` - adds space when joining lines
  - `gJ` - does not add space

- Replace
  - `r{char}` - replace single character at cursor
  - `R` - start to overwrite forward as you ty- pe

- Filter through shell
  - `!{motion} <shell-cmd>`. Eg: to sort lines in paragraph, `!ip sort`

## Paste Control

- `p` - paste after
- `P` - paste before
- Given register `0`
  - `"0p` - paste from register
  - `"0P` - paste before from register
- Throwaway deletes
  - `"_dw`, `"_dd` - Will not clobber yanks

## Visual-block Column Edits

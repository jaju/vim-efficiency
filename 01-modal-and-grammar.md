# Modal Editing; Grammar

- Live in `normal` mode
- Think in `operator` + `motion` + `text-object` + `count`
- Exploit `.` repeat to batch edits

## Core Grammar

### Modes

- Normal
- Insert (`i, I, a, A, o, O, s, S`)
- Visual (`v, V, Ctrl-V`)
- Command (`:`)

### Counts

Applied as prefix _before_ operator or motion.
Examples

- `3dw` == `d3w`
- `5w`

### Operators

- `d` - delete
- `c` - change
- `y` - yank (aka, copy)
- `g~` - swapcase
- `gu/gU` - change case
- `>/</=` - indent/format
- `!` - filter

### Motions

- Words - `w`, `b`, `e`
- Words - `w`, `b`, `e`
- Line start/end - `0`, `^`, `$`
- Find char - `f`, `t`, `F`, `T`. Repeat in: same direction -> `;`, opposite direction -> `,`

### Text-objects

- `iw`, `aw` - in/around word
- `i"`, `a"` - in/around quoted text
- `ip`, `ap` - in/around paragraph
- `i)`, `a)` - in/around parens

### Repeat/Undo

- `.` - repeats the last change
- `u` - undo
- `<C-r>` - redo

### Put

- `p`, `P` - put before/after

### Selections

- `v` - char
- `V` - line
- `<C-v>` - block

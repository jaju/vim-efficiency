# Search and Substitute

## Core Search

- Find
  - `/{pattern}` - search pattern forward
  - `?{pattern}` - search pattern backward
- Move on Find
  - `n` - move to the next match, forward
  - `N` - backward
- Find word under cursor
  - `*` - forward, whole word
  - `#` - backward
  - `g*` - forward, the current word, but found anywhere even as a substring
  - `g#` - backward
  - Scales to _visual_ mode too - so, you can search for phrases similary.

## Substitute

Powerful for substituting by matching regular expressions, and acting conditionally.

Syntax (command mode)

```text
:[range]s/{pattern}/{replacement}/[flags]
```

- Flags
  - `g` - global (all)
  - `c` - confirm before each substitution
  - `i` - case insensitive match
  - `I` - case sensitive match

- Regexes
  - `%s/\<old\>/new/gc` - word bounday - matches exact word (and not substring)
  - `%s#/old/path#/new/path#g` - alternate delimiter. When you want to use `/` in the expression.

- Surgical edits
  `cgn<replacement>` - Edits the current selection, and then you can repeat with `.` for each, or skip with `n`
  - Goes without saying, use other edits (like `d` for delete)

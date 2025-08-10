# Motions and Text Objects

The key theme is - _speed_.

## Core Motions

### Words vs WORDS

- `w`, `b`, `e`, `ge` - punctuation-aware motion
- `W`, `B`, `E`, `gE` - space-delimited word motion

### Line

- `0` - start of line
- `^` - first non-blank
- `$` - end
- `g_` - last nonblank

### Screen vs File-lines

- `j`, `k` - down/up
- `gj`, `gk` - screen-lines. Note: you may not see the difference depending on whether you use any packaged configuration. Could be because of

```vimscript
nnoremap j gj
nnoremap k gk
```

- `g0`, `g$` - beginning/end of screen line.

### Find/Till (line-local)

- `f{char}`, `t{char}` - forward
- `F{char}`, `T{char}` - back
- `;` - repeat
- `,` - reverse

### Pairs & Structure

- `%` match pair
- `[[`, `]]` - to prev/next function/section (C-like)
  - `[{`, `]}` - to unmatched brace scope

### Big Jumps

- `gg` - top
- `G` - bottom
- `{count}G` - go to line N
- `H`, `M`, `L` - high/mid/low of screen

## Text Objects

Tip: Objects work in operator-pending and visual commands - `ci"`, `vi)` etc.

### Words

- `iw`, `aw` - in/around word
- `iW`, `aW` - in/around space-delimited word

### Quotes

- `i"`, `a"`, `i'`, `a'` - in/around double- and single-quoted texts

### Pairs

- `i)`, `a)` - in/around parens
  - `i]`, `a]`
  - `i}`, `a}`
  - `i>`, `a>`

### Blocks

- `ip`, `ap` - in/around paragraphs
- `is`, `as` - in/around sentences

## Treesitter Text Objects

### Functions

- `af`, `if` - in/around functions
- `ac`, `ic` - in/around classes
- `aa`, `ia` - in/around arguments to functions

```python
# Select
# - function body with `vif`
# - entire function with `vaf`
def foo(x):
  print(f"We have a winner: {x}")

# Select
# - class inner body with `vic`
# - entire class with `vac`
# - Note: can use function text-object selectors in classes too.
class Bar:
  def __init__():
    pass

  def baz(x, y, z):
    print(f"Class-ic! We have a winners: {x}, {y} and {z}")
```

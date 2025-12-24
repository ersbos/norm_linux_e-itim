# ⌨️ Vim Cheatsheet

Essential Vim commands for quick reference.

---

## 🎭 Modes

| Mode | Purpose | Enter | Exit |
|------|---------|-------|------|
| **Normal** | Navigation, commands | `Esc` | - |
| **Insert** | Typing text | `i`, `a`, `o` | `Esc` |
| **Visual** | Select text | `v`, `V`, `Ctrl+v` | `Esc` |
| **Command** | Execute commands | `:` | `Enter`/`Esc` |

> **Tip**: When in doubt, press `Esc`!

---

## 🚀 Entering Insert Mode

| Key | Action |
|-----|--------|
| `i` | Insert before cursor |
| `I` | Insert at line beginning |
| `a` | Append after cursor |
| `A` | Append at line end |
| `o` | Open line below |
| `O` | Open line above |
| `s` | Substitute character |
| `S` | Substitute line |

---

## 🧭 Navigation

### Basic Movement
```
      k           ↑
    h   l    ←       →
      j           ↓
```

### Word Movement
| Key | Movement |
|-----|----------|
| `w` | Next word start |
| `W` | Next WORD start |
| `b` | Previous word start |
| `e` | Word end |

### Line Movement
| Key | Movement |
|-----|----------|
| `0` | Line beginning |
| `^` | First non-space |
| `$` | Line end |

### File Movement
| Key | Movement |
|-----|----------|
| `gg` | File start |
| `G` | File end |
| `5G` | Go to line 5 |
| `Ctrl+f` | Page forward |
| `Ctrl+b` | Page backward |
| `H` | Screen top |
| `M` | Screen middle |
| `L` | Screen bottom |

---

## ✂️ Editing

### Delete
| Command | Action |
|---------|--------|
| `x` | Delete character |
| `dw` | Delete word |
| `dd` | Delete line |
| `d$` / `D` | Delete to line end |
| `d0` | Delete to line start |
| `dG` | Delete to file end |

### Copy (Yank) & Paste
| Command | Action |
|---------|--------|
| `yy` | Yank (copy) line |
| `yw` | Yank word |
| `y$` | Yank to line end |
| `p` | Paste after |
| `P` | Paste before |

### Change
| Command | Action |
|---------|--------|
| `cw` | Change word |
| `cc` | Change line |
| `c$` / `C` | Change to line end |
| `ci"` | Change inside quotes |
| `ci(` | Change inside parens |

### Undo/Redo
| Command | Action |
|---------|--------|
| `u` | Undo |
| `Ctrl+r` | Redo |
| `.` | Repeat last |

---

## 🔢 Multipliers

Prefix commands with numbers:

```
5dd     → Delete 5 lines
3w      → Move 3 words
10j     → Move 10 lines down
2yy     → Yank 2 lines
```

---

## 👁️ Visual Mode

| Key | Mode |
|-----|------|
| `v` | Character select |
| `V` | Line select |
| `Ctrl+v` | Block select |

After selecting:
- `d` - delete
- `y` - yank (copy)
- `>` - indent right
- `<` - indent left

---

## 🔍 Search

| Command | Action |
|---------|--------|
| `/pattern` | Search forward |
| `?pattern` | Search backward |
| `n` | Next match |
| `N` | Previous match |
| `*` | Search word under cursor |
| `#` | Search word backward |

---

## 🔄 Search & Replace

```vim
:s/old/new/      " First on line
:s/old/new/g     " All on line
:%s/old/new/g    " All in file
:%s/old/new/gc   " All with confirm
```

---

## 💾 Save & Quit

| Command | Action |
|---------|--------|
| `:w` | Save |
| `:w file` | Save as |
| `:q` | Quit |
| `:q!` | Quit without saving |
| `:wq` / `ZZ` | Save and quit |
| `:x` | Save and quit |

---

## 📁 Files

| Command | Action |
|---------|--------|
| `:e file` | Open file |
| `:e!` | Reload file |
| `:r file` | Insert file contents |
| `:bn` | Next buffer |
| `:bp` | Previous buffer |
| `:ls` | List buffers |

---

## ⚙️ Settings

```vim
:set number        " Line numbers
:set nonumber      " No line numbers
:set relativenumber
:set wrap / nowrap
:set ignorecase    " Case insensitive
:set hlsearch      " Highlight search
:syntax on         " Syntax highlighting
```

---

## 📐 Window Split

| Command | Action |
|---------|--------|
| `:sp file` | Horizontal split |
| `:vsp file` | Vertical split |
| `Ctrl+w w` | Switch window |
| `Ctrl+w h/j/k/l` | Navigate windows |
| `Ctrl+w q` | Close window |
| `Ctrl+w =` | Equal size |

---

## 🔧 Useful Commands

```vim
" Delete trailing whitespace
:%s/\s\+$//e

" Delete blank lines
:g/^$/d

" Sort lines
:sort

" Convert tabs to spaces
:set expandtab
:retab

" Show whitespace
:set list

" Spellcheck
:set spell
```

---

## 📋 Quick Reference Card

```
MODES
─────────────────────────────
Esc → Normal  i → Insert
v → Visual    : → Command

NAVIGATION
─────────────────────────────
h j k l ← ↓ ↑ →
w b     → word forward/back
gg G    → file start/end
0 $     → line start/end

EDITING
─────────────────────────────
i → insert    x → delete char
dd → del line yy → copy line
p → paste     u → undo
. → repeat

SAVE/QUIT
─────────────────────────────
:w → save    :q → quit
:wq → both   ZZ → both
:q! → force quit
```

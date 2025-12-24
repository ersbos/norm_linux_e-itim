# Module 12: Text Editors - Vi/Vim

## 🎯 Learning Objectives

By the end of this module, you will be able to:
- Understand vi/vim modes
- Navigate efficiently within files
- Insert, edit, and delete text
- Search and replace text
- Save files and exit vim
- Configure basic vim settings

## 📋 Prerequisites

- [Module 11: Software Management](../11-software-management/README.md)

---

## ✏️ Why Learn Vi/Vim?

- **Universal**: Available on every Unix/Linux system
- **Powerful**: Extremely efficient once learned
- **Lightweight**: Works over SSH, no GUI needed
- **Extensible**: Highly customizable
- **Fast**: No mouse required, fingers stay on home row

---

## 🚀 Starting Vim

```bash
# Open vim
$ vim

# Open/create a file
$ vim filename.txt

# Open at specific line
$ vim +10 filename.txt

# Open in read-only mode
$ vim -R filename.txt
$ view filename.txt
```

---

## 🎭 Understanding Modes

Vim has several modes, each with different purposes:

```
┌────────────────────────────────────────────────────┐
│                   NORMAL MODE                       │
│            (default, for navigation)                │
│                                                     │
│    i,a,o,O        ──────▶     INSERT MODE          │
│    (insert)                   (typing text)         │
│                   ◀──────     Esc                   │
│                                                     │
│    v,V,Ctrl+v     ──────▶     VISUAL MODE          │
│    (select)                   (select text)         │
│                   ◀──────     Esc                   │
│                                                     │
│    :              ──────▶     COMMAND MODE         │
│    (command)                  (ex commands)         │
│                   ◀──────     Enter/Esc            │
└────────────────────────────────────────────────────┘
```

| Mode | Purpose | Enter | Exit |
|------|---------|-------|------|
| **Normal** | Navigation, commands | `Esc` | - |
| **Insert** | Typing text | `i`, `a`, `o`, etc. | `Esc` |
| **Visual** | Select text | `v`, `V`, `Ctrl+v` | `Esc` |
| **Command** | Execute commands | `:` | `Enter` or `Esc` |

> **Pro Tip**: When in doubt, press `Esc` to return to Normal mode!

---

## 🔤 Entering Insert Mode

From Normal mode, these keys enter Insert mode:

| Key | Action |
|-----|--------|
| `i` | Insert before cursor |
| `I` | Insert at beginning of line |
| `a` | Append after cursor |
| `A` | Append at end of line |
| `o` | Open new line below |
| `O` | Open new line above |
| `s` | Substitute character |
| `S` | Substitute entire line |

```
Press i → type your text → Press Esc
```

---

## 🧭 Navigation (Normal Mode)

### Basic Movement

| Key | Movement |
|-----|----------|
| `h` | Left (←) |
| `j` | Down (↓) |
| `k` | Up (↑) |
| `l` | Right (→) |

**Memory trick**: `j` looks like a down arrow!

### Word Movement

| Key | Movement |
|-----|----------|
| `w` | Next word (beginning) |
| `W` | Next WORD (whitespace separated) |
| `b` | Previous word (beginning) |
| `B` | Previous WORD |
| `e` | End of word |
| `E` | End of WORD |

### Line Movement

| Key | Movement |
|-----|----------|
| `0` | Beginning of line |
| `^` | First non-whitespace character |
| `$` | End of line |
| `+` | First character of next line |
| `-` | First character of previous line |

### Screen Movement

| Key | Movement |
|-----|----------|
| `H` | Top of screen (High) |
| `M` | Middle of screen |
| `L` | Bottom of screen (Low) |
| `Ctrl+f` | Page forward (down) |
| `Ctrl+b` | Page backward (up) |
| `Ctrl+d` | Half page down |
| `Ctrl+u` | Half page up |

### File Movement

| Key | Movement |
|-----|----------|
| `gg` | Beginning of file |
| `G` | End of file |
| `5G` or `:5` | Go to line 5 |
| `50%` | Go to 50% of file |

---

## ✂️ Editing Commands (Normal Mode)

### Delete

| Command | Action |
|---------|--------|
| `x` | Delete character under cursor |
| `X` | Delete character before cursor |
| `dw` | Delete word |
| `dd` | Delete entire line |
| `d$` or `D` | Delete to end of line |
| `d0` | Delete to beginning of line |
| `dG` | Delete to end of file |
| `dgg` | Delete to beginning of file |

### Change (Delete + Insert)

| Command | Action |
|---------|--------|
| `cw` | Change word |
| `cc` | Change entire line |
| `c$` or `C` | Change to end of line |
| `ci"` | Change inside quotes |
| `ci(` | Change inside parentheses |

### Copy (Yank) and Paste

| Command | Action |
|---------|--------|
| `yy` | Yank (copy) line |
| `yw` | Yank word |
| `y$` | Yank to end of line |
| `p` | Paste after cursor |
| `P` | Paste before cursor |

### Undo and Redo

| Command | Action |
|---------|--------|
| `u` | Undo |
| `Ctrl+r` | Redo |
| `.` | Repeat last command |

### Numbers as Multipliers

```bash
5dd     # Delete 5 lines
3w      # Move 3 words forward
10j     # Move 10 lines down
2yy     # Yank 2 lines
3p      # Paste 3 times
```

---

## 👁️ Visual Mode (Selection)

| Key | Mode |
|-----|------|
| `v` | Character-wise visual |
| `V` | Line-wise visual |
| `Ctrl+v` | Block (column) visual |

### After selecting:

| Key | Action |
|-----|--------|
| `d` | Delete selection |
| `y` | Yank (copy) selection |
| `c` | Change selection |
| `>` | Indent right |
| `<` | Indent left |
| `~` | Toggle case |
| `:` | Apply command to selection |

---

## 🔍 Search and Replace

### Searching

| Command | Action |
|---------|--------|
| `/pattern` | Search forward |
| `?pattern` | Search backward |
| `n` | Next match |
| `N` | Previous match |
| `*` | Search word under cursor (forward) |
| `#` | Search word under cursor (backward) |

```bash
/hello      # Search for "hello" forward
?hello      # Search for "hello" backward
/\cerror    # Case-insensitive search
/error\c    # Same thing
```

### Replace (Substitute)

**Syntax**: `:[range]s/old/new/[flags]`

| Command | Action |
|---------|--------|
| `:s/old/new/` | Replace first on current line |
| `:s/old/new/g` | Replace all on current line |
| `:%s/old/new/g` | Replace all in file |
| `:%s/old/new/gc` | Replace all with confirm |
| `:5,10s/old/new/g` | Replace in lines 5-10 |

**Flags:**
- `g` - Global (all occurrences on line)
- `c` - Confirm each replacement
- `i` - Case insensitive

```bash
:%s/hello/world/g      # Replace all "hello" with "world"
:%s/hello/world/gc     # Confirm each replacement
:%s/\<hello\>/world/g  # Whole word only
```

---

## 💾 Saving and Quitting

### Command Mode (`:`)

| Command | Action |
|---------|--------|
| `:w` | Write (save) |
| `:w filename` | Save as filename |
| `:q` | Quit (fails if unsaved changes) |
| `:q!` | Quit without saving |
| `:wq` or `:x` or `ZZ` | Save and quit |
| `:wq!` | Force save and quit |
| `:e filename` | Open another file |
| `:e!` | Reload current file (discard changes) |

### Normal Mode Shortcuts

| Key | Action |
|-----|--------|
| `ZZ` | Save and quit (same as :wq) |
| `ZQ` | Quit without saving (same as :q!) |

---

## ⚙️ Configuration

### Temporary Settings (Command Mode)

```vim
:set number          " Show line numbers
:set nonumber        " Hide line numbers
:set relativenumber  " Relative line numbers
:set wrap            " Wrap long lines
:set nowrap          " Don't wrap
:set ignorecase      " Case-insensitive search
:set smartcase       " Smart case search
:set hlsearch        " Highlight search
:set incsearch       " Incremental search
:set tabstop=4       " Tab width
:set expandtab       " Use spaces instead of tabs
:set autoindent      " Auto indent
:syntax on           " Syntax highlighting
```

### Permanent Configuration (~/.vimrc)

Create or edit `~/.vimrc`:

```vim
" Basic settings
set number              " Show line numbers
set relativenumber      " Relative numbers
set cursorline          " Highlight current line
set showmatch           " Highlight matching brackets
set wildmenu            " Command autocomplete

" Indentation
set tabstop=4           " Tab = 4 spaces
set shiftwidth=4        " Indent = 4 spaces
set expandtab           " Use spaces, not tabs
set autoindent          " Auto indent

" Search
set ignorecase          " Case insensitive
set smartcase           " Unless uppercase used
set hlsearch            " Highlight results
set incsearch           " Search as you type

" Appearance
syntax on               " Syntax highlighting
set background=dark     " Dark background
colorscheme desert      " Color scheme

" Usability
set mouse=a             " Enable mouse
set clipboard=unnamed   " Use system clipboard
```

---

## 📊 Quick Reference

### Essential Commands

| Mode | Command | Action |
|------|---------|--------|
| Normal | `i` | Insert mode |
| Normal | `Esc` | Normal mode |
| Normal | `dd` | Delete line |
| Normal | `yy` | Copy line |
| Normal | `p` | Paste |
| Normal | `u` | Undo |
| Normal | `/text` | Search |
| Command | `:w` | Save |
| Command | `:q` | Quit |
| Command | `:wq` | Save and quit |

---

## 📝 Summary

- ✅ Vim has modes: Normal, Insert, Visual, Command
- ✅ `Esc` always returns to Normal mode
- ✅ `i` to insert, `Esc` to stop
- ✅ `dd` deletes line, `yy` copies, `p` pastes
- ✅ `/pattern` searches, `n/N` navigate matches
- ✅ `:%s/old/new/g` replaces all
- ✅ `:wq` saves and quits

---

## 🏋️ Practice Exercises

1. **Basic editing:**
   ```bash
   vim practice.txt
   # Press i, type some text
   # Press Esc
   # Press :wq to save
   ```

2. **Navigation practice:**
   ```bash
   vim /etc/passwd
   # gg - go to top
   # G - go to bottom  
   # 10G - go to line 10
   # /root - search for root
   # :q - quit
   ```

3. **Editing practice:**
   ```bash
   vim test.txt
   # Type several lines (i, Enter, text, Esc)
   # dd - delete a line
   # yy then p - copy and paste
   # u - undo
   # :wq - save and quit
   ```

4. **Search and replace:**
   ```bash
   vim test.txt
   # :%s/old/new/g
   # :%s/old/new/gc (with confirmation)
   ```

5. **Configure vim:**
   ```bash
   vim ~/.vimrc
   # Add: set number
   # Add: syntax on
   # :wq
   # vim test.txt - see line numbers!
   ```

---

## ➡️ Next Steps

Continue to [Module 13: Shell Scripting](../13-shell-scripting/README.md) to learn how to automate tasks with bash scripts.

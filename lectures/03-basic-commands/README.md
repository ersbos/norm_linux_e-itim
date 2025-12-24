# Module 03: Basic Commands

## 🎯 Learning Objectives

By the end of this module, you will be able to:
- Navigate the filesystem using `cd`, `pwd`, and `ls`
- Get help with commands using `man` and `--help`
- Use command history to work efficiently
- Understand command structure (command, options, arguments)
- Know essential system information commands

## 📋 Prerequisites

- [Module 01: Introduction to Linux](../01-introduction/README.md)
- [Module 02: Directory Structure](../02-directory-structure/README.md)

---

## 🔧 Understanding Command Structure

Linux commands follow a consistent pattern:

```bash
command [options] [arguments]
```

| Part | Description | Example |
|------|-------------|---------|
| **command** | The program to run | `ls` |
| **options** | Modify behavior (start with `-` or `--`) | `-l`, `--all` |
| **arguments** | What to act upon | `/home`, `file.txt` |

```bash
# Examples
ls                     # command only
ls -l                  # command + option
ls /home               # command + argument
ls -la /home           # command + options + argument
```

### Option Formats

```bash
# Short options (single dash, single letter)
ls -l
ls -a
ls -la                 # Combined short options

# Long options (double dash, full word)
ls --all
ls --long

# Options with values
grep -n 5 pattern file
grep --max-count=5 pattern file
```

---

## 📍 Navigation Commands

### `pwd` - Print Working Directory

Shows your current location in the filesystem.

**Syntax:**
```bash
pwd [options]
```

**Example:**
```bash
$ pwd
/home/alice/Documents
```

| Option | Description |
|--------|-------------|
| `-L` | Display logical path (follows symlinks) - default |
| `-P` | Display physical path (resolves symlinks) |

---

### `cd` - Change Directory

Navigate to a different directory.

**Syntax:**
```bash
cd [directory]
```

**Examples:**
```bash
# Go to a specific directory (absolute path)
$ cd /var/log

# Go to a subdirectory (relative path)
$ cd Documents

# Go to home directory
$ cd
$ cd ~

# Go to parent directory
$ cd ..

# Go to previous directory
$ cd -
/home/alice/Documents    # Shows where you went

# Go up multiple levels
$ cd ../../..
```

**Navigation Shortcuts:**

| Command | Destination |
|---------|-------------|
| `cd` or `cd ~` | Home directory |
| `cd ..` | Parent directory |
| `cd ../..` | Two directories up |
| `cd -` | Previous directory |
| `cd /` | Root directory |

> **Note**: `cd` without arguments takes you home, just like `cd ~`

---

### `ls` - List Directory Contents

The most frequently used command! Lists files and directories.

**Syntax:**
```bash
ls [options] [directory]
```

**Basic Examples:**
```bash
# List current directory
$ ls
Desktop  Documents  Downloads  file.txt

# List specific directory
$ ls /etc
acpi  apt  bash.bashrc  ...

# List home directory
$ ls ~
Desktop  Documents  Downloads
```

**Common Options:**

| Option | Long Form | Description |
|--------|-----------|-------------|
| `-l` | `--long` | Long format (detailed info) |
| `-a` | `--all` | Show hidden files (starting with `.`) |
| `-h` | `--human-readable` | Human-readable sizes (KB, MB) |
| `-R` | `--recursive` | List subdirectories recursively |
| `-t` | | Sort by modification time |
| `-r` | `--reverse` | Reverse sort order |
| `-S` | | Sort by size |
| `-d` | `--directory` | List directories themselves, not contents |

**Detailed Examples:**

```bash
# Long format
$ ls -l
total 8
drwxr-xr-x 2 alice users 4096 Jan 15 10:30 Documents
-rw-r--r-- 1 alice users  512 Jan 15 09:00 file.txt

# Understanding ls -l output:
# drwxr-xr-x  2  alice  users  4096  Jan 15 10:30  Documents
# │├─┬──┬──┤  │   │      │      │       │            │
# ││ │  │  │  │   │      │      │       │            └── Name
# ││ │  │  │  │   │      │      │       └── Modification date
# ││ │  │  │  │   │      │      └── Size in bytes
# ││ │  │  │  │   │      └── Group owner
# ││ │  │  │  │   └── Owner
# ││ │  │  │  └── Number of hard links
# ││ │  │  └── Others permissions
# ││ │  └── Group permissions
# ││ └── Owner permissions
# │└── File type (d=directory, -=file, l=link)
```

```bash
# Show hidden files
$ ls -a
.  ..  .bashrc  .config  Documents  file.txt

# Human-readable sizes
$ ls -lh
total 1.5M
-rw-r--r-- 1 alice users 1.5M Jan 15 10:30 video.mp4

# Combine options (all common combinations)
$ ls -la          # Long format + hidden files
$ ls -lah         # Long + hidden + human sizes
$ ls -ltr         # Long + time sorted + reversed (oldest first)
$ ls -lS          # Long + sorted by size (largest first)
```

---

## ℹ️ Information Commands

### `whoami` - Display Current User

Shows the username you're logged in as.

```bash
$ whoami
alice
```

---

### `id` - User Identity

Shows user and group IDs.

```bash
$ id
uid=1000(alice) gid=1000(alice) groups=1000(alice),27(sudo),100(users)
```

---

### `hostname` - System Name

Displays or sets the system's hostname.

```bash
$ hostname
mycomputer

$ hostname -I      # Show IP addresses
192.168.1.100
```

---

### `uname` - System Information

Displays system information.

**Syntax:**
```bash
uname [options]
```

| Option | Description |
|--------|-------------|
| `-a` | All information |
| `-s` | Kernel name |
| `-r` | Kernel release |
| `-m` | Machine hardware |
| `-o` | Operating system |

```bash
$ uname -a
Linux mycomputer 5.15.0-56-generic #62-Ubuntu SMP x86_64 GNU/Linux

$ uname -r
5.15.0-56-generic

$ uname -m
x86_64
```

---

### `date` - Display Date/Time

Shows or sets the system date and time.

```bash
$ date
Mon Jan 15 14:30:00 UTC 2024

$ date +"%Y-%m-%d"
2024-01-15

$ date +"%H:%M:%S"
14:30:00
```

---

### `uptime` - System Uptime

Shows how long the system has been running.

```bash
$ uptime
14:30:00 up 5 days, 3:45, 2 users, load average: 0.15, 0.10, 0.05
```

---

### `clear` - Clear Screen

Clears the terminal screen.

```bash
$ clear
```

> **Tip**: You can also use `Ctrl+L` as a shortcut!

---

## 📚 Getting Help

### `man` - Manual Pages

The most comprehensive help system. Shows detailed documentation.

**Syntax:**
```bash
man [command]
```

```bash
$ man ls
# Displays the full manual for ls

# Navigation within man pages:
# Space/PgDn  - Next page
# b/PgUp      - Previous page
# /pattern    - Search forward
# n           - Next search result
# q           - Quit
```

**Man page sections:**

| Section | Content |
|---------|---------|
| 1 | User commands |
| 2 | System calls |
| 3 | C library functions |
| 4 | Special files |
| 5 | File formats |
| 8 | System administration |

```bash
# Access specific section
$ man 5 passwd      # passwd file format, not the command
```

---

### `--help` Option

Most commands support `--help` for quick reference.

```bash
$ ls --help
Usage: ls [OPTION]... [FILE]...
List information about the FILEs...

$ cp --help
$ mkdir --help
```

---

### `whatis` - One-line Description

Quick one-line description of a command.

```bash
$ whatis ls
ls (1) - list directory contents

$ whatis cp
cp (1) - copy files and directories
```

---

### `which` - Command Location

Shows where a command is located.

```bash
$ which ls
/usr/bin/ls

$ which python3
/usr/bin/python3
```

---

### `type` - Command Type

Shows what type of command it is.

```bash
$ type ls
ls is aliased to 'ls --color=auto'

$ type cd
cd is a shell builtin

$ type python3
python3 is /usr/bin/python3
```

---

## ⏰ Command History

Bash keeps a history of your commands.

### `history` - View Command History

```bash
$ history
1  cd /var/log
2  ls -la
3  cat syslog
4  cd ~
5  pwd
```

### History Shortcuts

| Shortcut | Action |
|----------|--------|
| `↑` / `↓` | Navigate previous/next command |
| `!!` | Repeat last command |
| `!n` | Run command number n from history |
| `!-n` | Run nth previous command |
| `!string` | Run last command starting with string |
| `Ctrl+R` | Reverse search history |

```bash
$ !ls        # Run last command starting with 'ls'
$ !!         # Repeat last command
$ !5         # Run command #5 from history

# Search history interactively
$ Ctrl+R
(reverse-i-search)`ls': ls -la /var/log
```

---

## ⌨️ Useful Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `Ctrl+C` | Cancel current command |
| `Ctrl+D` | Exit shell / EOF |
| `Ctrl+L` | Clear screen |
| `Ctrl+A` | Move to beginning of line |
| `Ctrl+E` | Move to end of line |
| `Ctrl+U` | Clear line from cursor to beginning |
| `Ctrl+K` | Clear line from cursor to end |
| `Ctrl+W` | Delete word before cursor |
| `Tab` | Auto-complete |
| `Tab Tab` | Show all completions |

---

## 📝 Summary

- ✅ Commands follow: `command [options] [arguments]`
- ✅ `pwd` shows current directory, `cd` changes it, `ls` lists contents
- ✅ `ls -la` is the most useful combination for detailed listings
- ✅ Use `man command` for detailed help, `--help` for quick reference
- ✅ Command history saves time - use `↑`, `!!`, and `Ctrl+R`
- ✅ Tab completion is your friend - use it constantly!

---

## 🏋️ Practice Exercises

1. **Basic Navigation:**
   ```bash
   cd /
   ls
   cd /var/log
   pwd
   cd ~
   pwd
   ```

2. **Explore with ls:**
   ```bash
   ls -la ~
   ls -lh /var/log
   ls -R ~/Documents
   ```

3. **Get System Information:**
   ```bash
   whoami
   hostname
   uname -a
   date
   uptime
   ```

4. **Practice Help Commands:**
   ```bash
   man ls    # Read and navigate (q to quit)
   whatis grep
   which bash
   type cd
   ```

5. **Try Tab Completion:**
   ```bash
   cd /ho[Tab]     # Should complete to /home/
   ls /etc/pas[Tab] # Should show passwd options
   ```

---

## ➡️ Next Steps

Continue to [Module 04: File Operations](../04-file-operations/README.md) to learn how to create, copy, move, and delete files.

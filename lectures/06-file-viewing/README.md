# Module 06: File Viewing

## 🎯 Learning Objectives

By the end of this module, you will be able to:
- Display file contents with various commands
- Navigate through large files efficiently
- View specific portions of files
- Count lines, words, and characters
- Redirect output to files

## 📋 Prerequisites

- [Module 05: Search Commands](../05-search-commands/README.md)

---

## 📄 Displaying File Contents

### `cat` - Concatenate and Display

Displays the entire contents of one or more files.

**Syntax:**
```bash
cat [options] [file(s)]
```

**Basic Examples:**
```bash
# Display a file
$ cat file.txt
Hello World
This is line 2
End of file

# Display multiple files
$ cat file1.txt file2.txt

# Concatenate files into a new file
$ cat file1.txt file2.txt > combined.txt

# Display with line numbers
$ cat -n file.txt
     1  Hello World
     2  This is line 2
     3  End of file

# Show non-printing characters
$ cat -A file.txt
Hello World$
This is line 2$
End of file$
```

| Option | Description |
|--------|-------------|
| `-n` | Number all lines |
| `-b` | Number non-blank lines only |
| `-s` | Squeeze multiple blank lines into one |
| `-A` | Show all (tabs as ^I, line ends as $) |
| `-E` | Show $ at end of each line |
| `-T` | Show tabs as ^I |

```bash
# Number only non-blank lines
$ cat -b file.txt
     1  Hello World
     
     2  This is line 2

# Squeeze blank lines
$ cat -s file_with_blanks.txt
```

> **Note**: `cat` loads the entire file into memory. For large files, use `less` instead.

---

### `tac` - Reverse Cat

Displays file contents in reverse order (last line first).

```bash
$ cat file.txt
Line 1
Line 2
Line 3

$ tac file.txt
Line 3
Line 2
Line 1
```

---

## 📖 Paging Through Files

### `less` - Better Pager

The most powerful way to view files. Allows scrolling forward and backward.

```bash
$ less large_file.txt
```

**Navigation in less:**

| Key | Action |
|-----|--------|
| `Space` / `PgDn` / `f` | Forward one page |
| `b` / `PgUp` | Back one page |
| `↓` / `j` / `Enter` | Forward one line |
| `↑` / `k` | Back one line |
| `g` | Go to beginning |
| `G` | Go to end |
| `/pattern` | Search forward |
| `?pattern` | Search backward |
| `n` | Next search result |
| `N` | Previous search result |
| `q` | Quit |
| `h` | Help |

```bash
# Follow file updates (like tail -f)
$ less +F logfile.txt

# Start at a specific line
$ less +100 file.txt

# Start at first match of pattern
$ less +/error logfile.txt

# Show line numbers
$ less -N file.txt
```

| Option | Description |
|--------|-------------|
| `-N` | Show line numbers |
| `-S` | Don't wrap long lines |
| `-i` | Ignore case in searches |
| `-F` | Quit if file fits on screen |
| `+F` | Follow mode (like tail -f) |

---

### `more` - Simple Pager

Older, simpler pager. Can only scroll forward.

```bash
$ more file.txt
```

| Key | Action |
|-----|--------|
| `Space` | Next page |
| `Enter` | Next line |
| `q` | Quit |
| `/pattern` | Search |

> **Tip**: Prefer `less` over `more` for better navigation.

---

## 📊 Viewing Partial Files

### `head` - View Beginning

Shows the first lines of a file (default: 10 lines).

**Syntax:**
```bash
head [options] [file(s)]
```

```bash
# First 10 lines (default)
$ head file.txt

# First 5 lines
$ head -n 5 file.txt
$ head -5 file.txt

# First 100 bytes
$ head -c 100 file.txt

# First 2KB
$ head -c 2K file.txt

# Multiple files
$ head file1.txt file2.txt
==> file1.txt <==
...
==> file2.txt <==
...
```

| Option | Description |
|--------|-------------|
| `-n N` | Show first N lines |
| `-c N` | Show first N bytes |
| `-q` | Quiet (no headers for multiple files) |
| `-v` | Verbose (always show headers) |

---

### `tail` - View Ending

Shows the last lines of a file (default: 10 lines).

**Syntax:**
```bash
tail [options] [file(s)]
```

```bash
# Last 10 lines (default)
$ tail file.txt

# Last 20 lines
$ tail -n 20 file.txt
$ tail -20 file.txt

# Starting from line 50
$ tail -n +50 file.txt

# Last 100 bytes
$ tail -c 100 file.txt

# Follow file in real-time (great for logs!)
$ tail -f /var/log/syslog
[waits for new lines and displays them...]

# Follow and retry if file doesn't exist yet
$ tail -F /var/log/app.log
```

| Option | Description |
|--------|-------------|
| `-n N` | Show last N lines |
| `-n +N` | Start from line N |
| `-c N` | Show last N bytes |
| `-f` | Follow (watch for new lines) |
| `-F` | Follow + retry (useful for rotating logs) |

```bash
# Common pattern: watch log files
$ tail -f /var/log/syslog

# Watch multiple files
$ tail -f log1.txt log2.txt

# Last 100 lines, then follow
$ tail -100f app.log
```

---

## 📊 Counting: `wc`

Counts lines, words, and characters in files.

**Syntax:**
```bash
wc [options] [file(s)]
```

```bash
# All counts (lines, words, characters)
$ wc file.txt
  100   450  3200 file.txt
#  |     |    |     |
# lines words chars filename

# Lines only
$ wc -l file.txt
100 file.txt

# Words only
$ wc -w file.txt
450 file.txt

# Characters only
$ wc -c file.txt
3200 file.txt

# Multiple files with total
$ wc *.txt
  100   450  3200 file1.txt
  200   900  6400 file2.txt
  300  1350  9600 total
```

| Option | Description |
|--------|-------------|
| `-l` | Count lines |
| `-w` | Count words |
| `-c` | Count bytes |
| `-m` | Count characters (different for multi-byte chars) |
| `-L` | Length of longest line |

```bash
# Count files in directory
$ ls | wc -l
25

# Count lines of code
$ find . -name "*.py" -exec cat {} \; | wc -l
1500

# Count unique lines
$ sort file.txt | uniq | wc -l
```

---

## 📝 Displaying Text: `echo`

Prints text to the terminal.

**Syntax:**
```bash
echo [options] [string]
```

```bash
# Simple text
$ echo "Hello World"
Hello World

# Variables
$ echo $HOME
/home/alice

$ echo "My home is $HOME"
My home is /home/alice

# Prevent variable expansion
$ echo 'My home is $HOME'
My home is $HOME

# New line and tabs
$ echo -e "Line1\nLine2\tTabbed"
Line1
Line2   Tabbed

# No trailing newline
$ echo -n "Same line: "
Same line: $

# Useful combinations
$ echo "Current directory: $(pwd)"
Current directory: /home/alice
```

| Option | Description |
|--------|-------------|
| `-n` | No trailing newline |
| `-e` | Enable escape sequences (\n, \t, etc.) |

---

## 📤 Output Redirection

### Writing to Files

```bash
# Write (overwrite) to file
$ echo "Hello" > file.txt

# Append to file
$ echo "World" >> file.txt

# Cat output of command to file
$ cat file1.txt file2.txt > combined.txt

# Copy first 10 lines to new file
$ head -10 original.txt > first10.txt
```

### Understanding Redirection

| Operator | Description | Example |
|----------|-------------|---------|
| `>` | Redirect stdout (overwrite) | `ls > files.txt` |
| `>>` | Redirect stdout (append) | `echo "log" >> log.txt` |
| `2>` | Redirect stderr | `cmd 2> errors.txt` |
| `2>>` | Redirect stderr (append) | `cmd 2>> errors.txt` |
| `&>` | Redirect both stdout and stderr | `cmd &> output.txt` |
| `<` | Redirect stdin | `wc -l < file.txt` |

```bash
# Overwrite file with command output
$ ls -la > listing.txt

# Append to file
$ date >> logfile.txt

# Redirect errors to file
$ find / -name "*.conf" 2> errors.txt

# Redirect errors to /dev/null (discard)
$ find / -name "*.conf" 2>/dev/null

# Redirect both output and errors
$ command &> all_output.txt

# Separate stdout and stderr
$ command > output.txt 2> errors.txt
```

---

## 🔧 The `tee` Command

Reads from stdin and writes to both stdout and files.

```bash
# Write to file AND display on screen
$ ls -la | tee listing.txt
total 20
drwxr-xr-x 2 alice ...
...

# Append instead of overwrite
$ date | tee -a logfile.txt

# Write to multiple files
$ echo "message" | tee file1.txt file2.txt file3.txt
```

---

## 📊 Quick Reference

| Command | Purpose | Example |
|---------|---------|---------|
| `cat` | Display entire file | `cat file.txt` |
| `tac` | Display file reversed | `tac file.txt` |
| `less` | Page through file | `less file.txt` |
| `more` | Simple pager | `more file.txt` |
| `head` | First N lines | `head -20 file.txt` |
| `tail` | Last N lines | `tail -20 file.txt` |
| `tail -f` | Follow file updates | `tail -f log.txt` |
| `wc` | Count lines/words/chars | `wc -l file.txt` |
| `echo` | Print text | `echo "Hello"` |
| `>` | Redirect (overwrite) | `ls > files.txt` |
| `>>` | Redirect (append) | `echo >> log.txt` |

---

## 📝 Summary

- ✅ `cat` displays entire files, `tac` displays them reversed
- ✅ `less` is the best pager for navigating large files
- ✅ `head -n N` shows first N lines, `tail -n N` shows last N
- ✅ `tail -f` follows log files in real-time
- ✅ `wc -l` counts lines, `-w` words, `-c` characters
- ✅ `>` overwrites files, `>>` appends to them
- ✅ `2>` redirects errors, `&>` redirects everything

---

## 🏋️ Practice Exercises

1. **Explore files with cat:**
   ```bash
   cat /etc/hostname
   cat -n /etc/passwd | head -5
   ```

2. **Practice with less:**
   ```bash
   less /var/log/syslog
   # Press g, G, /, q to navigate
   ```

3. **Use head and tail:**
   ```bash
   head -5 /etc/passwd
   tail -5 /etc/passwd
   head -20 file.txt | tail -5  # Lines 16-20
   ```

4. **Count with wc:**
   ```bash
   wc -l /etc/passwd
   ls /bin | wc -l
   cat *.txt | wc -w
   ```

5. **Practice redirection:**
   ```bash
   ls -la > listing.txt
   cat listing.txt
   echo "New entry" >> listing.txt
   date >> listing.txt
   cat listing.txt
   ```

6. **Follow a log file:**
   ```bash
   # In one terminal:
   tail -f ~/test.log
   
   # In another terminal:
   echo "Log entry 1" >> ~/test.log
   echo "Log entry 2" >> ~/test.log
   ```

---

## ➡️ Next Steps

Continue to [Module 07: File Permissions](../07-file-permissions/README.md) to learn how to control access to files and directories.

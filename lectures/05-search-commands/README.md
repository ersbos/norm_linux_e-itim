# Module 05: Search Commands

## 🎯 Learning Objectives

By the end of this module, you will be able to:
- Search for text within files using `grep`
- Find files by name, type, and other criteria using `find`
- Use `locate` for fast file searches
- Combine search commands for powerful queries
- Master essential search patterns

## 📋 Prerequisites

- [Module 04: File Operations](../04-file-operations/README.md)

---

## 🔍 Searching Within Files: `grep`

`grep` searches for patterns in files and displays matching lines. Stands for **G**lobal **R**egular **E**xpression **P**rint.

### Basic Syntax

```bash
grep [options] pattern [file(s)]
```

### Basic Examples

```bash
# Search for word in a file
$ grep "error" logfile.txt
[ERROR] Connection failed
[ERROR] Timeout occurred

# Search in multiple files
$ grep "TODO" *.py
main.py:# TODO: Add error handling
utils.py:# TODO: Optimize this function

# Search for exact word (not substrings)
$ grep -w "error" logfile.txt

# Case-insensitive search
$ grep -i "error" logfile.txt
[ERROR] Connection failed
[error] Warning msg
[Error] Retry needed
```

### Common Options

| Option | Description |
|--------|-------------|
| `-i` | Case-insensitive search |
| `-v` | Invert match (show non-matching lines) |
| `-n` | Show line numbers |
| `-c` | Count matching lines |
| `-l` | Show only filenames with matches |
| `-L` | Show only filenames without matches |
| `-r` | Recursive search in directories |
| `-w` | Match whole words only |
| `-x` | Match whole lines only |
| `-A n` | Show n lines after match |
| `-B n` | Show n lines before match |
| `-C n` | Show n lines before and after (context) |

### Practical Examples

```bash
# Show line numbers
$ grep -n "function" script.py
15:def function_one():
38:def function_two():

# Count occurrences
$ grep -c "error" *.log
app.log:12
system.log:5

# Recursive search in all subdirectories
$ grep -r "password" /etc/
/etc/login.defs:# ENCRYPT_METHOD specifies the method...

# Show context around matches
$ grep -C 2 "error" logfile.txt
line before
another line
[ERROR] Something failed   <- match
line after
another line

# Find lines NOT containing pattern
$ grep -v "#" config.txt    # Exclude comments

# Show only matching filenames
$ grep -l "main" *.c
program.c
test.c
```

### Combining grep with Pipes

```bash
# Search in command output
$ history | grep "ssh"
104 ssh user@server
156 ssh -i key.pem user@aws

# Filter process list
$ ps aux | grep "python"
alice    1234  0.0  0.5 python3 myapp.py

# Chain multiple greps
$ cat log.txt | grep "error" | grep -v "ignore"
```

---

## 📂 Finding Files: `find`

`find` searches for files and directories based on various criteria.

### Basic Syntax

```bash
find [path] [expression]
```

### Search by Name

```bash
# Find files named exactly "config.txt"
$ find /home -name "config.txt"
/home/alice/config.txt
/home/bob/.config/config.txt

# Find files with pattern (case-sensitive)
$ find ~ -name "*.txt"
/home/alice/document.txt
/home/alice/notes.txt

# Case-insensitive search
$ find ~ -iname "*.TXT"

# Find in current directory
$ find . -name "*.log"
```

### Search by Type

| Type | Description |
|------|-------------|
| `-type f` | Regular files |
| `-type d` | Directories |
| `-type l` | Symbolic links |

```bash
# Find only directories
$ find /var -type d -name "log*"
/var/log
/var/log/apache2

# Find only files
$ find ~ -type f -name "*.py"

# Find only symbolic links
$ find /etc -type l
```

### Search by Size

| Size Suffix | Meaning |
|-------------|---------|
| `c` | Bytes |
| `k` | Kilobytes |
| `M` | Megabytes |
| `G` | Gigabytes |

```bash
# Files larger than 100MB
$ find / -type f -size +100M

# Files smaller than 10KB
$ find . -type f -size -10k

# Files exactly 1GB
$ find / -type f -size 1G

# Files between 10MB and 100MB
$ find . -type f -size +10M -size -100M
```

### Search by Time

| Option | Description |
|--------|-------------|
| `-mtime n` | Modified n days ago |
| `-atime n` | Accessed n days ago |
| `-ctime n` | Changed (metadata) n days ago |
| `-mmin n` | Modified n minutes ago |

```bash
# Modified in last 7 days
$ find . -mtime -7

# Modified more than 30 days ago
$ find . -mtime +30

# Modified exactly 1 day ago
$ find . -mtime 1

# Modified in last 60 minutes
$ find . -mmin -60

# Accessed in last 24 hours
$ find ~ -atime -1
```

### Search by Permissions

```bash
# Find files with specific permissions
$ find . -perm 644

# Find files with at least these permissions
$ find . -perm -644

# Find world-writable files
$ find / -perm -002 -type f

# Find files owned by user
$ find /home -user alice

# Find files owned by group
$ find /var -group www-data
```

### Combining Criteria

```bash
# AND (default - both conditions must be true)
$ find . -name "*.txt" -type f -mtime -7

# OR (-o)
$ find . -name "*.jpg" -o -name "*.png"

# NOT (!)
$ find . ! -name "*.tmp"

# Complex expression
$ find . \( -name "*.txt" -o -name "*.md" \) -type f -size +1k
```

### Executing Commands on Results

```bash
# Execute command on each result
$ find . -name "*.tmp" -exec rm {} \;

# Execute with confirmation
$ find . -name "*.log" -exec rm -i {} \;

# More efficient (batch execution)
$ find . -name "*.bak" -exec rm {} +

# Common uses
$ find . -name "*.txt" -exec cat {} \;    # Display all files
$ find . -name "*.sh" -exec chmod +x {} \; # Make executable
$ find . -empty -delete                     # Delete empty files
```

---

## ⚡ Fast File Search: `locate`

`locate` uses a database for instant file searches.

### Basic Usage

```bash
# Find files containing "config"
$ locate config
/etc/ssh/ssh_config
/home/alice/.bashrc

# Case-insensitive
$ locate -i README
/home/alice/project/README.md
/home/alice/project/readme.txt

# Count matches
$ locate -c "*.py"
1542

# Limit results
$ locate -l 10 "log"
```

### Updating the Database

```bash
# Update locate database (requires root)
$ sudo updatedb

# Database is usually at
/var/lib/mlocate/mlocate.db
```

### locate vs find

| Feature | `locate` | `find` |
|---------|----------|--------|
| Speed | ⚡ Very fast (uses database) | 🐢 Slower (scans filesystem) |
| Accuracy | May show deleted files | Always current |
| Criteria | Name only | Name, size, time, permissions, etc. |
| Updates | Requires `updatedb` | Real-time |

---

## 🔧 Other Search Commands

### `which` - Locate Commands

Finds the location of executables in your PATH.

```bash
$ which python3
/usr/bin/python3

$ which ls
/usr/bin/ls

# Show all matches
$ which -a python
/usr/bin/python
/usr/local/bin/python
```

### `whereis` - Locate Binary, Source, and Manual

```bash
$ whereis python
python: /usr/bin/python /usr/lib/python /usr/share/man/man1/python.1.gz

$ whereis ls
ls: /usr/bin/ls /usr/share/man/man1/ls.1.gz
```

### `type` - Command Type

```bash
$ type ls
ls is aliased to 'ls --color=auto'

$ type cd
cd is a shell builtin

$ type python3
python3 is /usr/bin/python3
```

---

## 🎯 Common Search Patterns

### Find and Delete Old Files

```bash
# Find logs older than 30 days and delete
$ find /var/log -name "*.log" -mtime +30 -delete

# Find and delete with confirmation
$ find . -name "*.tmp" -exec rm -i {} \;
```

### Find Large Files

```bash
# Find largest files
$ find / -type f -size +100M 2>/dev/null | head -20

# With sizes
$ find / -type f -size +100M -exec ls -lh {} \; 2>/dev/null
```

### Search in Specific File Types

```bash
# Search in Python files only
$ grep -r "import" --include="*.py" .

# Search excluding directories
$ grep -r "config" --exclude-dir={.git,node_modules} .

# Search only in text files
$ grep -r "error" --include="*.{txt,log,md}" .
```

### Find Duplicate Files

```bash
# Find files with same name
$ find . -name "*.jpg" | sort | uniq -d

# Find by content (requires fdupes)
$ fdupes -r .
```

---

## 📝 Summary

- ✅ `grep` searches for patterns within files
- ✅ `grep -r` searches recursively in directories
- ✅ `find` locates files by name, type, size, time, and more
- ✅ `find -exec` runs commands on found files
- ✅ `locate` provides fast database-based searches
- ✅ `which`, `whereis`, `type` find command locations
- ✅ Combine tools with pipes for powerful queries

---

## 🏋️ Practice Exercises

1. **Practice grep:**
   ```bash
   # Create a test file
   echo -e "Hello World\nHello Linux\nGoodbye World" > test.txt
   
   grep "Hello" test.txt
   grep -n "World" test.txt
   grep -i "hello" test.txt
   grep -v "Hello" test.txt
   ```

2. **Find files by name:**
   ```bash
   find ~ -name "*.txt" -type f
   find /etc -name "*.conf" 2>/dev/null | head
   ```

3. **Find by size and time:**
   ```bash
   find ~ -size +10M -type f
   find ~ -mtime -7 -name "*.txt"
   ```

4. **Search in command output:**
   ```bash
   history | grep "cd"
   ls -la | grep "^d"    # Only directories
   ps aux | grep -v grep | grep "bash"
   ```

5. **Combine find with actions:**
   ```bash
   # Create test files
   touch test{1,2,3}.tmp
   
   # Find and list
   find . -name "*.tmp" -exec ls -l {} \;
   
   # Clean up
   find . -name "*.tmp" -delete
   ```

---

## ➡️ Next Steps

Continue to [Module 06: File Viewing](../06-file-viewing/README.md) to learn how to read and display file contents.

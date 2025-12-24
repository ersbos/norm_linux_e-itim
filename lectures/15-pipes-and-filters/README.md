# Module 15: Pipes and Filters

## 🎯 Learning Objectives

By the end of this module, you will be able to:
- Understand stdin, stdout, and stderr
- Use pipes to connect commands
- Master essential filter commands
- Build complex command pipelines
- Use command chaining operators

## 📋 Prerequisites

- [Module 14: Regular Expressions](../14-regular-expressions/README.md)

---

## 📊 Standard Streams

Every Linux process has three standard streams:

| Stream | Number | Default | Purpose |
|--------|--------|---------|---------|
| **stdin** | 0 | Keyboard | Input |
| **stdout** | 1 | Screen | Normal output |
| **stderr** | 2 | Screen | Error output |

```
┌──────────┐      ┌─────────┐      ┌──────────┐
│  stdin   │─────▶│ Command │─────▶│  stdout  │
│(keyboard)│      │         │─────▶│ (screen) │
└──────────┘      └─────────┘      └──────────┘
                       │                 │
                       └────────────▶ stderr
                                    (errors)
```

---

## 🔀 Redirection

### Output Redirection

```bash
# Redirect stdout to file (overwrite)
$ command > file.txt

# Redirect stdout to file (append)
$ command >> file.txt

# Redirect stderr to file
$ command 2> errors.txt

# Redirect both stdout and stderr
$ command > output.txt 2>&1
$ command &> output.txt    # Bash shortcut

# Redirect stderr to stdout
$ command 2>&1

# Discard output
$ command > /dev/null
$ command 2> /dev/null
$ command &> /dev/null
```

### Input Redirection

```bash
# Redirect file to stdin
$ command < file.txt

# Here document (multi-line input)
$ cat << EOF
Line 1
Line 2
EOF

# Here string
$ command <<< "input string"
```

---

## 🔗 Pipes

Pipes connect the stdout of one command to stdin of another:

```bash
command1 | command2 | command3
```

```
┌──────────┐      ┌──────────┐      ┌──────────┐
│ command1 │─────▶│ command2 │─────▶│ command3 │
│  stdout  │ pipe │  stdin   │ pipe │  stdin   │
└──────────┘      └──────────┘      └──────────┘
```

### Examples

```bash
# Count files in directory
$ ls | wc -l

# Find and display processes
$ ps aux | grep nginx | head -5

# Sort and show unique items
$ cat file.txt | sort | uniq

# Chain multiple filters
$ cat access.log | grep "404" | cut -d' ' -f1 | sort | uniq -c | sort -rn
```

---

## 🔧 Essential Filter Commands

### `sort` - Sort Lines

```bash
# Basic sort (alphabetical)
$ sort file.txt

# Reverse sort
$ sort -r file.txt

# Numeric sort
$ sort -n numbers.txt

# Sort by specific field
$ sort -t':' -k3 -n /etc/passwd  # Sort by UID

# Remove duplicates while sorting
$ sort -u file.txt

# Case-insensitive sort
$ sort -f file.txt
```

| Option | Description |
|--------|-------------|
| `-r` | Reverse order |
| `-n` | Numeric sort |
| `-k N` | Sort by field N |
| `-t CHAR` | Field delimiter |
| `-u` | Unique (remove duplicates) |
| `-f` | Case insensitive |
| `-h` | Human-readable numbers (1K, 2M) |

### `uniq` - Remove Duplicates

**Note**: `uniq` only removes **adjacent** duplicates. Usually used with `sort`.

```bash
# Remove duplicates (must be sorted first)
$ sort file.txt | uniq

# Count occurrences
$ sort file.txt | uniq -c

# Show only duplicates
$ sort file.txt | uniq -d

# Show only unique lines
$ sort file.txt | uniq -u

# Ignore case
$ sort file.txt | uniq -i
```

### `cut` - Extract Fields/Characters

```bash
# Extract specific characters
$ cut -c1-5 file.txt      # Characters 1-5
$ cut -c1,3,5 file.txt    # Characters 1, 3, and 5

# Extract fields (default delimiter: tab)
$ cut -f1 file.txt        # First field
$ cut -f1,3 file.txt      # Fields 1 and 3
$ cut -f2- file.txt       # From field 2 onwards

# Custom delimiter
$ cut -d':' -f1 /etc/passwd    # Usernames
$ cut -d',' -f2 data.csv       # Second CSV column
```

| Option | Description |
|--------|-------------|
| `-c` | Character positions |
| `-f` | Field numbers |
| `-d` | Delimiter (default: tab) |
| `--complement` | Invert selection |

### `tr` - Translate Characters

```bash
# Replace characters
$ echo "hello" | tr 'a-z' 'A-Z'    # HELLO

# Delete characters
$ echo "hello 123" | tr -d '0-9'   # hello 

# Squeeze repeated characters
$ echo "heeello" | tr -s 'e'       # helo

# Delete whitespace
$ cat file.txt | tr -d ' \t'

# Replace newlines with spaces
$ cat file.txt | tr '\n' ' '

# Common translations
$ tr 'a-z' 'A-Z' < file.txt       # Uppercase
$ tr 'A-Z' 'a-z' < file.txt       # Lowercase
$ tr -d '\r' < windows.txt        # Remove Windows line endings
```

### `wc` - Word Count

```bash
$ wc file.txt
  10  50  300 file.txt
# lines words bytes filename

# Specific counts
$ wc -l file.txt    # Lines only
$ wc -w file.txt    # Words only
$ wc -c file.txt    # Bytes only
$ wc -m file.txt    # Characters only

# Count files
$ ls | wc -l
```

### `tee` - Split Output

Writes to file **and** passes to stdout:

```bash
# Save and display
$ command | tee output.txt

# Append instead of overwrite
$ command | tee -a output.txt

# Write to multiple files
$ command | tee file1.txt file2.txt

# Use in pipeline
$ cat data.txt | sort | tee sorted.txt | head
```

### `head` and `tail`

```bash
# First/last n lines
$ head -n 10 file.txt
$ tail -n 10 file.txt

# Display from line n
$ tail -n +5 file.txt    # From line 5 onwards

# Follow file (real-time)
$ tail -f log.txt

# Combine for middle section
$ head -n 20 file.txt | tail -n 5    # Lines 16-20
```

---

## 🔍 More Filters

### `awk` - Pattern Scanning

```bash
# Print specific fields
$ awk '{print $1}' file.txt           # First field
$ awk '{print $1, $3}' file.txt       # First and third
$ awk '{print $NF}' file.txt          # Last field

# Custom delimiter
$ awk -F':' '{print $1}' /etc/passwd  # Usernames

# With conditions
$ awk '$3 > 100 {print $1}' file.txt  # If field 3 > 100

# Sum a column
$ awk '{sum += $1} END {print sum}' numbers.txt

# Print line numbers
$ awk '{print NR, $0}' file.txt
```

### `sed` - Stream Editor

```bash
# Substitute (replace)
$ sed 's/old/new/' file.txt           # First per line
$ sed 's/old/new/g' file.txt          # All occurrences

# Delete lines
$ sed '5d' file.txt                   # Delete line 5
$ sed '/pattern/d' file.txt           # Delete matching

# Print specific lines
$ sed -n '5p' file.txt                # Line 5 only
$ sed -n '5,10p' file.txt             # Lines 5-10

# Insert/append
$ sed '3i\New line' file.txt          # Insert before line 3
$ sed '3a\New line' file.txt          # Append after line 3
```

---

## ⛓️ Command Chaining

### Operators

| Operator | Meaning |
|----------|---------|
| `;` | Run sequentially (regardless of success) |
| `&&` | Run if previous succeeded |
| `\|\|` | Run if previous failed |

```bash
# Sequential execution
$ command1 ; command2 ; command3

# AND - run if previous succeeded
$ mkdir dir && cd dir && touch file

# OR - run if previous failed
$ command1 || echo "command1 failed"

# Combined
$ command && echo "Success" || echo "Failed"
```

---

## 📊 Practical Pipeline Examples

### Log Analysis

```bash
# Count unique IP addresses
$ cat access.log | cut -d' ' -f1 | sort | uniq -c | sort -rn | head

# Find most common errors
$ grep "ERROR" app.log | cut -d':' -f2 | sort | uniq -c | sort -rn

# Requests per hour
$ cat access.log | cut -d'[' -f2 | cut -d':' -f1-2 | sort | uniq -c
```

### System Information

```bash
# Top memory users
$ ps aux | sort -k4 -rn | head -10

# Disk usage by directory
$ du -sh */ | sort -rh | head -10

# Count processes per user
$ ps aux | awk '{print $1}' | sort | uniq -c | sort -rn
```

### Text Processing

```bash
# Word frequency
$ cat file.txt | tr -s ' ' '\n' | sort | uniq -c | sort -rn

# Remove blank lines and comments
$ cat config.txt | grep -v '^#' | grep -v '^$'

# Extract emails
$ grep -oE '[a-z]+@[a-z]+\.[a-z]+' file.txt | sort -u

# Convert CSV to columns
$ cat data.csv | column -t -s','
```

---

## 🔄 Process Substitution

Use command output as a file:

```bash
# Compare two command outputs
$ diff <(ls dir1) <(ls dir2)

# Read from multiple sources
$ paste <(cut -f1 file.txt) <(cut -f3 file.txt)
```

---

## 📊 Quick Reference

| Command | Purpose | Example |
|---------|---------|---------|
| `sort` | Sort lines | `sort -n file.txt` |
| `uniq` | Remove duplicates | `sort \| uniq -c` |
| `cut` | Extract fields | `cut -d':' -f1` |
| `tr` | Translate chars | `tr 'a-z' 'A-Z'` |
| `wc` | Count lines/words | `wc -l file.txt` |
| `tee` | Split output | `cmd \| tee file` |
| `head` | First n lines | `head -20 file.txt` |
| `tail` | Last n lines | `tail -f log.txt` |
| `awk` | Field processing | `awk '{print $1}'` |
| `sed` | Stream editing | `sed 's/old/new/g'` |

---

## 📝 Summary

- ✅ Pipes `|` connect stdout to stdin
- ✅ `>` redirects (overwrite), `>>` appends
- ✅ `2>` redirects errors, `&>` redirects all
- ✅ `sort | uniq` removes duplicates
- ✅ `cut` extracts fields, `tr` translates characters
- ✅ `awk` for field processing, `sed` for substitution
- ✅ `&&` runs on success, `||` runs on failure

---

## 🏋️ Practice Exercises

1. **Basic pipeline:**
   ```bash
   # Count files by type
   ls -la | grep "^-" | wc -l    # Regular files
   ls -la | grep "^d" | wc -l    # Directories
   ```

2. **Log analysis:**
   ```bash
   # Create sample log
   echo -e "INFO: msg1\nERROR: msg2\nINFO: msg3\nERROR: msg2" > log.txt
   
   # Count by level
   cat log.txt | cut -d':' -f1 | sort | uniq -c
   ```

3. **Text processing:**
   ```bash
   # Word frequency
   echo "the quick brown fox jumps over the lazy dog" | \
     tr ' ' '\n' | sort | uniq -c | sort -rn
   ```

4. **System analysis:**
   ```bash
   # Top 5 largest files in /var
   sudo du -ah /var 2>/dev/null | sort -rh | head -5
   ```

---

## 🎓 Conclusion

Congratulations! You've completed the Linux Fundamentals course! 🎉

### What's Next?

- Practice daily with the commands you've learned
- Explore the `man` pages for deeper understanding
- Try the exercises in the [exercises](../../exercises/) directory
- Build your own shell scripts to automate tasks
- Consider learning advanced topics like:
  - Networking commands
  - System administration
  - Docker and containerization
  - Cloud computing (AWS, GCP, Azure)

Happy learning! 🐧

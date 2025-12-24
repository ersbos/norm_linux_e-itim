# Module 14: Regular Expressions

## 🎯 Learning Objectives

By the end of this module, you will be able to:
- Understand regular expression syntax
- Use basic and extended regular expressions
- Apply regex with `grep`, `sed`, and `awk`
- Create patterns for common text matching tasks
- Use character classes and quantifiers

## 📋 Prerequisites

- [Module 13: Shell Scripting](../13-shell-scripting/README.md)

---

## 🔍 What are Regular Expressions?

**Regular expressions (regex or regexp)** are patterns used to match text. They're essential for:

- Searching text
- Validating input
- Extracting data
- Find and replace operations

---

## 📝 Basic Metacharacters

| Character | Meaning | Example |
|-----------|---------|---------|
| `.` | Any single character | `h.t` matches "hat", "hot", "hit" |
| `^` | Start of line | `^Hello` matches "Hello" at line start |
| `$` | End of line | `world$` matches "world" at line end |
| `*` | Zero or more of previous | `ab*c` matches "ac", "abc", "abbc" |
| `\` | Escape special character | `\.` matches literal "." |
| `[]` | Character class | `[aeiou]` matches any vowel |
| `[^]` | Negated character class | `[^0-9]` matches non-digits |

---

## 🔤 Character Classes

### Basic Classes

```bash
[abc]       # a, b, or c
[a-z]       # lowercase letters
[A-Z]       # uppercase letters
[0-9]       # digits
[a-zA-Z]    # any letter
[a-zA-Z0-9] # alphanumeric
[^abc]      # NOT a, b, or c
[^0-9]      # NOT a digit
```

### POSIX Character Classes

| Class | Matches |
|-------|---------|
| `[[:alpha:]]` | Letters |
| `[[:digit:]]` | Digits |
| `[[:alnum:]]` | Alphanumeric |
| `[[:space:]]` | Whitespace |
| `[[:upper:]]` | Uppercase |
| `[[:lower:]]` | Lowercase |
| `[[:punct:]]` | Punctuation |

```bash
$ grep '[[:digit:]]' file.txt    # Lines with digits
$ grep '[[:upper:]]' file.txt    # Lines with uppercase
```

---

## 🔢 Quantifiers

| Quantifier | Meaning | BRE | ERE |
|------------|---------|-----|-----|
| `*` | 0 or more | `*` | `*` |
| `+` | 1 or more | `\+` | `+` |
| `?` | 0 or 1 | `\?` | `?` |
| `{n}` | Exactly n | `\{n\}` | `{n}` |
| `{n,}` | n or more | `\{n,\}` | `{n,}` |
| `{n,m}` | Between n and m | `\{n,m\}` | `{n,m}` |

```bash
# BRE (Basic - grep default)
$ grep 'ab*c' file.txt          # ac, abc, abbc...
$ grep 'ab\+c' file.txt         # abc, abbc... (not ac)

# ERE (Extended - grep -E or egrep)
$ grep -E 'ab+c' file.txt       # abc, abbc...
$ grep -E 'ab?c' file.txt       # ac, abc
$ grep -E 'a{3}' file.txt       # aaa
$ grep -E 'a{2,4}' file.txt     # aa, aaa, aaaa
```

---

## 🔗 Anchors and Boundaries

| Anchor | Meaning |
|--------|---------|
| `^` | Start of line |
| `$` | End of line |
| `\b` | Word boundary |
| `\B` | Non-word boundary |
| `\<` | Start of word |
| `\>` | End of word |

```bash
$ grep '^Hello' file.txt        # Lines starting with "Hello"
$ grep 'world$' file.txt        # Lines ending with "world"
$ grep '^$' file.txt            # Empty lines
$ grep '^\s*$' file.txt         # Blank lines (with whitespace)
$ grep '\bword\b' file.txt      # Whole word "word"
$ grep '\<the\>' file.txt       # Word "the" (not "there")
```

---

## 🎯 Grouping and Alternation

### Grouping

```bash
# ERE syntax
$ grep -E '(ab)+' file.txt      # ab, abab, ababab...
$ grep -E '(cat|dog)' file.txt  # cat or dog
```

### Backreferences

Refer back to captured groups:

```bash
# Find repeated words
$ grep -E '\b(\w+)\s+\1\b' file.txt  # "the the", "is is"

# BRE syntax
$ grep '\(word\).*\1' file.txt       # "word" appears twice
```

---

## 🛠️ Regex with grep

### Basic grep

```bash
# Basic patterns
$ grep 'pattern' file.txt
$ grep -i 'pattern' file.txt     # Case insensitive
$ grep -v 'pattern' file.txt     # Invert match
$ grep -n 'pattern' file.txt     # Show line numbers
$ grep -c 'pattern' file.txt     # Count matches
$ grep -o 'pattern' file.txt     # Only show matches
$ grep -w 'word' file.txt        # Whole word match
```

### Extended grep

```bash
# Extended regex
$ grep -E 'pattern' file.txt
$ egrep 'pattern' file.txt       # Same as grep -E

# Examples
$ grep -E '[0-9]{3}-[0-9]{4}' file.txt    # Phone: 123-4567
$ grep -E '^[A-Z][a-z]+$' file.txt         # Capitalized words
$ grep -E 'error|warning|fail' log.txt     # Multiple patterns
```

### Practical Examples

```bash
# Email addresses (simplified)
$ grep -E '[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Z|a-z]{2,}' file.txt

# IP addresses (simplified)
$ grep -E '[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}' file.txt

# URL
$ grep -E 'https?://[^ ]+' file.txt

# Date (YYYY-MM-DD)
$ grep -E '[0-9]{4}-[0-9]{2}-[0-9]{2}' file.txt

# Blank lines
$ grep -E '^\s*$' file.txt

# Comments (lines starting with #)
$ grep -E '^\s*#' file.txt

# Non-comment lines
$ grep -Ev '^\s*#|^\s*$' file.txt
```

---

## ✏️ Regex with sed

### Basic Substitution

```bash
sed 's/pattern/replacement/' file.txt        # First match per line
sed 's/pattern/replacement/g' file.txt       # All matches
sed 's/pattern/replacement/gi' file.txt      # Case insensitive
```

### sed with Regex

```bash
# Remove leading whitespace
$ sed 's/^[[:space:]]*//' file.txt

# Remove trailing whitespace
$ sed 's/[[:space:]]*$//' file.txt

# Remove blank lines
$ sed '/^$/d' file.txt

# Delete lines matching pattern
$ sed '/pattern/d' file.txt

# Replace multiple spaces with one
$ sed 's/  */ /g' file.txt

# Add line numbers
$ sed '=' file.txt | sed 'N;s/\n/\t/'
```

### Backreferences in sed

```bash
# Swap first and last name
$ echo "John Smith" | sed 's/\(\w*\) \(\w*\)/\2, \1/'
# Output: Smith, John

# With ERE
$ echo "John Smith" | sed -E 's/(\w+) (\w+)/\2, \1/'

# Extract parts
$ echo "2024-01-15" | sed -E 's/([0-9]+)-([0-9]+)-([0-9]+)/Year: \1, Month: \2, Day: \3/'
```

---

## 📊 Regex with awk

```bash
# Lines matching pattern
$ awk '/pattern/' file.txt

# Lines NOT matching
$ awk '!/pattern/' file.txt

# Field matching
$ awk '$1 ~ /pattern/' file.txt    # First field matches
$ awk '$0 ~ /pattern/' file.txt    # Entire line matches

# Substitution
$ awk '{gsub(/old/, "new"); print}' file.txt
```

---

## 📋 Common Patterns Reference

### Validation Patterns

| Pattern | Regex |
|---------|-------|
| Email (simple) | `[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}` |
| IP Address | `[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}` |
| Phone (US) | `\(?[0-9]{3}\)?[-. ]?[0-9]{3}[-. ]?[0-9]{4}` |
| Date YYYY-MM-DD | `[0-9]{4}-[0-9]{2}-[0-9]{2}` |
| Time HH:MM | `[0-2][0-9]:[0-5][0-9]` |
| Hex Color | `#[0-9A-Fa-f]{6}` |
| URL | `https?://[^\s]+` |
| Username | `^[a-zA-Z0-9_]{3,16}$` |

### Text Processing

| Task | Pattern |
|------|---------|
| Blank lines | `^\s*$` |
| Comment lines | `^\s*#` |
| Leading spaces | `^[[:space:]]+` |
| Trailing spaces | `[[:space:]]+$` |
| Repeated words | `\b(\w+)\s+\1\b` |
| HTML tags | `<[^>]+>` |

---

## ⚠️ BRE vs ERE

| Feature | BRE (Basic) | ERE (Extended) |
|---------|-------------|----------------|
| One or more | `\+` | `+` |
| Zero or one | `\?` | `?` |
| Alternation | `\|` | `|` |
| Grouping | `\( \)` | `( )` |
| Repetition | `\{ \}` | `{ }` |
| **grep** | Default | `-E` or `egrep` |
| **sed** | Default | `-E` |

```bash
# BRE
$ grep 'ab\+c' file.txt

# ERE (same pattern)
$ grep -E 'ab+c' file.txt
```

---

## 📝 Summary

- ✅ `.` matches any character, `*` means zero or more
- ✅ `^` and `$` anchor to line start/end
- ✅ `[abc]` matches one of the characters
- ✅ `+`, `?`, `{n,m}` are quantifiers (ERE)
- ✅ `|` is alternation (or), `()` groups patterns
- ✅ Use `-E` with grep/sed for extended regex
- ✅ Backslashes escape special characters

---

## 🏋️ Practice Exercises

1. **Basic grep patterns:**
   ```bash
   # Find lines starting with "Error"
   grep '^Error' /var/log/syslog
   
   # Find lines ending with a number
   grep '[0-9]$' file.txt
   
   # Find lines with email addresses
   grep -E '[a-z]+@[a-z]+\.[a-z]+' file.txt
   ```

2. **Character classes:**
   ```bash
   # Find lines with only digits
   grep -E '^[0-9]+$' file.txt
   
   # Find lines with uppercase words
   grep '[A-Z][A-Z]*' file.txt
   ```

3. **sed substitution:**
   ```bash
   # Remove all digits
   echo "Room 101" | sed 's/[0-9]//g'
   
   # Replace spaces with underscores
   echo "hello world" | sed 's/ /_/g'
   ```

4. **Practical examples:**
   ```bash
   # Extract IP addresses from log
   grep -oE '[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}' access.log
   
   # Find duplicate words
   grep -E '\b(\w+)\s+\1\b' document.txt
   ```

---

## ➡️ Next Steps

Continue to [Module 15: Pipes and Filters](../15-pipes-and-filters/README.md) to learn how to combine commands for powerful text processing.

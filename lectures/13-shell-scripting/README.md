# Module 13: Shell Scripting

## 🎯 Learning Objectives

By the end of this module, you will be able to:
- Create and execute shell scripts
- Use variables and command substitution
- Read user input
- Write conditional statements (if/else, case)
- Create loops (for, while, until)
- Define and use functions
- Handle script arguments

## 📋 Prerequisites

- [Module 12: Text Editors - Vi/Vim](../12-text-editors/README.md)

---

## 📜 What is a Shell Script?

A shell script is a text file containing a sequence of commands that the shell executes. It's a powerful tool for:

- Automating repetitive tasks
- System administration
- Batch processing
- Combining multiple commands

---

## 🚀 Creating Your First Script

### 1. Create the Script

```bash
#!/bin/bash
# This is a comment
# Script: hello.sh

echo "Hello, World!"
echo "Today is $(date)"
echo "You are: $(whoami)"
```

### 2. Make it Executable

```bash
$ chmod +x hello.sh
```

### 3. Run the Script

```bash
# Method 1: Direct execution
$ ./hello.sh

# Method 2: With bash explicitly
$ bash hello.sh

# Method 3: Source (runs in current shell)
$ source hello.sh
$ . hello.sh
```

---

## 📝 The Shebang

The first line specifies the interpreter:

```bash
#!/bin/bash          # Bash shell
#!/bin/sh            # POSIX shell
#!/usr/bin/env bash  # Find bash in PATH (portable)
#!/usr/bin/env python3  # Python script
```

---

## 📦 Variables

### Defining Variables

```bash
# No spaces around =
name="Alice"
age=25
filepath="/home/user/file.txt"

# Read-only variable
readonly PI=3.14159

# Unset (delete) variable
unset name
```

### Using Variables

```bash
# Use $ to access variable value
echo $name
echo "Hello, $name!"
echo "Age: ${age} years"  # Braces for clarity

# Protect variable name
file="backup"
echo "${file}_2024.tar.gz"  # backup_2024.tar.gz
```

### Variable Types

```bash
# String
greeting="Hello World"

# Integer (for arithmetic)
count=10

# Array
fruits=("apple" "banana" "cherry")
echo ${fruits[0]}     # apple
echo ${fruits[@]}     # all elements
echo ${#fruits[@]}    # array length
```

### Special Variables

| Variable | Description |
|----------|-------------|
| `$0` | Script name |
| `$1-$9` | Positional arguments |
| `$#` | Number of arguments |
| `$@` | All arguments (as separate words) |
| `$*` | All arguments (as single string) |
| `$?` | Exit status of last command |
| `$$` | Current process ID |
| `$!` | Last background process ID |

```bash
#!/bin/bash
echo "Script: $0"
echo "First arg: $1"
echo "All args: $@"
echo "Num args: $#"
```

---

## 🔄 Command Substitution

Capture command output into a variable:

```bash
# Modern syntax (preferred)
current_date=$(date)
files=$(ls -la)
user=$(whoami)

# Backtick syntax (older)
current_date=`date`

# Use in strings
echo "Today is $(date +%Y-%m-%d)"
echo "You have $(ls | wc -l) files"
```

---

## 📥 User Input

### `read` Command

```bash
#!/bin/bash

# Basic read
echo "Enter your name:"
read name
echo "Hello, $name!"

# Prompt on same line
read -p "Enter your age: " age
echo "You are $age years old"

# Silent input (for passwords)
read -sp "Enter password: " password
echo ""

# With timeout
read -t 5 -p "Quick, enter something: " input

# Read into multiple variables
read -p "Enter first and last name: " first last
echo "First: $first, Last: $last"
```

---

## 🔀 Conditional Statements

### `if` Statement

```bash
#!/bin/bash

if [ condition ]; then
    # commands
elif [ another_condition ]; then
    # commands
else
    # commands
fi
```

### Test Conditions

**File Tests:**

| Operator | Description |
|----------|-------------|
| `-e file` | File exists |
| `-f file` | Is regular file |
| `-d file` | Is directory |
| `-r file` | Is readable |
| `-w file` | Is writable |
| `-x file` | Is executable |
| `-s file` | Is not empty |

**String Tests:**

| Operator | Description |
|----------|-------------|
| `-z str` | String is empty |
| `-n str` | String is not empty |
| `str1 = str2` | Strings are equal |
| `str1 != str2` | Strings are not equal |

**Numeric Tests:**

| Operator | Description |
|----------|-------------|
| `-eq` | Equal |
| `-ne` | Not equal |
| `-lt` | Less than |
| `-le` | Less than or equal |
| `-gt` | Greater than |
| `-ge` | Greater than or equal |

### Examples

```bash
#!/bin/bash

# File check
if [ -f "/etc/passwd" ]; then
    echo "passwd file exists"
fi

# String comparison
name="Alice"
if [ "$name" = "Alice" ]; then
    echo "Hello, Alice!"
fi

# Numeric comparison
age=25
if [ $age -ge 18 ]; then
    echo "Adult"
else
    echo "Minor"
fi

# Multiple conditions
if [ $age -ge 18 ] && [ $age -lt 65 ]; then
    echo "Working age"
fi

# Using [[ ]] for more features (bash-specific)
if [[ $name == A* ]]; then
    echo "Name starts with A"
fi
```

### `case` Statement

```bash
#!/bin/bash

read -p "Enter a fruit: " fruit

case $fruit in
    apple)
        echo "Red fruit"
        ;;
    banana|mango)
        echo "Yellow fruit"
        ;;
    grape)
        echo "Purple fruit"
        ;;
    *)
        echo "Unknown fruit"
        ;;
esac
```

---

## 🔁 Loops

### `for` Loop

```bash
#!/bin/bash

# Loop through list
for fruit in apple banana cherry; do
    echo "I like $fruit"
done

# Loop through range
for i in {1..5}; do
    echo "Number: $i"
done

# C-style for loop
for ((i=1; i<=5; i++)); do
    echo "Count: $i"
done

# Loop through files
for file in *.txt; do
    echo "Processing: $file"
done

# Loop through command output
for user in $(cat /etc/passwd | cut -d: -f1); do
    echo "User: $user"
done
```

### `while` Loop

```bash
#!/bin/bash

# Basic while
count=1
while [ $count -le 5 ]; do
    echo "Count: $count"
    ((count++))
done

# Read file line by line
while read line; do
    echo "Line: $line"
done < file.txt

# Infinite loop
while true; do
    echo "Press Ctrl+C to stop"
    sleep 1
done
```

### `until` Loop

```bash
#!/bin/bash

# Runs until condition becomes true
count=1
until [ $count -gt 5 ]; do
    echo "Count: $count"
    ((count++))
done
```

### Loop Control

```bash
#!/bin/bash

# break - exit loop
for i in {1..10}; do
    if [ $i -eq 5 ]; then
        break
    fi
    echo $i
done

# continue - skip iteration
for i in {1..5}; do
    if [ $i -eq 3 ]; then
        continue
    fi
    echo $i
done
```

---

## 🔧 Functions

### Defining Functions

```bash
#!/bin/bash

# Method 1
greet() {
    echo "Hello, $1!"
}

# Method 2
function goodbye {
    echo "Goodbye, $1!"
}

# Call functions
greet "Alice"
goodbye "Bob"
```

### Function Arguments and Return Values

```bash
#!/bin/bash

# Function with arguments
add() {
    local result=$(( $1 + $2 ))
    echo $result
}

# Capture return value
sum=$(add 5 3)
echo "5 + 3 = $sum"

# Using return status
is_even() {
    if (( $1 % 2 == 0 )); then
        return 0  # Success (true)
    else
        return 1  # Failure (false)
    fi
}

if is_even 4; then
    echo "4 is even"
fi
```

### Local Variables

```bash
#!/bin/bash

my_function() {
    local local_var="I'm local"
    global_var="I'm global"
    echo "Inside: $local_var"
}

my_function
echo "Outside: $global_var"
echo "Outside: $local_var"  # Empty - local is gone
```

---

## ⚠️ Exit Status

Every command returns an exit status:
- `0` = success
- `1-255` = error

```bash
#!/bin/bash

# Check last command status
ls /nonexistent 2>/dev/null
if [ $? -ne 0 ]; then
    echo "Command failed"
fi

# Set exit status
exit 0  # Success
exit 1  # Error

# Chain with &&  and ||
mkdir newdir && cd newdir && touch file.txt
command1 || echo "command1 failed"
```

---

## 🔢 Arithmetic

```bash
#!/bin/bash

# Using $(( ))
result=$((5 + 3))
echo $result  # 8

# Increment/decrement
count=5
((count++))  # 6
((count--))  # 5

# All operations
a=10
b=3
echo "Add: $((a + b))"
echo "Sub: $((a - b))"
echo "Mul: $((a * b))"
echo "Div: $((a / b))"
echo "Mod: $((a % b))"
echo "Pow: $((a ** b))"
```

---

## 📜 Complete Script Example

```bash
#!/bin/bash
# backup.sh - Simple backup script

# Configuration
BACKUP_DIR="$HOME/backups"
SOURCE_DIR="$HOME/Documents"
DATE=$(date +%Y%m%d_%H%M%S)
BACKUP_FILE="$BACKUP_DIR/backup_$DATE.tar.gz"

# Create backup directory if needed
create_backup_dir() {
    if [ ! -d "$BACKUP_DIR" ]; then
        mkdir -p "$BACKUP_DIR"
        echo "Created backup directory: $BACKUP_DIR"
    fi
}

# Perform backup
do_backup() {
    echo "Starting backup..."
    tar -czvf "$BACKUP_FILE" "$SOURCE_DIR" 2>/dev/null
    
    if [ $? -eq 0 ]; then
        echo "Backup successful: $BACKUP_FILE"
        return 0
    else
        echo "Backup failed!"
        return 1
    fi
}

# Clean old backups (keep last 5)
cleanup() {
    echo "Cleaning old backups..."
    cd "$BACKUP_DIR"
    ls -t backup_*.tar.gz | tail -n +6 | xargs -r rm
    echo "Cleanup complete"
}

# Main
create_backup_dir
do_backup
cleanup

echo "Done!"
```

---

## 📝 Summary

- ✅ Scripts start with shebang (`#!/bin/bash`)
- ✅ `chmod +x` makes scripts executable
- ✅ Variables: `name="value"`, access with `$name`
- ✅ `$(command)` captures command output
- ✅ `if [ condition ]; then ... fi` for branching
- ✅ `for`/`while`/`until` for loops
- ✅ Functions group reusable code
- ✅ Exit status `$?` indicates success (0) or failure (non-0)

---

## 🏋️ Practice Exercises

1. **Create a greeting script:**
   ```bash
   #!/bin/bash
   read -p "Enter your name: " name
   echo "Hello, $name! Today is $(date +%A)"
   ```

2. **Create a file checker:**
   ```bash
   #!/bin/bash
   read -p "Enter filename: " file
   if [ -f "$file" ]; then
       echo "File exists, size: $(wc -c < "$file") bytes"
   else
       echo "File does not exist"
   fi
   ```

3. **Create a number guessing game:**
   ```bash
   #!/bin/bash
   secret=$((RANDOM % 10 + 1))
   while true; do
       read -p "Guess (1-10): " guess
       if [ $guess -eq $secret ]; then
           echo "Correct!"
           break
       elif [ $guess -lt $secret ]; then
           echo "Higher!"
       else
           echo "Lower!"
       fi
   done
   ```

---

## ➡️ Next Steps

Continue to [Module 14: Regular Expressions](../14-regular-expressions/README.md) to learn powerful pattern matching techniques.

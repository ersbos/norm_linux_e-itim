# 🏋️ Advanced Exercises

Practice exercises for **Modules 12-15** (Text Editors, Scripting, Regex, Pipes).

---

## 📋 Prerequisites

- Completed Intermediate Exercises
- Comfortable with basic Linux commands
- Access to a Linux terminal

---

## Exercise 1: Vim Basics

**Objective**: Navigate and edit files in Vim.

### Tasks

1. Create a file and edit with Vim:
   ```bash
   vim practice.txt
   ```

2. In vim, practice these operations:
   ```
   i           → Enter insert mode
   Type: "Hello, this is my first vim file"
   Esc         → Return to normal mode
   o           → Open new line below
   Type: "This is line 2"
   Esc
   yy          → Yank (copy) the line
   p           → Paste below
   dd          → Delete a line
   :wq         → Save and quit
   ```

3. Edit the file again:
   ```bash
   vim practice.txt
   ```

4. Practice navigation:
   ```
   gg          → Go to first line
   G           → Go to last line
   0           → Go to line start
   $           → Go to line end
   w           → Move by word
   /word       → Search for "word"
   n           → Next match
   :q!         → Quit without saving
   ```

---

## Exercise 2: Vim Search and Replace

**Objective**: Master search and replace in Vim.

### Setup

```bash
cat > ~/vim_practice.txt << 'EOF'
Hello World
hello linux
The quick brown fox
Hello again
Say hello to vim
error on line 5
ERROR: critical
Error: warning
EOF
```

### Tasks

1. Open the file:
   ```bash
   vim ~/vim_practice.txt
   ```

2. Practice these searches:
   ```
   /hello      → Search for "hello"
   n           → Next match
   N           → Previous match
   *           → Search word under cursor
   ```

3. Practice replacements:
   ```
   :s/hello/HELLO/     → Replace first on line
   :s/hello/HELLO/g    → Replace all on line
   :%s/Hello/Hi/g      → Replace all in file
   :%s/error/ERROR/gi  → Case-insensitive
   :%s/Hello/Hi/gc     → Confirm each (y/n)
   u                   → Undo
   :wq
   ```

---

## Exercise 3: Shell Script - Hello World

**Objective**: Create and run your first shell script.

### Tasks

1. Create the script:
   ```bash
   cat > ~/first_script.sh << 'EOF'
   #!/bin/bash
   # My first shell script
   
   echo "Hello, World!"
   echo "Today is: $(date)"
   echo "You are: $(whoami)"
   echo "Current directory: $(pwd)"
   EOF
   ```

2. Make it executable:
   ```bash
   chmod +x ~/first_script.sh
   ```

3. Run it:
   ```bash
   ~/first_script.sh
   ```

---

## Exercise 4: Variables and User Input

**Objective**: Work with variables and user input.

### Tasks

1. Create the script:
   ```bash
   cat > ~/user_script.sh << 'EOF'
   #!/bin/bash
   
   # Variables
   name="Linux User"
   count=5
   
   echo "Hello, $name"
   
   # User input
   read -p "What is your name? " user_name
   echo "Nice to meet you, $user_name!"
   
   # Command substitution
   current_date=$(date +%Y-%m-%d)
   echo "Today is $current_date"
   
   # Arrays
   fruits=("apple" "banana" "cherry")
   echo "First fruit: ${fruits[0]}"
   echo "All fruits: ${fruits[@]}"
   EOF
   chmod +x ~/user_script.sh
   ```

2. Run and test:
   ```bash
   ~/user_script.sh
   ```

---

## Exercise 5: Conditional Statements

**Objective**: Practice if/else and case statements.

### Tasks

1. Create a file checker script:
   ```bash
   cat > ~/file_checker.sh << 'EOF'
   #!/bin/bash
   
   read -p "Enter a file path: " filepath
   
   if [ -e "$filepath" ]; then
       echo "$filepath exists"
       
       if [ -f "$filepath" ]; then
           echo "It's a regular file"
           echo "Size: $(wc -c < "$filepath") bytes"
       elif [ -d "$filepath" ]; then
           echo "It's a directory"
           echo "Contents: $(ls "$filepath" | wc -l) items"
       fi
       
       if [ -r "$filepath" ]; then
           echo "Readable: Yes"
       fi
       
       if [ -w "$filepath" ]; then
           echo "Writable: Yes"
       fi
   else
       echo "$filepath does not exist"
   fi
   EOF
   chmod +x ~/file_checker.sh
   ```

2. Test with various paths:
   ```bash
   ~/file_checker.sh
   # Try: /etc/passwd, /var/log, /nonexistent
   ```

---

## Exercise 6: Loops

**Objective**: Practice for, while, and until loops.

### Tasks

1. Create a loops demonstration script:
   ```bash
   cat > ~/loops_demo.sh << 'EOF'
   #!/bin/bash
   
   echo "=== For Loop (list) ==="
   for fruit in apple banana cherry; do
       echo "Fruit: $fruit"
   done
   
   echo ""
   echo "=== For Loop (range) ==="
   for i in {1..5}; do
       echo "Number: $i"
   done
   
   echo ""
   echo "=== While Loop ==="
   count=1
   while [ $count -le 3 ]; do
       echo "Count: $count"
       ((count++))
   done
   
   echo ""
   echo "=== Loop through files ==="
   for file in /etc/*.conf 2>/dev/null | head -5; do
       echo "Config: $(basename "$file")"
   done
   EOF
   chmod +x ~/loops_demo.sh
   ```

2. Run it:
   ```bash
   ~/loops_demo.sh
   ```

---

## Exercise 7: Regular Expressions with grep

**Objective**: Master regex patterns with grep.

### Setup

```bash
cat > ~/regex_test.txt << 'EOF'
email: john@example.com
email: alice@company.org
phone: 123-456-7890
phone: (555) 123-4567
date: 2024-01-15
date: 01/15/2024
IP: 192.168.1.1
IP: 10.0.0.255
URL: https://example.com
URL: http://test.org/page
ERROR: Something failed
Warning: Check this
error: minor issue
line with spaces   at end
line with multiple   spaces
EOF
```

### Tasks

1. Find email addresses:
   ```bash
   grep -E '[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Z|a-z]{2,}' ~/regex_test.txt
   ```

2. Find phone numbers:
   ```bash
   grep -E '[0-9]{3}[-. ][0-9]{3}[-. ][0-9]{4}' ~/regex_test.txt
   ```

3. Find IP addresses:
   ```bash
   grep -E '[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}' ~/regex_test.txt
   ```

4. Find lines with "error" (case-insensitive):
   ```bash
   grep -i 'error' ~/regex_test.txt
   ```

5. Find lines starting with "URL":
   ```bash
   grep '^URL' ~/regex_test.txt
   ```

6. Find lines ending with a number:
   ```bash
   grep '[0-9]$' ~/regex_test.txt
   ```

---

## Exercise 8: sed - Stream Editor

**Objective**: Use sed for text transformations.

### Tasks

1. Replace text:
   ```bash
   # Replace first occurrence on each line
   sed 's/email/EMAIL/' ~/regex_test.txt
   
   # Replace all occurrences
   sed 's/:/|/g' ~/regex_test.txt
   ```

2. Delete lines:
   ```bash
   # Delete lines containing "error"
   sed '/error/d' ~/regex_test.txt
   
   # Delete blank lines
   sed '/^$/d' ~/regex_test.txt
   ```

3. Multiple operations:
   ```bash
   sed -e 's/email/EMAIL/g' -e 's/phone/PHONE/g' ~/regex_test.txt
   ```

4. In-place editing (create backup):
   ```bash
   cp ~/regex_test.txt ~/regex_test_backup.txt
   sed -i.bak 's/example/EXAMPLE/g' ~/regex_test.txt
   diff ~/regex_test.txt.bak ~/regex_test.txt
   ```

---

## Exercise 9: Pipes and Filters

**Objective**: Build complex command pipelines.

### Setup

```bash
cat > ~/log_sample.txt << 'EOF'
2024-01-15 10:00:01 INFO User alice logged in
2024-01-15 10:00:15 ERROR Database connection failed
2024-01-15 10:00:22 INFO User bob logged in
2024-01-15 10:01:00 WARNING Disk space low
2024-01-15 10:01:05 INFO User alice logged out
2024-01-15 10:01:30 ERROR Database connection failed
2024-01-15 10:02:00 INFO User charlie logged in
2024-01-15 10:02:15 ERROR Authentication failed
2024-01-15 10:03:00 INFO System check complete
2024-01-15 10:03:00 ERROR Database connection failed
EOF
```

### Tasks

1. Count error messages:
   ```bash
   grep ERROR ~/log_sample.txt | wc -l
   ```

2. Find unique error types:
   ```bash
   grep ERROR ~/log_sample.txt | cut -d' ' -f5- | sort | uniq -c | sort -rn
   ```

3. Extract usernames that logged in:
   ```bash
   grep "logged in" ~/log_sample.txt | awk '{print $5}' | sort | uniq
   ```

4. Get timeline of events:
   ```bash
   cut -d' ' -f2,4 ~/log_sample.txt | sort | uniq -c
   ```

5. Create a summary report:
   ```bash
   echo "=== Log Summary ===" 
   echo "Total entries: $(wc -l < ~/log_sample.txt)"
   echo "Errors: $(grep -c ERROR ~/log_sample.txt)"
   echo "Warnings: $(grep -c WARNING ~/log_sample.txt)"
   echo "Info: $(grep -c INFO ~/log_sample.txt)"
   echo ""
   echo "Top 3 messages:"
   cut -d' ' -f5- ~/log_sample.txt | sort | uniq -c | sort -rn | head -3
   ```

---

## Exercise 10: Complete Scripting Project

**Objective**: Create a useful system monitoring script.

### Tasks

Create a comprehensive system monitor:

```bash
cat > ~/system_monitor.sh << 'EOF'
#!/bin/bash

# System Monitor Script
# Generates a system status report

OUTPUT_FILE="$HOME/system_report_$(date +%Y%m%d_%H%M%S).txt"

generate_report() {
    echo "=== System Report ==="
    echo "Generated: $(date)"
    echo "Hostname: $(hostname)"
    echo ""
    
    echo "=== CPU Info ==="
    grep "model name" /proc/cpuinfo | head -1 | cut -d: -f2
    echo "Load Average: $(uptime | awk -F'load average:' '{print $2}')"
    echo ""
    
    echo "=== Memory Usage ==="
    free -h | grep -E '^Mem|^Swap'
    echo ""
    
    echo "=== Disk Usage ==="
    df -h | grep -E '^/dev|Filesystem'
    echo ""
    
    echo "=== Top 5 Processes by CPU ==="
    ps aux --sort=-%cpu | head -6
    echo ""
    
    echo "=== Top 5 Processes by Memory ==="
    ps aux --sort=-%mem | head -6
    echo ""
    
    echo "=== Network Connections ==="
    ss -tuln | head -10
    echo ""
    
    echo "=== Recent Login ==="
    last -5
    echo ""
    
    echo "=== System Uptime ==="
    uptime
}

# Main
echo "Generating system report..."
generate_report | tee "$OUTPUT_FILE"
echo ""
echo "Report saved to: $OUTPUT_FILE"
EOF
chmod +x ~/system_monitor.sh
```

Run it:
```bash
~/system_monitor.sh
```

---

## Challenge: Log Analyzer Script

Create a script that:
1. Reads a log file
2. Counts entries by log level (INFO, WARNING, ERROR)
3. Finds most frequent error messages
4. Generates a summary report

### Solution

```bash
cat > ~/log_analyzer.sh << 'EOF'
#!/bin/bash

if [ $# -eq 0 ]; then
    echo "Usage: $0 <logfile>"
    exit 1
fi

LOGFILE="$1"

if [ ! -f "$LOGFILE" ]; then
    echo "Error: File not found: $LOGFILE"
    exit 1
fi

echo "=== Log Analysis for: $LOGFILE ==="
echo ""

# Count by log level
echo "Log Level Summary:"
echo "  INFO:    $(grep -c 'INFO' "$LOGFILE")"
echo "  WARNING: $(grep -c 'WARNING' "$LOGFILE")"
echo "  ERROR:   $(grep -c 'ERROR' "$LOGFILE")"
echo ""

# Time range
echo "Time Range:"
echo "  First: $(head -1 "$LOGFILE" | cut -d' ' -f1-2)"
echo "  Last:  $(tail -1 "$LOGFILE" | cut -d' ' -f1-2)"
echo ""

# Top errors
echo "Top Errors:"
grep ERROR "$LOGFILE" | cut -d' ' -f5- | sort | uniq -c | sort -rn | head -5
echo ""

echo "Analysis complete!"
EOF
chmod +x ~/log_analyzer.sh
```

Test it:
```bash
~/log_analyzer.sh ~/log_sample.txt
```

---

## 🧹 Cleanup

```bash
rm ~/practice.txt
rm ~/vim_practice.txt
rm ~/first_script.sh
rm ~/user_script.sh
rm ~/file_checker.sh
rm ~/loops_demo.sh
rm ~/regex_test.txt
rm ~/regex_test.txt.bak
rm ~/regex_test_backup.txt
rm ~/log_sample.txt
rm ~/system_monitor.sh
rm ~/log_analyzer.sh
rm ~/system_report_*.txt
```

---

## ✅ Self-Assessment

You should now be able to:

- [ ] Navigate and edit files in Vim
- [ ] Search and replace text in Vim
- [ ] Create shell scripts with variables
- [ ] Use conditional statements (if/else, case)
- [ ] Write loops (for, while, until)
- [ ] Use regular expressions with grep
- [ ] Transform text with sed
- [ ] Build command pipelines
- [ ] Create useful automation scripts

---

## 🎓 Congratulations!

You've completed all exercises! Continue practicing and exploring:

- Create your own automation scripts
- Contribute to open source projects
- Learn advanced topics like networking, Docker, and cloud computing

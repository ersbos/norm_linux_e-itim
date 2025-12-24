# 🏋️ Basic Exercises

Practice exercises for **Modules 1-6** (Getting Started & File Management).

---

## 📋 Prerequisites

- Completed Modules 1-6
- Access to a Linux terminal
- A home directory to work in

---

## Exercise 1: Navigation Basics

**Objective**: Practice navigating the filesystem.

### Tasks

1. Open a terminal and determine your current location:
   ```bash
   pwd
   ```

2. Navigate to the root directory and list its contents:
   ```bash
   cd /
   ls
   ```

3. Navigate to the `/etc` directory and explore:
   ```bash
   cd /etc
   ls | head -20
   ```

4. Return to your home directory (try different methods):
   ```bash
   cd ~
   # or
   cd
   # or
   cd $HOME
   ```

5. Navigate to `/var/log`, then return to the previous directory:
   ```bash
   cd /var/log
   cd -
   ```

### Verification

You should be comfortable moving between directories and know multiple ways to return home.

---

## Exercise 2: Directory Exploration

**Objective**: Understand the Linux directory structure.

### Tasks

1. List all files in your home directory, including hidden ones:
   ```bash
   ls -la ~
   ```

2. View the contents of `/etc/passwd`:
   ```bash
   cat /etc/passwd
   ```

3. Find your username in the passwd file:
   ```bash
   grep $(whoami) /etc/passwd
   ```

4. Check what's in `/tmp`:
   ```bash
   ls -la /tmp
   ```

5. View system information:
   ```bash
   cat /etc/os-release
   uname -a
   ```

### Questions

1. What hidden files are in your home directory?
2. What is your user ID (UID)?
3. What shell are you using?

---

## Exercise 3: File and Directory Creation

**Objective**: Practice creating files and directories.

### Tasks

1. Create a project structure:
   ```bash
   mkdir -p ~/linux_practice/{projects,documents,scripts}
   ```

2. Verify the structure was created:
   ```bash
   ls -R ~/linux_practice
   ```

3. Create some empty files:
   ```bash
   touch ~/linux_practice/projects/{project1.txt,project2.txt}
   touch ~/linux_practice/documents/notes.md
   ```

4. Create a file with content using echo:
   ```bash
   echo "Hello, Linux!" > ~/linux_practice/documents/hello.txt
   ```

5. Append more content:
   ```bash
   echo "This is line 2" >> ~/linux_practice/documents/hello.txt
   ```

6. View the file:
   ```bash
   cat ~/linux_practice/documents/hello.txt
   ```

### Verification

```bash
tree ~/linux_practice
# or
find ~/linux_practice -type f
```

---

## Exercise 4: Copying and Moving Files

**Objective**: Practice file manipulation commands.

### Tasks

1. Copy a file within the same directory:
   ```bash
   cp ~/linux_practice/documents/hello.txt ~/linux_practice/documents/hello_backup.txt
   ```

2. Copy a file to a different directory:
   ```bash
   cp ~/linux_practice/documents/hello.txt ~/linux_practice/projects/
   ```

3. Copy an entire directory:
   ```bash
   cp -r ~/linux_practice/documents ~/linux_practice/documents_backup
   ```

4. Rename a file:
   ```bash
   mv ~/linux_practice/projects/project1.txt ~/linux_practice/projects/main_project.txt
   ```

5. Move a file to another directory:
   ```bash
   mv ~/linux_practice/documents/notes.md ~/linux_practice/projects/
   ```

6. Verify all changes:
   ```bash
   ls -R ~/linux_practice
   ```

---

## Exercise 5: Deleting Files and Directories

**Objective**: Practice safe file deletion.

### Tasks

1. Delete a single file:
   ```bash
   rm ~/linux_practice/projects/project2.txt
   ```

2. Delete files interactively (confirm each):
   ```bash
   rm -i ~/linux_practice/documents/hello_backup.txt
   ```

3. Delete an empty directory:
   ```bash
   mkdir ~/linux_practice/empty_dir
   rmdir ~/linux_practice/empty_dir
   ```

4. Delete a directory with contents:
   ```bash
   rm -r ~/linux_practice/documents_backup
   ```

### ⚠️ Warning Practice

**Before running rm -r, always:**
1. List what you're about to delete: `ls ~/linux_practice/documents_backup`
2. Consider using `-i` flag for confirmation

---

## Exercise 6: Using grep for Searching

**Objective**: Search for text within files.

### Setup

```bash
cat << 'EOF' > ~/linux_practice/sample.txt
Hello World
hello linux
This is a test file
ERROR: Something failed
Warning: Check this
error: minor issue
Multiple words on this line
The quick brown fox
EOF
```

### Tasks

1. Search for "Hello":
   ```bash
   grep "Hello" ~/linux_practice/sample.txt
   ```

2. Case-insensitive search:
   ```bash
   grep -i "hello" ~/linux_practice/sample.txt
   ```

3. Show line numbers:
   ```bash
   grep -n "error" -i ~/linux_practice/sample.txt
   ```

4. Count matching lines:
   ```bash
   grep -c "line" ~/linux_practice/sample.txt
   ```

5. Invert match (non-matching lines):
   ```bash
   grep -v "error" -i ~/linux_practice/sample.txt
   ```

---

## Exercise 7: Using find

**Objective**: Locate files by various criteria.

### Tasks

1. Find all .txt files in your practice directory:
   ```bash
   find ~/linux_practice -name "*.txt"
   ```

2. Find all directories:
   ```bash
   find ~/linux_practice -type d
   ```

3. Find files modified in the last 10 minutes:
   ```bash
   find ~/linux_practice -mmin -10
   ```

4. Find and execute a command:
   ```bash
   find ~/linux_practice -name "*.txt" -exec cat {} \;
   ```

---

## Exercise 8: Viewing File Contents

**Objective**: Use various commands to view files.

### Setup

```bash
# Create a longer file
for i in {1..50}; do echo "Line number $i" >> ~/linux_practice/longfile.txt; done
```

### Tasks

1. View entire file:
   ```bash
   cat ~/linux_practice/longfile.txt
   ```

2. View first 10 lines:
   ```bash
   head ~/linux_practice/longfile.txt
   ```

3. View last 10 lines:
   ```bash
   tail ~/linux_practice/longfile.txt
   ```

4. View specific range (lines 20-30):
   ```bash
   head -30 ~/linux_practice/longfile.txt | tail -11
   ```

5. Page through with less:
   ```bash
   less ~/linux_practice/longfile.txt
   # Use: Space (forward), b (back), / (search), q (quit)
   ```

6. Count lines, words, characters:
   ```bash
   wc ~/linux_practice/longfile.txt
   wc -l ~/linux_practice/longfile.txt
   ```

---

## Exercise 9: Wildcards Practice

**Objective**: Use wildcards effectively.

### Setup

```bash
touch ~/linux_practice/{file1,file2,file3}.txt
touch ~/linux_practice/{report1,report2}.pdf
touch ~/linux_practice/{data_a,data_b,data_c}.csv
```

### Tasks

1. List all .txt files:
   ```bash
   ls ~/linux_practice/*.txt
   ```

2. List all files starting with "file":
   ```bash
   ls ~/linux_practice/file*
   ```

3. List data_a.csv and data_b.csv:
   ```bash
   ls ~/linux_practice/data_[ab].csv
   ```

4. Copy all .txt files:
   ```bash
   cp ~/linux_practice/*.txt ~/linux_practice/projects/
   ```

5. Delete all .csv files:
   ```bash
   rm ~/linux_practice/*.csv
   ```

---

## Exercise 10: Output Redirection

**Objective**: Redirect command output.

### Tasks

1. Save directory listing to a file:
   ```bash
   ls -la ~ > ~/linux_practice/home_listing.txt
   ```

2. Append date to the file:
   ```bash
   date >> ~/linux_practice/home_listing.txt
   ```

3. Create a file with multiple commands:
   ```bash
   echo "=== System Info ===" > ~/linux_practice/sysinfo.txt
   uname -a >> ~/linux_practice/sysinfo.txt
   echo "=== Disk Usage ===" >> ~/linux_practice/sysinfo.txt
   df -h >> ~/linux_practice/sysinfo.txt
   ```

4. View your creation:
   ```bash
   cat ~/linux_practice/sysinfo.txt
   ```

---

## 🧹 Cleanup

When you're done practicing:

```bash
rm -ri ~/linux_practice
```

---

## ✅ Self-Assessment

You should now be able to:

- [ ] Navigate the filesystem confidently
- [ ] Create, copy, move, and delete files/directories
- [ ] Search for text with grep
- [ ] Find files with find
- [ ] View files with cat, head, tail, less
- [ ] Use wildcards for batch operations
- [ ] Redirect output to files

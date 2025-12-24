# Module 04: File Operations

## 🎯 Learning Objectives

By the end of this module, you will be able to:
- Create files and directories
- Copy, move, and rename files
- Delete files and directories safely
- Understand the difference between symbolic and hard links
- Use wildcards for batch operations

## 📋 Prerequisites

- [Module 03: Basic Commands](../03-basic-commands/README.md)

---

## 📄 Creating Files

### `touch` - Create Empty Files

Creates an empty file or updates the timestamp of an existing file.

**Syntax:**
```bash
touch [options] filename(s)
```

**Examples:**
```bash
# Create a single file
$ touch myfile.txt

# Create multiple files
$ touch file1.txt file2.txt file3.txt

# Create file with spaces in name (use quotes)
$ touch "my document.txt"

# Update timestamp of existing file
$ touch existing_file.txt
```

| Option | Description |
|--------|-------------|
| `-a` | Change only access time |
| `-m` | Change only modification time |
| `-c` | Don't create file if it doesn't exist |
| `-t` | Use specified time instead of current |

```bash
# Set specific timestamp
$ touch -t 202401151200 file.txt  # Jan 15, 2024 12:00
```

> **Note**: File names in Linux should avoid these special characters: `< > ? * { } [ ] ( ) ^ ! \ | & $ ~ `

---

## 📁 Creating Directories

### `mkdir` - Make Directories

Creates new directories.

**Syntax:**
```bash
mkdir [options] directory_name(s)
```

**Examples:**
```bash
# Create a single directory
$ mkdir projects

# Create multiple directories
$ mkdir docs images scripts

# Create nested directories (parent directories too)
$ mkdir -p projects/web/frontend/css

# Create with specific permissions
$ mkdir -m 755 public_folder
```

| Option | Description |
|--------|-------------|
| `-p` | Create parent directories as needed (no error if exists) |
| `-m` | Set permissions (mode) |
| `-v` | Verbose - print message for each created directory |

```bash
# Verbose output
$ mkdir -pv projects/backend/api
mkdir: created directory 'projects'
mkdir: created directory 'projects/backend'
mkdir: created directory 'projects/backend/api'
```

---

## 📋 Copying Files and Directories

### `cp` - Copy

Copies files or directories.

**Syntax:**
```bash
cp [options] source destination
cp [options] source1 source2 ... destination_directory
```

**Examples:**
```bash
# Copy a file
$ cp file.txt backup.txt

# Copy file to another directory
$ cp file.txt /home/alice/Documents/

# Copy file to directory, keeping same name
$ cp file.txt ~/backup/

# Copy multiple files to a directory
$ cp file1.txt file2.txt file3.txt ~/Documents/

# Copy and rename
$ cp report.txt ~/Documents/report_backup.txt
```

**Copying Directories:**
```bash
# Copy directory (must use -r for recursive)
$ cp -r projects/ projects_backup/

# Copy directory contents to another directory
$ cp -r source_dir/* destination_dir/
```

| Option | Description |
|--------|-------------|
| `-r`, `-R` | Recursive (required for directories) |
| `-i` | Interactive - prompt before overwrite |
| `-n` | No clobber - don't overwrite existing |
| `-u` | Update - copy only if source is newer |
| `-v` | Verbose - show files being copied |
| `-p` | Preserve mode, ownership, timestamps |
| `-a` | Archive mode (same as -dpR) |

```bash
# Interactive copy (ask before overwriting)
$ cp -i source.txt destination.txt
cp: overwrite 'destination.txt'? y

# Verbose copy
$ cp -rv projects/ backup/
'projects/' -> 'backup/'
'projects/file1.txt' -> 'backup/file1.txt'
'projects/file2.txt' -> 'backup/file2.txt'

# Preserve attributes
$ cp -p important.conf backup.conf

# Archive (preserve everything, recursive)
$ cp -a /var/log/ ~/log_backup/
```

---

## 📦 Moving and Renaming

### `mv` - Move

Moves or renames files and directories.

**Syntax:**
```bash
mv [options] source destination
mv [options] source1 source2 ... destination_directory
```

**Moving Files:**
```bash
# Move file to another directory
$ mv file.txt ~/Documents/

# Move multiple files
$ mv file1.txt file2.txt ~/Documents/

# Move all text files
$ mv *.txt ~/Documents/
```

**Renaming:**
```bash
# Rename a file
$ mv oldname.txt newname.txt

# Rename a directory
$ mv old_folder new_folder
```

| Option | Description |
|--------|-------------|
| `-i` | Interactive - prompt before overwrite |
| `-n` | No clobber - don't overwrite existing |
| `-u` | Update - move only if source is newer |
| `-v` | Verbose - explain what is being done |
| `-f` | Force - don't prompt before overwriting |

```bash
# Move with confirmation
$ mv -i file.txt ~/Documents/
mv: overwrite '/home/alice/Documents/file.txt'? 

# Verbose move
$ mv -v project/ ~/backup/
renamed 'project/' -> '/home/alice/backup/project'

# Don't overwrite existing files
$ mv -n newfile.txt ~/Documents/
```

> **Key Difference**: `mv` doesn't need `-r` for directories - it moves the whole thing!

---

## 🗑️ Deleting Files and Directories

### `rm` - Remove Files

Removes files and directories.

**Syntax:**
```bash
rm [options] file(s)
```

⚠️ **WARNING**: Linux has no trash can! Deleted files are gone permanently!

**Deleting Files:**
```bash
# Delete a single file
$ rm file.txt

# Delete multiple files
$ rm file1.txt file2.txt file3.txt

# Delete with confirmation
$ rm -i important.txt
rm: remove regular file 'important.txt'? 
```

**Deleting Directories:**
```bash
# Delete empty directory (use rmdir)
$ rmdir empty_folder

# Delete directory and all contents
$ rm -r project_folder/

# Force delete (no prompts, even for write-protected)
$ rm -rf old_project/
```

| Option | Description |
|--------|-------------|
| `-r`, `-R` | Recursive (required for directories) |
| `-i` | Interactive - prompt for every file |
| `-I` | Prompt once if deleting more than 3 files |
| `-f` | Force - ignore nonexistent files, no prompts |
| `-v` | Verbose - explain what is being done |
| `-d` | Remove empty directories |

```bash
# Interactive deletion
$ rm -ri backup/
rm: descend into directory 'backup/'? y
rm: remove regular file 'backup/file1.txt'? y
rm: remove regular file 'backup/file2.txt'? y
rm: remove directory 'backup/'? y

# Verbose deletion
$ rm -rv old_data/
removed 'old_data/file1.txt'
removed 'old_data/file2.txt'
removed directory 'old_data/'
```

### `rmdir` - Remove Empty Directories

Only removes **empty** directories.

```bash
# Remove single empty directory
$ rmdir empty_folder

# Remove nested empty directories
$ rmdir -p a/b/c    # Removes c, then b, then a (if all empty)
```

---

## ⚠️ Safety Tips for Deletion

```bash
# DANGEROUS - Don't do this!
$ rm -rf /           # Deletes EVERYTHING
$ rm -rf ~           # Deletes your home directory
$ rm -rf *           # Deletes everything in current directory

# SAFER approaches:
# 1. Use interactive mode
$ rm -ri folder/

# 2. List first, then delete
$ ls folder/
$ rm -r folder/

# 3. Use verbose to see what's deleted
$ rm -rv folder/

# 4. Use trash-cli instead (if installed)
$ trash file.txt     # Moves to trash instead
```

---

## 🔗 Creating Links

### Symbolic Links (Soft Links)

A symbolic link is like a shortcut - it points to another file or directory.

```bash
# Create symbolic link
$ ln -s target_file link_name
$ ln -s /path/to/original /path/to/link

# Example
$ ln -s ~/Documents/report.txt ~/Desktop/report_shortcut

# Link to a directory
$ ln -s /var/log ~/logs

# View symbolic links
$ ls -l
lrwxrwxrwx 1 alice users 24 Jan 15 10:00 logs -> /var/log
```

### Hard Links

A hard link is another name for the same file - they share the same data on disk.

```bash
# Create hard link
$ ln original.txt hardlink.txt

# Both files now point to same data
$ ls -li
1234567 -rw-r--r-- 2 alice users 100 Jan 15 10:00 original.txt
1234567 -rw-r--r-- 2 alice users 100 Jan 15 10:00 hardlink.txt
```

### Symbolic vs Hard Links

| Feature | Symbolic Link | Hard Link |
|---------|---------------|-----------|
| Can link to directories | ✅ Yes | ❌ No |
| Can cross filesystems | ✅ Yes | ❌ No |
| Works if original deleted | ❌ Breaks | ✅ Works |
| Shows as link in `ls -l` | ✅ Yes (l prefix) | ❌ No |
| Uses separate inode | ✅ Yes | ❌ No (same inode) |

---

## 🎯 Wildcards (Globbing)

Wildcards help you work with multiple files at once.

| Wildcard | Matches | Example |
|----------|---------|---------|
| `*` | Any characters (0 or more) | `*.txt` matches all .txt files |
| `?` | Any single character | `file?.txt` matches file1.txt, fileA.txt |
| `[abc]` | Any character in brackets | `file[123].txt` matches file1.txt, file2.txt |
| `[a-z]` | Any character in range | `file[a-c].txt` matches filea.txt, fileb.txt |
| `[!abc]` | Any character NOT in brackets | `file[!0-9].txt` excludes numbers |

**Examples:**
```bash
# All text files
$ ls *.txt
file1.txt  file2.txt  notes.txt

# All files starting with 'report'
$ ls report*
report.txt  report2023.pdf  report_final.doc

# Single character wildcard
$ ls file?.txt
file1.txt  file2.txt  fileA.txt

# Character range
$ ls log[1-3].txt
log1.txt  log2.txt  log3.txt

# Copy all images
$ cp *.jpg *.png ~/Pictures/

# Delete all backup files
$ rm *.bak

# Move files matching pattern
$ mv report_202[0-3]* archive/
```

---

## 📝 Summary

- ✅ `touch` creates empty files or updates timestamps
- ✅ `mkdir -p` creates directories including parents
- ✅ `cp -r` copies files/directories (recursive for dirs)
- ✅ `mv` moves and renames files/directories
- ✅ `rm -r` deletes files/directories (⚠️ no undo!)
- ✅ `ln -s` creates symbolic links
- ✅ Wildcards (`*`, `?`, `[]`) match multiple files

---

## 🏋️ Practice Exercises

1. **Create a project structure:**
   ```bash
   mkdir -p myproject/{src,docs,tests}
   touch myproject/src/{main.py,utils.py}
   touch myproject/docs/README.md
   ls -R myproject
   ```

2. **Practice copying:**
   ```bash
   mkdir ~/backup
   cp -rv myproject ~/backup/
   ls ~/backup
   ```

3. **Practice moving and renaming:**
   ```bash
   mv myproject/docs/README.md myproject/docs/README_old.md
   mv ~/backup/myproject ~/backup/myproject_old
   ```

4. **Use wildcards:**
   ```bash
   touch file{1,2,3,4,5}.txt
   ls file*.txt
   cp file[1-3].txt ~/backup/
   rm file[4-5].txt
   ```

5. **Create symbolic links:**
   ```bash
   ln -s ~/myproject ~/Desktop/project_shortcut
   ls -l ~/Desktop/project_shortcut
   ```

---

## ➡️ Next Steps

Continue to [Module 05: Search Commands](../05-search-commands/README.md) to learn how to find files and search within text.

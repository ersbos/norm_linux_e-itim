# Module 07: File Permissions

## 🎯 Learning Objectives

By the end of this module, you will be able to:
- Understand Linux permission types (read, write, execute)
- Read and interpret permission strings
- Change permissions using symbolic and octal notation
- Change file ownership with `chown` and `chgrp`
- Set default permissions with `umask`
- Understand special permissions (SUID, SGID, sticky bit)

## 📋 Prerequisites

- [Module 06: File Viewing](../06-file-viewing/README.md)

---

## 🔐 Understanding Permissions

Every file and directory in Linux has an owner, a group, and a set of permissions.

### Viewing Permissions

```bash
$ ls -l file.txt
-rw-r--r-- 1 alice users 1234 Jan 15 10:00 file.txt
```

**Breaking down the output:**

```
-rw-r--r--  1  alice  users  1234  Jan 15 10:00  file.txt
│├──┼──┼──┤  │   │      │      │        │          │
││  │  │  │  │   │      │      │        │          └─ Filename
││  │  │  │  │   │      │      │        └─ Modification date
││  │  │  │  │   │      │      └─ Size in bytes
││  │  │  │  │   │      └─ Group owner
││  │  │  │  │   └─ Owner (user)
││  │  │  │  └─ Number of hard links
││  │  │  └─ Others (everyone else) permissions
││  │  └─ Group permissions
││  └─ Owner (user) permissions
│└─ File type (- = file, d = directory, l = link)
```

### Permission Types

| Permission | Letter | For Files | For Directories |
|------------|--------|-----------|-----------------|
| **Read** | `r` | View contents | List contents (ls) |
| **Write** | `w` | Modify contents | Create/delete files |
| **Execute** | `x` | Run as program | Enter directory (cd) |
| **None** | `-` | No permission | No permission |

### Permission Groups

| Position | Who | Description |
|----------|-----|-------------|
| 1-3 | **User (u)** | The file's owner |
| 4-6 | **Group (g)** | Members of the file's group |
| 7-9 | **Others (o)** | Everyone else |

**Example breakdown:**

```
-rwxr-xr--
│├─┤├─┤├─┤
│ │  │  └─ Others: r-- (read only)
│ │  └──── Group: r-x (read and execute)
│ └─────── Owner: rwx (full permissions)
└───────── Type: regular file

Owner can: read, write, execute
Group can: read, execute
Others can: read only
```

---

## 🔢 Octal (Numeric) Permissions

Each permission has a numeric value:

| Permission | Value |
|------------|-------|
| Read (r) | 4 |
| Write (w) | 2 |
| Execute (x) | 1 |
| None (-) | 0 |

**Add values to get the permission number:**

```
rwx = 4 + 2 + 1 = 7
rw- = 4 + 2 + 0 = 6
r-x = 4 + 0 + 1 = 5
r-- = 4 + 0 + 0 = 4
--- = 0 + 0 + 0 = 0
```

**Three digits = owner, group, others:**

| Octal | Permissions | Meaning |
|-------|-------------|---------|
| 755 | rwxr-xr-x | Owner: all, Group/Others: read+execute |
| 644 | rw-r--r-- | Owner: read+write, Group/Others: read |
| 700 | rwx------ | Owner: all, Nobody else |
| 777 | rwxrwxrwx | Everyone: all (⚠️ insecure!) |
| 600 | rw------- | Owner: read+write only |
| 444 | r--r--r-- | Everyone: read only |

---

## ⚙️ Changing Permissions: `chmod`

### Syntax

```bash
chmod [options] mode file(s)
```

### Symbolic Mode

Format: `[who][operator][permission]`

**Who:**
- `u` = user (owner)
- `g` = group
- `o` = others
- `a` = all (u+g+o)

**Operators:**
- `+` = add permission
- `-` = remove permission
- `=` = set exact permission

**Permissions:**
- `r` = read
- `w` = write
- `x` = execute

**Examples:**
```bash
# Add execute permission for owner
$ chmod u+x script.sh

# Remove write for group and others
$ chmod go-w file.txt

# Add read for everyone
$ chmod a+r file.txt

# Set exact permissions
$ chmod u=rwx,g=rx,o=r file.txt

# Multiple changes at once
$ chmod u+x,g-w,o-rwx file.txt

# Make directory and all contents readable
$ chmod -R a+r directory/
```

### Octal Mode

```bash
# Set permissions to rwxr-xr-x (755)
$ chmod 755 script.sh

# Set permissions to rw-r--r-- (644)
$ chmod 644 document.txt

# Set permissions to rwx------ (700)
$ chmod 700 private_dir

# Set permissions to rw------- (600)
$ chmod 600 secrets.txt

# Recursive change
$ chmod -R 755 project/
```

### Common Permission Patterns

| Use Case | Octal | Symbolic | Description |
|----------|-------|----------|-------------|
| Script | 755 | rwxr-xr-x | Executable by anyone |
| Document | 644 | rw-r--r-- | Readable by anyone |
| Private | 600 | rw------- | Owner only |
| Directory | 755 | rwxr-xr-x | Standard directory |
| Private dir | 700 | rwx------ | Owner only access |
| Shared | 664 | rw-rw-r-- | Group can write |

---

## 👤 Changing Ownership: `chown`

Changes the owner and/or group of files.

**Syntax:**
```bash
chown [options] owner[:group] file(s)
```

**Examples:**
```bash
# Change owner
$ sudo chown alice file.txt

# Change owner and group
$ sudo chown alice:developers file.txt

# Change group only (alternative to chgrp)
$ sudo chown :developers file.txt

# Recursive change
$ sudo chown -R alice:alice ~/project/

# Reference another file's ownership
$ sudo chown --reference=file1.txt file2.txt
```

| Option | Description |
|--------|-------------|
| `-R` | Recursive (include subdirectories) |
| `-v` | Verbose (show changes) |
| `--reference=FILE` | Use reference file's owner/group |

---

## 👥 Changing Group: `chgrp`

Changes only the group ownership.

**Syntax:**
```bash
chgrp [options] group file(s)
```

**Examples:**
```bash
# Change group
$ chgrp developers project/

# Recursive change
$ chgrp -R www-data /var/www/

# Verbose output
$ chgrp -v users file.txt
changed group of 'file.txt' from root to users
```

---

## 🎭 Default Permissions: `umask`

`umask` sets the default permissions for newly created files and directories.

### How umask Works

The umask value is **subtracted** from the maximum permissions:

- Files default to: 666 (no execute)
- Directories default to: 777

| umask | File Permissions | Directory Permissions |
|-------|------------------|----------------------|
| 022 | 644 (rw-r--r--) | 755 (rwxr-xr-x) |
| 027 | 640 (rw-r-----) | 750 (rwxr-x---) |
| 077 | 600 (rw-------) | 700 (rwx------) |
| 002 | 664 (rw-rw-r--) | 775 (rwxrwxr-x) |

### Using umask

```bash
# View current umask
$ umask
0022

# View symbolically
$ umask -S
u=rwx,g=rx,o=rx

# Set umask for session
$ umask 027

# Create a file to test
$ touch newfile.txt
$ ls -l newfile.txt
-rw-r----- 1 alice users 0 Jan 15 10:00 newfile.txt
```

### Permanent umask

Add to `~/.bashrc` or `~/.profile`:
```bash
umask 027
```

---

## 🔧 Special Permissions

### SUID (Set User ID)

When set on an executable, it runs with the owner's permissions.

```bash
# Example: passwd command
$ ls -l /usr/bin/passwd
-rwsr-xr-x 1 root root 68208 Jan 15 /usr/bin/passwd
#  ^-- 's' indicates SUID

# Set SUID
$ chmod u+s program
$ chmod 4755 program

# Remove SUID
$ chmod u-s program
```

### SGID (Set Group ID)

For executables: runs with group's permissions.
For directories: new files inherit the directory's group.

```bash
# Set SGID on directory (new files inherit group)
$ chmod g+s shared_folder/
$ chmod 2775 shared_folder/

$ ls -ld shared_folder/
drwxrwsr-x 2 alice developers 4096 Jan 15 shared_folder/
#     ^-- 's' indicates SGID
```

### Sticky Bit

For directories: only the owner can delete files (even if others have write permission).

```bash
# /tmp has sticky bit
$ ls -ld /tmp
drwxrwxrwt 10 root root 4096 Jan 15 /tmp
#        ^-- 't' indicates sticky bit

# Set sticky bit
$ chmod +t directory/
$ chmod 1777 directory/
```

### Special Permission Summary

| Permission | Octal | Effect on Files | Effect on Directories |
|------------|-------|-----------------|----------------------|
| SUID | 4000 | Run as owner | No effect |
| SGID | 2000 | Run as group | New files inherit group |
| Sticky | 1000 | No effect | Only owner can delete |

---

## 📊 Permission Reference Table

### Common Scenarios

| Scenario | Octal | Symbolic |
|----------|-------|----------|
| Personal script | 700 | rwx------ |
| Shared script | 755 | rwxr-xr-x |
| Private document | 600 | rw------- |
| Shared document | 644 | rw-r--r-- |
| Group-editable | 664 | rw-rw-r-- |
| Web directory | 755 | rwxr-xr-x |
| Sensitive config | 600 | rw------- |
| Shared project dir | 2775 | rwxrwsr-x |

---

## 📝 Summary

- ✅ Permissions control read, write, and execute access
- ✅ Three groups: user (owner), group, others
- ✅ Octal notation: 755, 644, 700, etc.
- ✅ `chmod` changes permissions (symbolic or octal)
- ✅ `chown` changes owner, `chgrp` changes group
- ✅ `umask` sets default permissions for new files
- ✅ Special permissions: SUID, SGID, sticky bit

---

## 🏋️ Practice Exercises

1. **Read permissions:**
   ```bash
   ls -l /etc/passwd
   ls -l /etc/shadow
   ls -ld /tmp
   ```

2. **Create and modify permissions:**
   ```bash
   touch test.txt
   ls -l test.txt
   chmod 755 test.txt
   ls -l test.txt
   chmod u+x,go-w test.txt
   ```

3. **Create a script and make it executable:**
   ```bash
   echo '#!/bin/bash' > myscript.sh
   echo 'echo "Hello World"' >> myscript.sh
   chmod +x myscript.sh
   ./myscript.sh
   ```

4. **Practice with umask:**
   ```bash
   umask
   touch file1.txt
   ls -l file1.txt
   umask 077
   touch file2.txt
   ls -l file2.txt
   ```

5. **Create a shared directory:**
   ```bash
   mkdir shared
   chmod 2775 shared
   ls -ld shared
   ```

---

## ➡️ Next Steps

Continue to [Module 08: User Management](../08-user-management/README.md) to learn how to manage users and groups.

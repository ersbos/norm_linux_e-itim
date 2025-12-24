# Module 08: User Management

## 🎯 Learning Objectives

By the end of this module, you will be able to:
- Understand how Linux manages users and groups
- Create, modify, and delete user accounts
- Manage groups and group memberships
- Understand important user-related files
- Use `sudo` and `su` for privilege escalation

## 📋 Prerequisites

- [Module 07: File Permissions](../07-file-permissions/README.md)

---

## 👤 Understanding Users

Linux is a multi-user operating system. Each user has:

- **Username** - Human-readable name
- **UID** - User ID (unique number)
- **GID** - Primary group ID
- **Home directory** - Personal workspace
- **Shell** - Default command interpreter

### Types of Users

| Type | UID Range | Purpose |
|------|-----------|---------|
| Root | 0 | System administrator |
| System users | 1-999 | Services and daemons |
| Regular users | 1000+ | Human users |

---

## 📁 Important User Files

### `/etc/passwd` - User Information

```bash
$ cat /etc/passwd
root:x:0:0:root:/root:/bin/bash
alice:x:1000:1000:Alice Smith:/home/alice:/bin/bash
```

**Format:** `username:password:UID:GID:comment:home:shell`

| Field | Description |
|-------|-------------|
| username | Login name |
| password | `x` = password in /etc/shadow |
| UID | User ID number |
| GID | Primary group ID |
| comment | Full name or description (GECOS) |
| home | Home directory path |
| shell | Login shell |

### `/etc/shadow` - Encrypted Passwords

```bash
$ sudo cat /etc/shadow
root:$6$xyz...:19000:0:99999:7:::
alice:$6$abc...:19010:0:99999:7:::
```

Only readable by root. Contains encrypted passwords.

### `/etc/group` - Group Information

```bash
$ cat /etc/group
root:x:0:
users:x:100:
developers:x:1001:alice,bob
```

**Format:** `groupname:password:GID:members`

---

## 🔍 Viewing User Information

### `whoami` - Current User

```bash
$ whoami
alice
```

### `id` - User ID and Groups

```bash
$ id
uid=1000(alice) gid=1000(alice) groups=1000(alice),27(sudo),100(users)

$ id alice
uid=1000(alice) gid=1000(alice) groups=1000(alice),27(sudo),100(users)

$ id -u     # User ID only
1000

$ id -g     # Primary group ID only
1000

$ id -Gn    # Group names only
alice sudo users
```

### `groups` - Group Memberships

```bash
$ groups
alice sudo users developers

$ groups bob
bob : bob users
```

### `finger` - User Details

```bash
$ finger alice
Login: alice         Name: Alice Smith
Directory: /home/alice    Shell: /bin/bash
Last login Mon Jan 15 09:00 on tty1
```

### `who` / `w` - Logged In Users

```bash
$ who
alice   tty1    2024-01-15 09:00
bob     pts/0   2024-01-15 10:30

$ w
 14:00:00 up 5 days,  3:45,  2 users,  load average: 0.00, 0.01, 0.05
USER     TTY     FROM       LOGIN@   IDLE   JCPU   PCPU WHAT
alice    tty1    -          09:00    4:59m  0.01s  0.01s -bash
bob      pts/0   192.168.1.5 10:30    0.00s  0.05s  0.01s w
```

---

## ➕ Creating Users: `useradd`

### Syntax

```bash
useradd [options] username
```

### Common Options

| Option | Description |
|--------|-------------|
| `-m` | Create home directory |
| `-d DIR` | Specify home directory |
| `-s SHELL` | Specify login shell |
| `-c COMMENT` | User's full name/comment |
| `-g GROUP` | Primary group |
| `-G GROUPS` | Supplementary groups |
| `-u UID` | Specify user ID |
| `-e DATE` | Account expiration date |

### Examples

```bash
# Create user with home directory
$ sudo useradd -m alice

# Create user with all common options
$ sudo useradd -m -d /home/alice -s /bin/bash -c "Alice Smith" alice

# Create user and add to groups
$ sudo useradd -m -G sudo,developers alice

# Create user with specific UID
$ sudo useradd -m -u 1500 alice

# Set password after creating user
$ sudo passwd alice
New password: 
Retype new password: 
passwd: password updated successfully
```

> **Note**: On some systems (Ubuntu), use `adduser` for an interactive alternative.

---

## ✏️ Modifying Users: `usermod`

### Syntax

```bash
usermod [options] username
```

### Common Options

| Option | Description |
|--------|-------------|
| `-l NEWNAME` | Change username |
| `-d DIR` | Change home directory |
| `-m` | Move home directory contents (use with -d) |
| `-s SHELL` | Change shell |
| `-c COMMENT` | Change comment |
| `-g GROUP` | Change primary group |
| `-G GROUPS` | Set supplementary groups (replaces!) |
| `-aG GROUPS` | Add to supplementary groups |
| `-L` | Lock account |
| `-U` | Unlock account |

### Examples

```bash
# Change username
$ sudo usermod -l newname oldname

# Change home directory and move files
$ sudo usermod -d /home/newhome -m alice

# Change shell
$ sudo usermod -s /bin/zsh alice

# Add user to additional groups (IMPORTANT: use -aG, not -G)
$ sudo usermod -aG sudo alice
$ sudo usermod -aG docker,developers alice

# Lock user account
$ sudo usermod -L alice

# Unlock user account
$ sudo usermod -U alice
```

⚠️ **Warning**: Using `-G` without `-a` REPLACES all groups. Always use `-aG` to ADD groups.

---

## ❌ Deleting Users: `userdel`

### Syntax

```bash
userdel [options] username
```

### Examples

```bash
# Delete user (keeps home directory)
$ sudo userdel alice

# Delete user AND home directory
$ sudo userdel -r alice

# Force delete (even if logged in)
$ sudo userdel -f alice
```

---

## 🔑 Managing Passwords: `passwd`

### Syntax

```bash
passwd [options] [username]
```

### Examples

```bash
# Change your own password
$ passwd
Changing password for alice.
Current password: 
New password: 
Retype new password: 

# Change another user's password (requires root)
$ sudo passwd bob

# Lock account (disable password)
$ sudo passwd -l alice

# Unlock account
$ sudo passwd -u alice

# Force password change on next login
$ sudo passwd -e alice

# View password status
$ sudo passwd -S alice
alice P 01/15/2024 0 99999 7 -1 (Password set)
```

### Password Status Codes

| Code | Meaning |
|------|---------|
| P | Password is set |
| L | Locked |
| NP | No password |

---

## 👥 Managing Groups

### Create Group: `groupadd`

```bash
$ sudo groupadd developers
$ sudo groupadd -g 2000 testers  # Specific GID
```

### Modify Group: `groupmod`

```bash
# Rename group
$ sudo groupmod -n newname oldname

# Change GID
$ sudo groupmod -g 2001 developers
```

### Delete Group: `groupdel`

```bash
$ sudo groupdel developers
```

### Manage Group Members: `gpasswd`

```bash
# Add user to group
$ sudo gpasswd -a alice developers

# Remove user from group
$ sudo gpasswd -d alice developers

# Set group administrators
$ sudo gpasswd -A alice developers
```

---

## 🔓 Privilege Escalation

### `su` - Switch User

```bash
# Switch to root (old method)
$ su
Password: 
# 

# Switch to root with root's environment
$ su -

# Switch to another user
$ su - bob
Password: 
$

# Run single command as another user
$ su -c "ls /root" root
```

### `sudo` - Execute as Root

```bash
# Run command as root
$ sudo apt update

# Run command as another user
$ sudo -u bob ls /home/bob

# Open root shell
$ sudo -i
# 

# Edit as root
$ sudo nano /etc/hosts

# List sudo privileges
$ sudo -l
User alice may run the following commands:
    (ALL : ALL) ALL
```

### Sudo Configuration

Sudo is configured in `/etc/sudoers`. Edit with `visudo`:

```bash
$ sudo visudo
```

Common configurations:

```
# User can run any command
alice ALL=(ALL:ALL) ALL

# User can run specific commands
bob ALL=(ALL) /usr/bin/apt, /usr/bin/systemctl

# Group can run any command
%sudo ALL=(ALL:ALL) ALL

# No password required
alice ALL=(ALL) NOPASSWD: ALL
```

### `sudo` vs `su`

| Feature | `sudo` | `su` |
|---------|--------|------|
| Password needed | Your password | Root password |
| Logged | Yes | Limited |
| Granular control | Yes | No |
| Session | Single command | Full session |
| Preferred | ✅ Yes | Legacy |

---

## 📊 Quick Reference

| Task | Command |
|------|---------|
| View current user | `whoami` |
| View user info | `id username` |
| View groups | `groups` |
| Create user | `sudo useradd -m username` |
| Set password | `sudo passwd username` |
| Add to group | `sudo usermod -aG group user` |
| Delete user | `sudo userdel -r username` |
| Create group | `sudo groupadd groupname` |
| Run as root | `sudo command` |
| Switch to root | `sudo -i` |

---

## 📝 Summary

- ✅ Users have UID, GID, home directory, and shell
- ✅ User info stored in `/etc/passwd`, passwords in `/etc/shadow`
- ✅ `useradd -m` creates users, `usermod` modifies them
- ✅ `usermod -aG group user` adds user to groups
- ✅ `groups` and `id` show group memberships
- ✅ Use `sudo` for privilege escalation (better than `su`)

---

## 🏋️ Practice Exercises

1. **View user information:**
   ```bash
   whoami
   id
   groups
   cat /etc/passwd | grep $(whoami)
   ```

2. **Create a test user (requires sudo):**
   ```bash
   sudo useradd -m -c "Test User" testuser
   sudo passwd testuser
   sudo usermod -aG users testuser
   id testuser
   ```

3. **Manage groups:**
   ```bash
   sudo groupadd mygroup
   sudo usermod -aG mygroup $(whoami)
   groups
   ```

4. **Practice sudo:**
   ```bash
   sudo -l           # List your privileges
   sudo whoami       # Should output "root"
   sudo -u nobody whoami  # Run as nobody
   ```

5. **Clean up (if you created test user):**
   ```bash
   sudo userdel -r testuser
   sudo groupdel mygroup
   ```

---

## ➡️ Next Steps

Continue to [Module 09: Process Management](../09-process-management/README.md) to learn how to view and control running processes.

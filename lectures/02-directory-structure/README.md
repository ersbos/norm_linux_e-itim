# Module 02: Linux Directory Structure

## 🎯 Learning Objectives

By the end of this module, you will be able to:
- Understand the Filesystem Hierarchy Standard (FHS)
- Navigate the Linux directory tree
- Identify the purpose of key system directories
- Distinguish between absolute and relative paths
- Understand how Linux organizes files differently from Windows

## 📋 Prerequisites

- [Module 01: Introduction to Linux](../01-introduction/README.md)

---

## 🌳 The Linux Filesystem Tree

In Linux, **everything is organized in a single tree structure** starting from the root directory `/`.

```
/                           ← Root directory (the top)
├── bin/                    ← Essential user binaries
├── boot/                   ← Boot loader files
├── dev/                    ← Device files
├── etc/                    ← System configuration files
├── home/                   ← User home directories
│   ├── alice/
│   └── bob/
├── lib/                    ← Essential shared libraries
├── media/                  ← Removable media mount points
├── mnt/                    ← Temporary mount points
├── opt/                    ← Optional/add-on software
├── proc/                   ← Process and kernel info (virtual)
├── root/                   ← Root user's home directory
├── sbin/                   ← System binaries
├── srv/                    ← Service data
├── sys/                    ← System information (virtual)
├── tmp/                    ← Temporary files
├── usr/                    ← User programs and data
│   ├── bin/
│   ├── lib/
│   └── share/
└── var/                    ← Variable data (logs, cache)
```

### Key Difference from Windows

| Aspect | Windows | Linux |
|--------|---------|-------|
| Root | Multiple drives (C:\, D:\) | Single root `/` |
| Path separator | Backslash `\` | Forward slash `/` |
| Case sensitivity | No | **Yes** |
| Drive letters | C:, D:, E: | Mounted in directory tree |

> **Important**: In Linux, `File.txt` and `file.txt` are TWO DIFFERENT files!

---

## 📂 Essential Directories Explained

### `/` - Root Directory

The starting point of the entire filesystem. Everything branches from here.

```bash
$ ls /
bin  boot  dev  etc  home  lib  media  mnt  opt  proc  root  sbin  srv  sys  tmp  usr  var
```

---

### `/home` - User Home Directories

Each user has their own directory under `/home`:

```
/home/
├── alice/          ← Alice's personal files
│   ├── Documents/
│   ├── Downloads/
│   └── .bashrc     ← Alice's shell configuration
└── bob/            ← Bob's personal files
```

**Special shortcut**: The `~` symbol represents your home directory.

```bash
$ echo ~
/home/yourusername

$ cd ~            # Go to your home directory
$ ls ~/Documents  # List your Documents folder
```

---

### `/bin` and `/sbin` - Essential Binaries

| Directory | Contents | Used By |
|-----------|----------|---------|
| `/bin` | Essential user commands | All users |
| `/sbin` | System administration commands | Root/admins |

```bash
# Commands in /bin - available to everyone
/bin/ls
/bin/cp
/bin/cat

# Commands in /sbin - system administration
/sbin/ifconfig
/sbin/fdisk
/sbin/reboot
```

---

### `/etc` - Configuration Files

System-wide configuration files. This is your go-to for configuring services.

```
/etc/
├── passwd          ← User account information
├── shadow          ← Encrypted passwords
├── group           ← Group information
├── hostname        ← System hostname
├── hosts           ← Static host lookup
├── fstab           ← Filesystem mount table
├── ssh/            ← SSH configuration
│   └── sshd_config
└── apt/            ← Package manager config (Debian/Ubuntu)
    └── sources.list
```

```bash
# View system users
$ cat /etc/passwd

# View hostname
$ cat /etc/hostname
mycomputer
```

---

### `/var` - Variable Data

Data that changes during system operation:

```
/var/
├── log/            ← System logs
│   ├── syslog
│   ├── auth.log
│   └── dmesg
├── cache/          ← Application cache
├── mail/           ← User mailboxes
├── spool/          ← Printer and mail queues
└── www/            ← Web server files (often)
```

```bash
# View recent system logs
$ tail /var/log/syslog

# Check authentication logs
$ sudo cat /var/log/auth.log
```

---

### `/tmp` - Temporary Files

Temporary files created by programs. **Cleared on reboot** on most systems.

```bash
# Create a temporary file
$ touch /tmp/myfile.txt

# Anyone can write here (with restrictions)
$ ls -la /tmp
drwxrwxrwt 10 root root 4096 Jan 1 12:00 .
```

---

### `/dev` - Device Files

Linux represents **hardware devices as files**:

```
/dev/
├── sda             ← First hard drive
├── sda1            ← First partition of sda
├── sdb             ← Second hard drive
├── tty*            ← Terminal devices
├── null            ← Discards all data (black hole)
├── zero            ← Produces infinite zeros
├── random          ← Random number generator
└── usb/            ← USB devices
```

```bash
# Discard output (send to black hole)
$ command > /dev/null

# List block devices
$ lsblk
NAME   MAJ:MIN RM  SIZE RO TYPE MOUNTPOINT
sda      8:0    0  100G  0 disk 
├─sda1   8:1    0   99G  0 part /
└─sda2   8:2    0    1G  0 part [SWAP]
```

---

### `/proc` and `/sys` - Virtual Filesystems

These directories don't exist on disk – they're generated by the kernel in real-time:

```bash
# CPU information
$ cat /proc/cpuinfo

# Memory information
$ cat /proc/meminfo

# Kernel version
$ cat /proc/version

# List running processes (each PID is a directory)
$ ls /proc | head
1
2
3
acpi
buddyinfo
```

---

### `/usr` - User Programs

Second-level hierarchy for user applications (not "user" as in users, originally meant "Unix System Resources"):

```
/usr/
├── bin/            ← User commands (non-essential)
├── sbin/           ← System commands (non-essential)
├── lib/            ← Libraries
├── local/          ← Locally installed software
│   ├── bin/
│   └── lib/
├── share/          ← Architecture-independent data
│   ├── doc/
│   └── man/
└── include/        ← Header files for C/C++
```

---

### `/opt` - Optional Software

Third-party and add-on software packages:

```bash
/opt/
├── google/
│   └── chrome/
├── slack/
└── zoom/
```

---

### `/boot` - Boot Files

Files needed to start the system:

```
/boot/
├── vmlinuz-*       ← Linux kernel image
├── initrd.img-*    ← Initial RAM disk
└── grub/           ← Bootloader configuration
```

---

### `/mnt` and `/media` - Mount Points

| Directory | Purpose |
|-----------|---------|
| `/mnt` | Temporary manual mounts |
| `/media` | Auto-mounted removable media |

```bash
# USB drive auto-mounted
/media/username/USB_DRIVE/

# Manually mount a partition
$ sudo mount /dev/sdb1 /mnt
```

---

## 🛤️ Paths: Absolute vs Relative

### Absolute Path
Starts from root `/` – complete path from the beginning:

```bash
/home/alice/Documents/report.txt
/etc/ssh/sshd_config
/var/log/syslog
```

### Relative Path
Relative to your **current location**:

```bash
# If you're in /home/alice
Documents/report.txt    # Same as /home/alice/Documents/report.txt

# Go up one directory
../bob/file.txt         # Same as /home/bob/file.txt
```

### Special Path Symbols

| Symbol | Meaning | Example |
|--------|---------|---------|
| `/` | Root directory | `cd /` |
| `~` | Home directory | `cd ~` or `cd ~/Documents` |
| `.` | Current directory | `./script.sh` |
| `..` | Parent directory | `cd ..` |
| `-` | Previous directory | `cd -` |

```bash
# Examples
$ pwd
/home/alice/Documents

$ cd ..          # Go to /home/alice
$ cd ../..       # Go to /home
$ cd ~           # Go to /home/alice
$ cd -           # Go back to /home/alice/Documents
```

---

## 📊 Quick Reference Table

| Directory | Purpose | Example Contents |
|-----------|---------|------------------|
| `/` | Root | Everything |
| `/bin` | Essential commands | ls, cp, cat |
| `/sbin` | System commands | fdisk, reboot |
| `/etc` | Configuration | passwd, fstab |
| `/home` | User directories | /home/alice |
| `/root` | Root's home | Root user files |
| `/var` | Variable data | Logs, cache |
| `/tmp` | Temporary files | Cleared on boot |
| `/usr` | User programs | Most applications |
| `/opt` | Optional software | Third-party apps |
| `/dev` | Devices | sda, tty, null |
| `/proc` | Process info | Virtual filesystem |
| `/boot` | Boot files | Kernel, bootloader |
| `/mnt` | Mount point | Manual mounts |
| `/media` | Removable media | USB, CD |

---

## 📝 Summary

- ✅ Linux uses a single tree structure starting from `/`
- ✅ Everything branches from the root directory
- ✅ Each directory has a specific purpose (FHS standard)
- ✅ Absolute paths start with `/`, relative paths don't
- ✅ Special symbols: `~` (home), `.` (current), `..` (parent)
- ✅ Even hardware devices appear as files in `/dev`

---

## 🏋️ Practice Exercises

1. Open a terminal and explore the root directory:
   ```bash
   ls /
   ls -la /
   ```

2. Navigate to different directories:
   ```bash
   cd /etc
   pwd
   ls
   cd ~
   pwd
   ```

3. View contents of some important files:
   ```bash
   cat /etc/hostname
   cat /etc/os-release
   cat /proc/cpuinfo | head -20
   ```

4. Practice with relative paths:
   ```bash
   cd ~
   mkdir -p test/subdir
   cd test/subdir
   pwd
   cd ../..
   pwd
   ```

---

## ➡️ Next Steps

Continue to [Module 03: Basic Commands](../03-basic-commands/README.md) to learn essential navigation and information commands.

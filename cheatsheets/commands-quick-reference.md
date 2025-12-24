# 📋 Linux Commands Quick Reference

A comprehensive cheat sheet for essential Linux commands.

---

## 📂 Navigation

| Command | Description | Example |
|---------|-------------|---------|
| `pwd` | Print working directory | `pwd` |
| `cd` | Change directory | `cd /var/log` |
| `cd ..` | Go up one directory | `cd ../..` |
| `cd ~` | Go to home directory | `cd ~` |
| `cd -` | Go to previous directory | `cd -` |
| `ls` | List directory contents | `ls -la` |
| `ls -l` | Long listing format | `ls -lh` |
| `ls -a` | Show hidden files | `ls -la` |

---

## 📄 File Operations

| Command | Description | Example |
|---------|-------------|---------|
| `touch` | Create empty file | `touch file.txt` |
| `mkdir` | Create directory | `mkdir -p dir/subdir` |
| `cp` | Copy file/directory | `cp -r src/ dest/` |
| `mv` | Move/rename | `mv old.txt new.txt` |
| `rm` | Remove file | `rm file.txt` |
| `rm -r` | Remove directory | `rm -rf folder/` |
| `ln -s` | Create symbolic link | `ln -s target link` |

---

## 👁️ Viewing Files

| Command | Description | Example |
|---------|-------------|---------|
| `cat` | Display file contents | `cat file.txt` |
| `less` | Page through file | `less file.txt` |
| `head` | Show first lines | `head -20 file.txt` |
| `tail` | Show last lines | `tail -20 file.txt` |
| `tail -f` | Follow file updates | `tail -f log.txt` |
| `wc` | Count lines/words | `wc -l file.txt` |

---

## 🔍 Searching

| Command | Description | Example |
|---------|-------------|---------|
| `grep` | Search text in files | `grep "error" log.txt` |
| `grep -r` | Recursive search | `grep -r "TODO" ./` |
| `grep -i` | Case-insensitive | `grep -i "error" log` |
| `find` | Find files | `find . -name "*.txt"` |
| `find -type` | Find by type | `find . -type d` |
| `locate` | Fast file search | `locate config` |
| `which` | Locate command | `which python` |

---

## 🔐 Permissions

| Command | Description | Example |
|---------|-------------|---------|
| `chmod` | Change permissions | `chmod 755 script.sh` |
| `chmod +x` | Add execute | `chmod +x script.sh` |
| `chown` | Change owner | `chown user:group file` |
| `chgrp` | Change group | `chgrp users file` |

### Permission Numbers
```
r=4, w=2, x=1
755 = rwxr-xr-x
644 = rw-r--r--
700 = rwx------
600 = rw-------
```

---

## 👤 Users & Groups

| Command | Description | Example |
|---------|-------------|---------|
| `whoami` | Current user | `whoami` |
| `id` | User/group IDs | `id username` |
| `groups` | Show groups | `groups` |
| `useradd` | Add user | `sudo useradd -m user` |
| `usermod` | Modify user | `sudo usermod -aG sudo user` |
| `passwd` | Change password | `passwd` |
| `su` | Switch user | `su - username` |
| `sudo` | Run as root | `sudo command` |

---

## ⚙️ Process Management

| Command | Description | Example |
|---------|-------------|---------|
| `ps` | List processes | `ps aux` |
| `ps aux` | All processes | `ps aux \| grep nginx` |
| `top` | Process monitor | `top` |
| `htop` | Better monitor | `htop` |
| `kill` | Kill process | `kill PID` |
| `kill -9` | Force kill | `kill -9 PID` |
| `killall` | Kill by name | `killall firefox` |
| `bg` | Background job | `bg %1` |
| `fg` | Foreground job | `fg %1` |
| `jobs` | List jobs | `jobs` |
| `&` | Run in background | `command &` |

---

## 📦 Compression

| Command | Description | Example |
|---------|-------------|---------|
| `tar -czvf` | Create .tar.gz | `tar -czvf archive.tar.gz dir/` |
| `tar -xzvf` | Extract .tar.gz | `tar -xzvf archive.tar.gz` |
| `tar -tvf` | List contents | `tar -tvf archive.tar.gz` |
| `gzip` | Compress file | `gzip file.txt` |
| `gunzip` | Decompress | `gunzip file.txt.gz` |
| `zip` | Create zip | `zip -r archive.zip dir/` |
| `unzip` | Extract zip | `unzip archive.zip` |

---

## 📥 Package Management

### Debian/Ubuntu (apt)
| Command | Description |
|---------|-------------|
| `apt update` | Update package list |
| `apt upgrade` | Upgrade packages |
| `apt install pkg` | Install package |
| `apt remove pkg` | Remove package |
| `apt search keyword` | Search packages |
| `apt show pkg` | Package info |

### RHEL/CentOS/Fedora (dnf/yum)
| Command | Description |
|---------|-------------|
| `dnf install pkg` | Install package |
| `dnf remove pkg` | Remove package |
| `dnf update` | Update all |
| `dnf search keyword` | Search packages |

---

## 🔗 Pipes & Redirection

| Operator | Description | Example |
|----------|-------------|---------|
| `\|` | Pipe output | `ls \| grep txt` |
| `>` | Redirect (overwrite) | `echo "hi" > file` |
| `>>` | Redirect (append) | `echo "hi" >> file` |
| `<` | Input redirect | `wc -l < file.txt` |
| `2>` | Redirect stderr | `cmd 2> errors.txt` |
| `&>` | Redirect all | `cmd &> output.txt` |
| `2>&1` | stderr to stdout | `cmd > log 2>&1` |

---

## 🔧 Filters

| Command | Description | Example |
|---------|-------------|---------|
| `sort` | Sort lines | `sort -n file.txt` |
| `uniq` | Remove duplicates | `sort \| uniq -c` |
| `cut` | Extract fields | `cut -d: -f1 /etc/passwd` |
| `tr` | Translate chars | `tr 'a-z' 'A-Z'` |
| `awk` | Pattern processing | `awk '{print $1}'` |
| `sed` | Stream editor | `sed 's/old/new/g'` |
| `tee` | Split output | `cmd \| tee file.txt` |

---

## 💻 System Info

| Command | Description |
|---------|-------------|
| `uname -a` | System information |
| `hostname` | System hostname |
| `uptime` | System uptime |
| `df -h` | Disk usage |
| `du -sh` | Directory size |
| `free -h` | Memory usage |
| `lscpu` | CPU info |
| `lsblk` | Block devices |

---

## 🌐 Network

| Command | Description |
|---------|-------------|
| `ip addr` | IP addresses |
| `ping host` | Test connectivity |
| `curl url` | HTTP request |
| `wget url` | Download file |
| `ss -tuln` | Open ports |
| `netstat -tlnp` | Network stats |

---

## ⌨️ Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `Ctrl+C` | Cancel command |
| `Ctrl+Z` | Suspend job |
| `Ctrl+D` | Exit / EOF |
| `Ctrl+L` | Clear screen |
| `Ctrl+R` | Search history |
| `Ctrl+A` | Beginning of line |
| `Ctrl+E` | End of line |
| `Tab` | Auto-complete |
| `↑ / ↓` | History navigation |

---

## 🔄 Common Patterns

```bash
# Find and delete
find . -name "*.tmp" -delete

# Search in results
ps aux | grep nginx

# Count lines
cat file | wc -l

# Unique sorted list
sort file | uniq

# Replace in file
sed -i 's/old/new/g' file

# Download and extract
wget url.tar.gz && tar -xzvf file.tar.gz

# Backup with date
tar -czvf backup-$(date +%Y%m%d).tar.gz dir/
```

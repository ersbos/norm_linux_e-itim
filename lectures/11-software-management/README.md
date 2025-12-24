# Module 11: Software Management

## 🎯 Learning Objectives

By the end of this module, you will be able to:
- Understand package managers and repositories
- Install, update, and remove software packages
- Use both APT (Debian/Ubuntu) and YUM/DNF (RHEL/CentOS/Fedora)
- Manage software from source when needed
- Search for and get information about packages

## 📋 Prerequisites

- [Module 10: File Compression](../10-file-compression/README.md)

---

## 📦 Understanding Package Management

### What is a Package?

A **package** is a compressed archive containing:
- Program files (binaries, libraries)
- Configuration files
- Documentation
- Installation scripts
- Dependency information

### Package Managers

| Distribution Family | Low-Level Tool | High-Level Tool |
|--------------------|--------------------|-----------------|
| Debian, Ubuntu, Mint | `dpkg` | `apt`, `apt-get` |
| RHEL, CentOS, Fedora | `rpm` | `yum`, `dnf` |
| Arch Linux | `pacman` | `pacman` |
| Alpine | `apk` | `apk` |

---

## 🔵 APT - Debian/Ubuntu

### Repository Management

```bash
# View repository sources
$ cat /etc/apt/sources.list
$ ls /etc/apt/sources.list.d/

# Update package list (do this first!)
$ sudo apt update
```

### Installing Packages

```bash
# Install a package
$ sudo apt install package-name

# Install multiple packages
$ sudo apt install vim git curl

# Install without prompts
$ sudo apt install -y package-name

# Install specific version
$ sudo apt install package-name=version

# Install .deb file
$ sudo apt install ./package.deb
# Or
$ sudo dpkg -i package.deb
$ sudo apt install -f  # Fix dependencies if needed
```

### Removing Packages

```bash
# Remove package (keep config files)
$ sudo apt remove package-name

# Remove package AND config files
$ sudo apt purge package-name

# Remove unused dependencies
$ sudo apt autoremove

# Remove with autoremove
$ sudo apt remove --autoremove package-name
```

### Updating System

```bash
# Update package list
$ sudo apt update

# Upgrade installed packages
$ sudo apt upgrade

# Full upgrade (handles dependency changes)
$ sudo apt full-upgrade

# Single command: update and upgrade
$ sudo apt update && sudo apt upgrade -y
```

### Searching and Information

```bash
# Search for packages
$ apt search keyword
$ apt search "web server"

# Show package details
$ apt show package-name

# List installed packages
$ apt list --installed
$ apt list --installed | grep vim

# List upgradable packages
$ apt list --upgradable

# Check which package provides a file
$ apt-file search /usr/bin/vim

# Check package dependencies
$ apt depends package-name

# Check reverse dependencies
$ apt rdepends package-name
```

### Cache Management

```bash
# Show disk space used by cache
$ sudo du -sh /var/cache/apt/

# Clean downloaded package cache
$ sudo apt clean

# Remove old package versions
$ sudo apt autoclean
```

---

## 🔴 YUM/DNF - RHEL/CentOS/Fedora

> **Note**: `dnf` is the successor to `yum`. On newer systems (Fedora, RHEL 8+, CentOS 8+), use `dnf`. On older systems, use `yum`. The syntax is nearly identical.

### Installing Packages

```bash
# Install a package
$ sudo dnf install package-name
$ sudo yum install package-name

# Install without prompts
$ sudo dnf install -y package-name

# Install local RPM file
$ sudo dnf install ./package.rpm

# Install group of packages
$ sudo dnf group install "Development Tools"
```

### Removing Packages

```bash
# Remove package
$ sudo dnf remove package-name

# Remove with unused dependencies
$ sudo dnf autoremove package-name

# Clean up
$ sudo dnf autoremove
```

### Updating System

```bash
# Check for updates
$ sudo dnf check-update

# Update all packages
$ sudo dnf update
$ sudo dnf upgrade  # Same as update

# Update specific package
$ sudo dnf update package-name

# Upgrade to new distribution version
$ sudo dnf system-upgrade
```

### Searching and Information

```bash
# Search for packages
$ dnf search keyword

# Show package info
$ dnf info package-name

# List installed packages
$ dnf list installed

# List available packages
$ dnf list available

# Check which package provides a file
$ dnf provides /usr/bin/vim

# Show package dependencies
$ dnf deplist package-name

# Show package history
$ dnf history
$ dnf history info 25
```

### Repository Management

```bash
# List enabled repositories
$ dnf repolist

# List all repositories
$ dnf repolist all

# Enable/disable repository
$ sudo dnf config-manager --enable repo-name
$ sudo dnf config-manager --disable repo-name

# Add a repository
$ sudo dnf config-manager --add-repo URL
```

---

## 🔧 Low-Level Package Tools

### `dpkg` - Debian Package Manager

Direct manipulation of .deb packages (no dependency resolution):

```bash
# Install
$ sudo dpkg -i package.deb

# Remove
$ sudo dpkg -r package-name

# Purge (remove with config)
$ sudo dpkg -P package-name

# List installed packages
$ dpkg -l

# List files in package
$ dpkg -L package-name

# Find package owning a file
$ dpkg -S /path/to/file

# Package status
$ dpkg -s package-name
```

### `rpm` - RPM Package Manager

```bash
# Install
$ sudo rpm -i package.rpm
$ sudo rpm -ivh package.rpm  # verbose with progress

# Upgrade (or install if not present)
$ sudo rpm -U package.rpm

# Remove
$ sudo rpm -e package-name

# Query installed packages
$ rpm -qa
$ rpm -qa | grep vim

# Query package info
$ rpm -qi package-name

# List files in installed package
$ rpm -ql package-name

# List files in RPM file
$ rpm -qlp package.rpm

# Find package owning a file
$ rpm -qf /path/to/file

# Verify package
$ rpm -V package-name
```

---

## 🌐 Other Installation Methods

### Snap Packages

```bash
# Install snap support
$ sudo apt install snapd

# Search
$ snap find package-name

# Install
$ sudo snap install package-name

# List installed
$ snap list

# Update
$ sudo snap refresh

# Remove
$ sudo snap remove package-name
```

### Flatpak

```bash
# Install flatpak support
$ sudo apt install flatpak

# Add Flathub repository
$ flatpak remote-add --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo

# Search
$ flatpak search application

# Install
$ flatpak install flathub app.name

# Run
$ flatpak run app.name

# List installed
$ flatpak list

# Update
$ flatpak update

# Remove
$ flatpak uninstall app.name
```

### From Source

```bash
# Typical compile from source workflow
$ wget https://example.com/software.tar.gz
$ tar -xzvf software.tar.gz
$ cd software/
$ ./configure
$ make
$ sudo make install

# Or with CMake
$ mkdir build && cd build
$ cmake ..
$ make
$ sudo make install
```

---

## 📊 Quick Reference

### Debian/Ubuntu (APT)

| Task | Command |
|------|---------|
| Update package list | `sudo apt update` |
| Install package | `sudo apt install pkg` |
| Remove package | `sudo apt remove pkg` |
| Remove + config | `sudo apt purge pkg` |
| Upgrade all | `sudo apt upgrade` |
| Search | `apt search keyword` |
| Package info | `apt show pkg` |
| List installed | `apt list --installed` |
| Clean cache | `sudo apt clean` |
| Remove unused | `sudo apt autoremove` |

### RHEL/CentOS/Fedora (DNF/YUM)

| Task | Command |
|------|---------|
| Update package list | (automatic with dnf) |
| Install package | `sudo dnf install pkg` |
| Remove package | `sudo dnf remove pkg` |
| Upgrade all | `sudo dnf upgrade` |
| Search | `dnf search keyword` |
| Package info | `dnf info pkg` |
| List installed | `dnf list installed` |
| Clean cache | `sudo dnf clean all` |
| Remove unused | `sudo dnf autoremove` |

---

## 📝 Summary

- ✅ Always `apt update` before installing on Debian/Ubuntu
- ✅ `apt install` and `dnf install` handle dependencies automatically
- ✅ Use `apt purge` or `apt remove --purge` to remove config files
- ✅ `apt autoremove` cleans up unused dependencies
- ✅ `dpkg` and `rpm` are low-level tools for direct package manipulation
- ✅ Snap and Flatpak provide cross-distribution packages

---

## 🏋️ Practice Exercises

1. **Basic package management (Debian/Ubuntu):**
   ```bash
   sudo apt update
   apt search text editor
   sudo apt install nano
   apt show nano
   sudo apt remove nano
   ```

2. **Explore installed packages:**
   ```bash
   dpkg -l | head -20
   dpkg -L bash | head -10
   dpkg -S /bin/ls
   ```

3. **Check for updates:**
   ```bash
   sudo apt update
   apt list --upgradable
   ```

4. **Clean up system:**
   ```bash
   sudo apt autoremove
   sudo apt clean
   ```

---

## ➡️ Next Steps

Continue to [Module 12: Text Editors - Vi/Vim](../12-text-editors/README.md) to learn how to use the powerful vi/vim text editor.

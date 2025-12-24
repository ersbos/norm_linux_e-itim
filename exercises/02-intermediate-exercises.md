# 🏋️ Intermediate Exercises

Practice exercises for **Modules 7-11** (System Administration Basics & Tools).

---

## 📋 Prerequisites

- Completed Modules 7-11
- Completed Basic Exercises
- Access to a Linux terminal (some require sudo)

---

## Exercise 1: Understanding Permissions

**Objective**: Read and understand file permissions.

### Tasks

1. Create a test directory and files:
   ```bash
   mkdir -p ~/perm_practice
   cd ~/perm_practice
   touch file1.txt file2.sh file3.secret
   ```

2. View current permissions:
   ```bash
   ls -l
   ```

3. Answer these questions about the output:
   - Who owns these files?
   - What are the current permissions?
   - What can the owner do? Group? Others?

4. View permissions of system files:
   ```bash
   ls -l /etc/passwd
   ls -l /etc/shadow
   ls -l /bin/ls
   ```

### Questions

1. Why is `/etc/shadow` more restrictive than `/etc/passwd`?
2. What permission does `/bin/ls` have that makes it executable?

---

## Exercise 2: Changing Permissions

**Objective**: Modify file permissions using chmod.

### Tasks

1. Make file2.sh executable:
   ```bash
   chmod +x file2.sh
   ls -l file2.sh
   ```

2. Remove write permission for others:
   ```bash
   chmod o-w file1.txt
   ls -l file1.txt
   ```

3. Set specific permissions using octal:
   ```bash
   chmod 644 file1.txt     # rw-r--r--
   chmod 755 file2.sh      # rwxr-xr-x
   chmod 600 file3.secret  # rw-------
   ls -l
   ```

4. Test the permissions:
   ```bash
   # Create a simple script
   echo '#!/bin/bash' > file2.sh
   echo 'echo "Hello from script"' >> file2.sh
   
   # Run it
   ./file2.sh
   ```

5. Experiment with removing your own read permission:
   ```bash
   chmod u-r file1.txt
   cat file1.txt  # What happens?
   chmod u+r file1.txt  # Restore
   ```

---

## Exercise 3: User Information

**Objective**: Explore user and group information.

### Tasks

1. Get information about yourself:
   ```bash
   whoami
   id
   groups
   ```

2. View the passwd file entry for yourself:
   ```bash
   grep $(whoami) /etc/passwd
   ```

3. Parse the output:
   ```bash
   grep $(whoami) /etc/passwd | cut -d: -f1,3,4,6,7
   # username:uid:gid:home:shell
   ```

4. View all groups you belong to:
   ```bash
   id -Gn
   ```

5. View a specific group:
   ```bash
   grep "sudo\|wheel" /etc/group
   ```

---

## Exercise 4: Process Viewing

**Objective**: Monitor and understand processes.

### Tasks

1. View your running processes:
   ```bash
   ps
   ps aux | grep $(whoami)
   ```

2. Start a background process:
   ```bash
   sleep 300 &
   echo "PID of sleep: $!"
   ```

3. View it in process list:
   ```bash
   ps aux | grep sleep
   jobs
   ```

4. Use top to monitor processes:
   ```bash
   top
   # Press 'q' to quit
   # Try: 'M' (sort by memory), 'P' (sort by CPU), '1' (CPU cores)
   ```

5. Kill the sleep process:
   ```bash
   kill %1
   # or
   kill $(pgrep sleep)
   ```

---

## Exercise 5: Job Control

**Objective**: Manage foreground and background jobs.

### Tasks

1. Start a long-running command in foreground:
   ```bash
   sleep 100
   ```

2. Suspend it with `Ctrl+Z`:
   ```
   ^Z
   [1]+  Stopped                 sleep 100
   ```

3. View jobs:
   ```bash
   jobs
   ```

4. Resume in background:
   ```bash
   bg %1
   ```

5. Start another background job:
   ```bash
   sleep 200 &
   ```

6. View all jobs:
   ```bash
   jobs
   ```

7. Bring job to foreground:
   ```bash
   fg %2
   # Then Ctrl+C to cancel
   ```

8. Clean up:
   ```bash
   kill %1
   ```

---

## Exercise 6: Compression Basics

**Objective**: Create and extract archives.

### Setup

```bash
mkdir -p ~/archive_practice
cd ~/archive_practice
mkdir project
echo "Config file" > project/config.txt
echo "Data file" > project/data.txt
echo "README" > project/README.md
```

### Tasks

1. Create a tar archive:
   ```bash
   tar -cvf project.tar project/
   ls -lh project.tar
   ```

2. Create a gzip compressed archive:
   ```bash
   tar -czvf project.tar.gz project/
   ls -lh project.tar.gz
   ```

3. Compare sizes:
   ```bash
   ls -lh project.tar project.tar.gz
   ```

4. List contents without extracting:
   ```bash
   tar -tvf project.tar.gz
   ```

5. Extract to a new directory:
   ```bash
   mkdir extracted
   tar -xzvf project.tar.gz -C extracted/
   ls -R extracted/
   ```

6. Create a zip file:
   ```bash
   zip -r project.zip project/
   unzip -l project.zip
   ```

---

## Exercise 7: Package Information

**Objective**: Explore package management (Debian/Ubuntu).

### Tasks

1. Update package list:
   ```bash
   sudo apt update
   ```

2. Search for a package:
   ```bash
   apt search htop
   apt search tree
   ```

3. Show package information:
   ```bash
   apt show htop
   apt show vim
   ```

4. List installed packages:
   ```bash
   dpkg -l | head -20
   apt list --installed | wc -l
   ```

5. Find which package owns a file:
   ```bash
   dpkg -S /bin/ls
   dpkg -S /usr/bin/vim
   ```

6. (Optional) Install a useful tool:
   ```bash
   sudo apt install tree
   tree ~/archive_practice
   ```

---

## Exercise 8: Process Signals

**Objective**: Understand process signals.

### Tasks

1. Create a script that handles signals:
   ```bash
   cat > ~/signal_test.sh << 'EOF'
   #!/bin/bash
   echo "PID: $$"
   echo "Send signals to test (use another terminal)"
   
   trap "echo 'Received SIGINT (Ctrl+C)'" SIGINT
   trap "echo 'Received SIGTERM'" SIGTERM
   trap "echo 'Received SIGHUP'" SIGHUP
   
   count=0
   while true; do
       echo "Running... $count"
       ((count++))
       sleep 2
   done
   EOF
   chmod +x ~/signal_test.sh
   ```

2. Run the script:
   ```bash
   ~/signal_test.sh
   ```

3. In another terminal, send signals:
   ```bash
   # Get the PID
   pgrep -f signal_test.sh
   
   # Send SIGTERM
   kill -15 <PID>
   
   # Send SIGINT
   kill -2 <PID>
   
   # Force kill with SIGKILL
   kill -9 <PID>
   ```

---

## Exercise 9: Process Priority

**Objective**: Work with process priorities.

### Tasks

1. Start a low-priority process:
   ```bash
   nice -n 15 sleep 60 &
   ```

2. View its priority:
   ```bash
   ps -o pid,ni,cmd -p $!
   ```

3. Start a CPU-intensive process with nice:
   ```bash
   nice -n 10 sha256sum /dev/urandom &
   ```

4. View in top:
   ```bash
   top
   # Look at the NI column
   # Press 'q' to quit
   ```

5. Kill the processes:
   ```bash
   killall sha256sum
   killall sleep
   ```

---

## Exercise 10: Combined Practice

**Objective**: Combine skills from this section.

### Scenario

Create a backup script that:
1. Creates a timestamped backup directory
2. Copies important files
3. Compresses the backup
4. Sets appropriate permissions

### Solution

```bash
#!/bin/bash
# Create this script

BACKUP_NAME="backup_$(date +%Y%m%d_%H%M%S)"
BACKUP_DIR=~/backups
SOURCE_DIR=~/archive_practice

# Create backup directory
mkdir -p "$BACKUP_DIR"

# Copy files
cp -r "$SOURCE_DIR" "$BACKUP_DIR/$BACKUP_NAME"

# Compress
cd "$BACKUP_DIR"
tar -czvf "${BACKUP_NAME}.tar.gz" "$BACKUP_NAME"

# Set permissions (owner only)
chmod 600 "${BACKUP_NAME}.tar.gz"

# Remove uncompressed copy
rm -rf "$BACKUP_NAME"

# Show result
ls -lh "$BACKUP_DIR"
echo "Backup created: ${BACKUP_NAME}.tar.gz"
```

---

## 🧹 Cleanup

```bash
rm -rf ~/perm_practice
rm -rf ~/archive_practice
rm -rf ~/backups
rm ~/signal_test.sh
```

---

## ✅ Self-Assessment

You should now be able to:

- [ ] Read and modify file permissions
- [ ] Understand user and group concepts
- [ ] View and manage processes
- [ ] Use job control (fg, bg, jobs)
- [ ] Create and extract archives
- [ ] Query package information
- [ ] Work with process signals and priorities

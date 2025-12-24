# Module 09: Process Management

## 🎯 Learning Objectives

By the end of this module, you will be able to:
- Understand what processes are and how they work
- View running processes with `ps`, `top`, and `htop`
- Control processes (start, stop, kill)
- Manage foreground and background jobs
- Understand process signals

## 📋 Prerequisites

- [Module 08: User Management](../08-user-management/README.md)

---

## ⚙️ Understanding Processes

A **process** is a running instance of a program. Every process has:

- **PID** - Process ID (unique identifier)
- **PPID** - Parent Process ID
- **User** - Owner of the process
- **State** - Running, sleeping, stopped, zombie
- **Priority** - Relative importance

### Process States

| State | Description |
|-------|-------------|
| R | Running or runnable |
| S | Sleeping (waiting for event) |
| D | Uninterruptible sleep (I/O) |
| T | Stopped (suspended) |
| Z | Zombie (terminated, awaiting cleanup) |

---

## 📊 Viewing Processes: `ps`

### Basic Usage

```bash
# Processes in current terminal
$ ps
  PID TTY          TIME CMD
 1234 pts/0    00:00:00 bash
 5678 pts/0    00:00:00 ps

# All processes (BSD style)
$ ps aux
USER       PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
root         1  0.0  0.1 168936 11524 ?        Ss   Jan14   0:05 /sbin/init
alice     1234  0.0  0.1  21456  4512 pts/0    Ss   10:00   0:00 -bash
...

# All processes (System V style)
$ ps -ef
UID        PID  PPID  C STIME TTY          TIME CMD
root         1     0  0 Jan14 ?        00:00:05 /sbin/init
alice     1234  1233  0 10:00 pts/0    00:00:00 -bash
```

### Understanding `ps aux` Output

```
USER       PID  %CPU %MEM    VSZ   RSS TTY   STAT START TIME COMMAND
│          │     │    │       │     │    │     │     │    │    │
└─ Owner   │     │    │       │     │    │     │     │    │    └─ Command
           │     │    │       │     │    │     │     │    └─ CPU time used
           │     │    │       │     │    │     │     └─ Start time
           │     │    │       │     │    │     └─ State
           │     │    │       │     │    └─ Terminal
           │     │    │       │     └─ Resident Set Size (KB)
           │     │    │       └─ Virtual memory size (KB)
           │     │    └─ Memory percentage
           │     └─ CPU percentage
           └─ Process ID
```

### Common ps Options

```bash
# User-oriented format (all processes)
$ ps aux

# Full listing format
$ ps -ef

# Show process hierarchy (tree)
$ ps -ejH
$ ps axjf

# Show specific user's processes
$ ps -u alice
$ ps aux | grep alice

# Show specific process by PID
$ ps -p 1234

# Show specific columns
$ ps -eo pid,user,cmd
  PID USER    CMD
    1 root    /sbin/init
 1234 alice   -bash
```

---

## 🔝 Real-time Monitoring: `top`

Interactive process viewer that updates in real-time.

```bash
$ top
```

**Display:**
```
top - 14:30:00 up 5 days, 3:45,  2 users,  load average: 0.08, 0.03, 0.01
Tasks: 203 total,   1 running, 202 sleeping,   0 stopped,   0 zombie
%Cpu(s):  2.0 us,  1.0 sy,  0.0 ni, 97.0 id,  0.0 wa,  0.0 hi,  0.0 si
MiB Mem :  16000.0 total,  8000.0 free,  4000.0 used,  4000.0 buff/cache
MiB Swap:   2000.0 total,  2000.0 free,     0.0 used. 11000.0 avail Mem 

  PID USER      PR  NI    VIRT    RES    SHR S  %CPU  %MEM     TIME+ COMMAND
 1234 alice     20   0  512000  50000  30000 S   2.0   0.3   1:23.45 firefox
```

### Top Interactive Commands

| Key | Action |
|-----|--------|
| `q` | Quit |
| `h` | Help |
| `k` | Kill process (prompts for PID) |
| `r` | Renice (change priority) |
| `u` | Filter by user |
| `M` | Sort by memory |
| `P` | Sort by CPU |
| `T` | Sort by time |
| `1` | Toggle individual CPU cores |
| `c` | Show full command path |
| `Space` | Refresh immediately |

### Top Command Line Options

```bash
# Update every 2 seconds
$ top -d 2

# Show specific user's processes
$ top -u alice

# Run in batch mode (for scripts)
$ top -bn1 | head -20
```

---

## 🎨 Better Monitoring: `htop`

An improved version of `top` with a colorful, interactive interface.

```bash
$ htop
```

**Features:**
- Colorful output
- Mouse support
- Horizontal and vertical scrolling
- Visual CPU and memory meters
- Tree view (F5)
- Search (F3)
- Filter (F4)
- Kill with menu (F9)

> **Note**: `htop` may need to be installed: `sudo apt install htop`

---

## 🎯 Finding Processes

### `pgrep` - Find Process IDs

```bash
# Find PIDs by name
$ pgrep firefox
1234
2345

# Show full info
$ pgrep -a firefox
1234 /usr/bin/firefox
2345 /usr/bin/firefox --new-tab

# Find by user
$ pgrep -u alice

# Find exact match
$ pgrep -x bash
```

### `pidof` - Get PID of Program

```bash
$ pidof firefox
1234 2345

$ pidof nginx
```

---

## 💀 Terminating Processes

### `kill` - Send Signal to Process

**Syntax:**
```bash
kill [signal] PID
```

**Common Signals:**

| Signal | Number | Description |
|--------|--------|-------------|
| SIGTERM | 15 | Graceful termination (default) |
| SIGKILL | 9 | Force kill (cannot be ignored) |
| SIGHUP | 1 | Hangup (often reloads config) |
| SIGSTOP | 19 | Pause process |
| SIGCONT | 18 | Resume process |
| SIGINT | 2 | Interrupt (like Ctrl+C) |

**Examples:**
```bash
# Graceful kill (default - SIGTERM)
$ kill 1234

# Force kill (SIGKILL)
$ kill -9 1234
$ kill -SIGKILL 1234
$ kill -KILL 1234

# Send SIGHUP (reload)
$ kill -1 1234
$ kill -HUP 1234

# Pause process
$ kill -STOP 1234

# Resume process
$ kill -CONT 1234

# Kill all your processes (careful!)
$ kill -9 -1
```

### `killall` - Kill by Name

```bash
# Kill all firefox processes
$ killall firefox

# Force kill all firefox processes
$ killall -9 firefox

# Kill interactively (ask for confirmation)
$ killall -i firefox

# Kill processes by user
$ killall -u alice
```

### `pkill` - Kill by Pattern

```bash
# Kill by name pattern
$ pkill firefox
$ pkill fire*

# Kill by user
$ pkill -u alice

# Kill by terminal
$ pkill -t pts/0
```

---

## 🔄 Job Control

### Running Background Processes

```bash
# Start in background
$ long_running_command &
[1] 1234

# Run and detach (immune to hangup)
$ nohup long_running_command &

# Redirect output when detaching
$ nohup command > output.log 2>&1 &
```

### Foreground and Background

```bash
# List jobs
$ jobs
[1]+  Running                 sleep 100 &
[2]-  Stopped                 vim file.txt

# Move stopped job to background
$ bg %1

# Move background job to foreground
$ fg %1

# Bring most recent job to foreground
$ fg

# Kill job by number
$ kill %1
```

### Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `Ctrl+C` | Interrupt (SIGINT) - terminates |
| `Ctrl+Z` | Suspend (SIGTSTP) - pause job |
| `Ctrl+\` | Quit (SIGQUIT) - core dump |

### Job Control Example

```bash
# Start a long process
$ sleep 300
^Z        # Ctrl+Z to suspend
[1]+  Stopped                 sleep 300

$ jobs
[1]+  Stopped                 sleep 300

$ bg %1   # Resume in background
[1]+ sleep 300 &

$ jobs
[1]+  Running                 sleep 300 &

$ fg %1   # Bring to foreground
sleep 300

# Or kill it
$ kill %1
```

---

## 📊 Process Priority: `nice` and `renice`

### Nice Values

- Range: -20 (highest priority) to +19 (lowest priority)
- Default: 0
- Only root can set negative values

### `nice` - Start with Priority

```bash
# Start with lower priority
$ nice -n 10 long_command

# Start with higher priority (requires root)
$ sudo nice -n -5 important_command
```

### `renice` - Change Priority of Running Process

```bash
# Change priority of process
$ renice 10 -p 1234
1234 (process ID) old priority 0, new priority 10

# Change priority for all user's processes
$ renice 10 -u alice

# Higher priority (requires root)
$ sudo renice -5 -p 1234
```

---

## 📊 Quick Reference

| Task | Command |
|------|---------|
| List all processes | `ps aux` |
| Process tree | `ps auxf` or `pstree` |
| Real-time monitoring | `top` or `htop` |
| Find process by name | `pgrep name` or `ps aux \| grep name` |
| Graceful kill | `kill PID` |
| Force kill | `kill -9 PID` |
| Kill by name | `killall name` or `pkill name` |
| Run in background | `command &` |
| List jobs | `jobs` |
| Move to background | `bg %N` |
| Move to foreground | `fg %N` |
| Suspend process | `Ctrl+Z` |
| Nice start | `nice -n 10 command` |
| Renice process | `renice 10 -p PID` |

---

## 📝 Summary

- ✅ Processes are identified by PID and have states
- ✅ `ps aux` lists all processes, `top`/`htop` for real-time view
- ✅ `kill` sends signals: SIGTERM (15) for graceful, SIGKILL (9) for force
- ✅ `Ctrl+C` interrupts, `Ctrl+Z` suspends
- ✅ `bg` and `fg` manage background/foreground jobs
- ✅ `&` runs commands in background, `nohup` for persistence
- ✅ `nice` and `renice` control process priority

---

## 🏋️ Practice Exercises

1. **View processes:**
   ```bash
   ps aux | head -20
   ps aux | grep bash
   top    # Press q to quit
   ```

2. **Create and manage a background process:**
   ```bash
   sleep 300 &
   jobs
   ps aux | grep sleep
   fg %1
   # Press Ctrl+Z
   bg %1
   kill %1
   ```

3. **Practice with signals:**
   ```bash
   sleep 600 &
   jobs
   kill -STOP %1
   jobs           # Should show "Stopped"
   kill -CONT %1
   jobs           # Should show "Running"
   kill %1
   ```

4. **Monitor with top:**
   ```bash
   top
   # Press: M (sort by memory)
   # Press: P (sort by CPU)
   # Press: u, then type your username
   # Press: q to quit
   ```

5. **Nice priority:**
   ```bash
   nice -n 15 sleep 100 &
   ps -o pid,nice,cmd -p $!
   ```

---

## ➡️ Next Steps

Continue to [Module 10: File Compression](../10-file-compression/README.md) to learn how to archive and compress files.

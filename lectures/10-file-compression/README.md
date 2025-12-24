# Module 10: File Compression

## 🎯 Learning Objectives

By the end of this module, you will be able to:
- Create and extract tar archives
- Compress files with gzip, bzip2, and xz
- Use tar with compression in one step
- Work with zip archives
- Choose the right compression tool for different needs

## 📋 Prerequisites

- [Module 09: Process Management](../09-process-management/README.md)

---

## 📦 Archives vs Compression

| Type | Purpose | Common Tools |
|------|---------|--------------|
| **Archive** | Combine multiple files into one | `tar` |
| **Compression** | Reduce file size | `gzip`, `bzip2`, `xz` |
| **Both** | Combine and compress | `tar.gz`, `tar.bz2`, `zip` |

---

## 🗃️ The `tar` Command

**Tape Archive** - combines multiple files into a single archive file.

### Essential Options

| Option | Description |
|--------|-------------|
| `-c` | **C**reate archive |
| `-x` | E**x**tract archive |
| `-t` | Lis**t** contents |
| `-f` | **F**ile name (required) |
| `-v` | **V**erbose output |
| `-z` | Use g**z**ip compression |
| `-j` | Use bzip2 (b**j**ip2) compression |
| `-J` | Use xz compression |

### Creating Archives

```bash
# Create archive (no compression)
$ tar -cvf archive.tar file1.txt file2.txt

# Create from directory
$ tar -cvf project.tar project/

# Create with gzip compression (.tar.gz or .tgz)
$ tar -czvf project.tar.gz project/

# Create with bzip2 compression (.tar.bz2)
$ tar -cjvf project.tar.bz2 project/

# Create with xz compression (.tar.xz)
$ tar -cJvf project.tar.xz project/
```

### Extracting Archives

```bash
# Extract tar archive
$ tar -xvf archive.tar

# Extract to specific directory
$ tar -xvf archive.tar -C /destination/path/

# Extract gzip compressed
$ tar -xzvf project.tar.gz

# Extract bzip2 compressed
$ tar -xjvf project.tar.bz2

# Extract xz compressed
$ tar -xJvf project.tar.xz
```

### Listing Contents

```bash
# List contents without extracting
$ tar -tvf archive.tar

# List compressed archive
$ tar -tzvf archive.tar.gz
```

### Practical Examples

```bash
# Backup home directory
$ tar -czvf backup.tar.gz ~/

# Backup with date in filename
$ tar -czvf backup-$(date +%Y%m%d).tar.gz ~/Documents/

# Extract single file from archive
$ tar -xzvf archive.tar.gz path/to/file.txt

# Add files to existing tar (uncompressed only)
$ tar -rvf archive.tar newfile.txt

# Exclude files
$ tar -czvf backup.tar.gz --exclude='*.log' ~/project/
```

---

## 🔸 Compression Tools

### `gzip` - GNU Zip

Fast compression, good balance of speed and size.

```bash
# Compress file (replaces original)
$ gzip file.txt
# Creates: file.txt.gz (original is removed)

# Decompress
$ gunzip file.txt.gz
# Or
$ gzip -d file.txt.gz

# Keep original file
$ gzip -k file.txt

# View compressed file
$ zcat file.txt.gz
$ zless file.txt.gz

# Compression level (1=fast, 9=best)
$ gzip -9 large_file.txt   # Best compression

# Show compression stats
$ gzip -l file.txt.gz
         compressed  uncompressed  ratio  name
              12345         67890  81.8%  file.txt

# Test integrity
$ gzip -t file.txt.gz
```

**Options:**

| Option | Description |
|--------|-------------|
| `-d` | Decompress |
| `-k` | Keep original file |
| `-l` | List compression info |
| `-r` | Recursive (directories) |
| `-1` to `-9` | Compression level |
| `-t` | Test integrity |

---

### `bzip2` - Better Compression

Better compression ratio than gzip, but slower.

```bash
# Compress
$ bzip2 file.txt
# Creates: file.txt.bz2

# Decompress
$ bunzip2 file.txt.bz2
# Or
$ bzip2 -d file.txt.bz2

# Keep original
$ bzip2 -k file.txt

# View compressed file
$ bzcat file.txt.bz2
$ bzless file.txt.bz2

# Compression level
$ bzip2 -9 large_file.txt
```

---

### `xz` - Best Compression

Best compression ratio, but slowest. LZMA2 algorithm.

```bash
# Compress
$ xz file.txt
# Creates: file.txt.xz

# Decompress
$ unxz file.txt.xz
# Or
$ xz -d file.txt.xz

# Keep original
$ xz -k file.txt

# View compressed file
$ xzcat file.txt.xz
$ xzless file.txt.xz

# Extreme compression
$ xz -9e file.txt
```

---

## 📊 Compression Comparison

| Tool | Speed | Compression | File Extension |
|------|-------|-------------|----------------|
| gzip | Fast | Good | .gz |
| bzip2 | Medium | Better | .bz2 |
| xz | Slow | Best | .xz |

**Rule of thumb:**
- Quick backups → `gzip`
- Distribution files → `xz`
- Balance → `bzip2`

---

## 📁 Zip Archives

Cross-platform compression format (Windows-compatible).

### `zip` - Create Zip Archives

```bash
# Create zip archive
$ zip archive.zip file1.txt file2.txt

# Include directory (recursive)
$ zip -r archive.zip folder/

# Add password
$ zip -e secure.zip file.txt

# Compression level
$ zip -9 archive.zip files/

# Update existing zip
$ zip -u archive.zip newfile.txt

# Exclude files
$ zip -r archive.zip folder/ -x "*.log"
```

### `unzip` - Extract Zip Archives

```bash
# Extract
$ unzip archive.zip

# Extract to specific directory
$ unzip archive.zip -d /destination/

# List contents
$ unzip -l archive.zip

# Extract specific file
$ unzip archive.zip file.txt

# Test archive integrity
$ unzip -t archive.zip

# Overwrite without asking
$ unzip -o archive.zip
```

---

## 🔧 Other Archive Formats

### 7-Zip

```bash
# Install
$ sudo apt install p7zip-full

# Create archive
$ 7z a archive.7z files/

# Extract
$ 7z x archive.7z

# List contents
$ 7z l archive.7z
```

### RAR

```bash
# Install
$ sudo apt install unrar

# Extract
$ unrar x archive.rar

# List contents
$ unrar l archive.rar
```

---

## 📊 Common Archive Extensions

| Extension | Description | Create | Extract |
|-----------|-------------|--------|---------|
| .tar | Uncompressed archive | `tar -cvf` | `tar -xvf` |
| .tar.gz / .tgz | Gzip compressed | `tar -czvf` | `tar -xzvf` |
| .tar.bz2 / .tbz2 | Bzip2 compressed | `tar -cjvf` | `tar -xjvf` |
| .tar.xz / .txz | XZ compressed | `tar -cJvf` | `tar -xJvf` |
| .gz | Gzip single file | `gzip` | `gunzip` |
| .bz2 | Bzip2 single file | `bzip2` | `bunzip2` |
| .xz | XZ single file | `xz` | `unxz` |
| .zip | Zip archive | `zip` | `unzip` |
| .7z | 7-Zip archive | `7z a` | `7z x` |

---

## 📝 Summary

- ✅ `tar` creates archives, `-z`/`-j`/`-J` add compression
- ✅ `tar -czvf name.tar.gz folder/` creates compressed archive
- ✅ `tar -xzvf name.tar.gz` extracts it
- ✅ `gzip` is fast, `bzip2` is better, `xz` is best compression
- ✅ `zip`/`unzip` for cross-platform compatibility
- ✅ Use `-v` for verbose output to see progress

---

## 🏋️ Practice Exercises

1. **Create and extract tar archives:**
   ```bash
   mkdir test_folder
   touch test_folder/{file1,file2,file3}.txt
   
   tar -cvf test.tar test_folder/
   ls -lh test.tar
   
   tar -tvf test.tar
   
   rm -r test_folder
   tar -xvf test.tar
   ls test_folder
   ```

2. **Work with compressed archives:**
   ```bash
   tar -czvf test.tar.gz test_folder/
   tar -cjvf test.tar.bz2 test_folder/
   
   ls -lh test.tar*
   # Compare sizes
   ```

3. **Test gzip compression levels:**
   ```bash
   dd if=/dev/urandom of=random.dat bs=1M count=10
   
   gzip -k -1 random.dat && mv random.dat.gz random-fast.gz
   gzip -k -9 random.dat && mv random.dat.gz random-best.gz
   
   ls -lh random*.gz
   ```

4. **Work with zip files:**
   ```bash
   zip -r archive.zip test_folder/
   unzip -l archive.zip
   mkdir extract_here
   unzip archive.zip -d extract_here/
   ```

---

## ➡️ Next Steps

Continue to [Module 11: Software Management](../11-software-management/README.md) to learn how to install and manage software packages.

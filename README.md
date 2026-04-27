# Linux Commands Assignment

## Overview

This repository demonstrates fundamental Linux commands through practical exercises. It covers essential operations such as creating and managing files and directories, viewing and analyzing file contents, searching for patterns, compressing and extracting files, downloading resources from the internet, modifying file permissions, and working with environment variables. These tasks provide a hands-on introduction to basic Linux system usage and command-line proficiency.

## Description

The purpose of this assignment is to build familiarity with commonly used Linux commands and understand their real-world applications. Each task includes the command used along with a brief explanation, making it easy to follow and learn. Screenshots of command execution are included (or to be included) to demonstrate successful implementation of each operation.

---

## 1. Creating and Renaming Files/Directories

### Commands
```bash
mkdir test_dir
cd test_dir
touch example.txt
mv example.txt renamed_example.txt
```

### Explanation
- `mkdir test_dir` → Creates a directory named **test_dir**.
- `cd test_dir` → Navigates into the directory.
- `touch example.txt` → Creates an empty file.
- `mv example.txt renamed_example.txt` → Renames the file.

---

## 2. Viewing File Contents

### Commands
```bash
cat /etc/passwd
head -n 5 /etc/passwd
tail -n 5 /etc/passwd
```

### Explanation
- `cat` → Displays full file content.
- `head -n 5` → Shows first 5 lines.
- `tail -n 5` → Shows last 5 lines.

---

## 3. Searching for Patterns

### Command
```bash
grep "root" /etc/passwd
```

### Explanation
- `grep` searches for lines containing the word **root**.

---

## 4. Zipping and Unzipping

### Commands
```bash
zip -r test_dir.zip test_dir
unzip test_dir.zip -d unzipped_dir
```

### Explanation
- `zip -r` → Compresses directory recursively.
- `unzip -d` → Extracts files into a specified directory.

---

## 5. Downloading Files

### Command
```bash
wget https://example.com/sample.txt
```

### Explanation
- `wget` downloads files from a URL.

---

## 6. Changing Permissions

### Commands
```bash
touch secure.txt
chmod 444 secure.txt
```

### Explanation
- `chmod 444` sets the file to read-only for all users.

---

## 7. Working with Environment Variables

### Commands
```bash
export MY_VAR="Hello, Linux!"
echo $MY_VAR
```

### Explanation
- `export` creates an environment variable.
- `echo` displays its value.

## Author

- Ketan Vyas


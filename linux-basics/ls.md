# ls — List Directory Contents

![Linux](https://img.shields.io/badge/Linux-Fundamentals-2563EB)
![Level](https://img.shields.io/badge/Level-Beginner-238636)
![Security](https://img.shields.io/badge/Focus-Cybersecurity-8957E5)

List, inspect, and understand files and directories from the command line.

[Back to Linux Basics](README.md)

---

## Table of Contents

- [Overview](#overview)
- [How It Works](#how-it-works)
- [Syntax](#syntax)
- [Essential Options](#essential-options)
- [Practical Examples](#practical-examples)
- [Understanding File Permissions](#understanding-file-permissions)
- [Command Combinations](#command-combinations)
- [Real-World Applications](#real-world-applications)
- [Cybersecurity Applications](#cybersecurity-applications)
- [Common Mistakes](#common-mistakes)
- [Hands-on Practice](#hands-on-practice)
- [Quick Reference](#quick-reference)
- [References](#references)

---

## Overview

The `ls` command lists files and directories.

It is one of the most frequently used Linux commands for filesystem navigation, file inspection, system administration, and security enumeration.

## How It Works

By default, `ls` lists the contents of the current working directory.

When additional options are supplied, it can display:

- Hidden files and directories
- File permissions and ownership
- File sizes
- Modification timestamps
- Symbolic links
- Inode numbers

> [!NOTE]
> `ls` displays filesystem metadata. It does not read or display the contents of a file.

## Syntax

```bash
ls [OPTIONS] [FILE or DIRECTORY]
```

| Component | Description |
|---|---|
| `ls` | Command name |
| `OPTIONS` | Modify the listing behavior |
| `FILE or DIRECTORY` | Path to inspect |

## Essential Options

| Option | GNU long form | Description |
|---|---|---|
| `-l` | — | Display detailed information |
| `-a` | `--all` | Include hidden entries, including `.` and `..` |
| `-A` | `--almost-all` | Include hidden entries except `.` and `..` |
| `-h` | `--human-readable` | Display readable sizes with `-l` or `-s` |
| `-t` | — | Sort by modification time |
| `-S` | — | Sort by file size |
| `-r` | `--reverse` | Reverse the sorting order |
| `-R` | `--recursive` | List subdirectories recursively |
| `-d` | `--directory` | List the directory itself |
| `-i` | `--inode` | Display inode numbers |
| `-F` | `--classify` | Append file-type indicators |
| `-n` | `--numeric-uid-gid` | Display numeric user and group IDs |

> [!TIP]
> Short options can be combined. For example, `ls -lah` combines long format, hidden entries, and human-readable sizes.

---

## Practical Examples

The following outputs are illustrative. Actual results depend on the operating system and filesystem.

### Example 1 — Basic directory listing

**Command**

```bash
ls
```

**Example output**

```text
Documents  Downloads  Projects  notes.txt
```

**Explanation**

Lists visible entries in the current directory.

### Example 2 — Display hidden files

**Command**

```bash
ls -a
```

**Example output**

```text
.  ..  .bashrc  .config  Documents  notes.txt
```

**Explanation**

- `.` represents the current directory.
- `..` represents the parent directory.
- Names beginning with `.` are hidden by convention.

### Example 3 — Detailed file listing

**Command**

```bash
ls -lah
```

**Example output**

```text
total 24K
drwxr-xr-x  3 user user 4.0K Dec 22 10:00 .
drwxr-xr-x 10 user user 4.0K Dec 22 09:00 ..
-rw-r--r--  1 user user 1.2K Dec 22 10:00 notes.txt
-rw-------  1 user user  220 Dec 21 08:30 .bashrc
drwxr-xr-x  2 user user 4.0K Dec 22 09:45 Projects
```

**Breakdown**

| Option | Purpose |
|---|---|
| `-l` | Detailed listing |
| `-a` | Include hidden entries |
| `-h` | Human-readable sizes |

### Example 4 — Sort files by size

**Command**

```bash
ls -lhS
```

**Example output**

```text
-rw-r--r-- 1 user user 25M Dec 22 10:00 archive.tar
-rw-r--r-- 1 user user 12M Dec 22 09:30 report.pdf
-rw-r--r-- 1 user user 2.1K Dec 21 08:00 notes.txt
```

The largest entries appear first.

### Example 5 — Sort by modification time

```bash
ls -lt /var/log
```

Displays recently modified entries first.

To reverse the order:

```bash
ls -ltr /var/log
```

### Example 6 — Inspect a directory itself

```bash
ls -ld /tmp
```

**Example output**

```text
drwxrwxrwt 12 root root 4096 Dec 22 10:00 /tmp
```

Unlike `ls -l /tmp`, this displays metadata for the directory itself rather than its contents.

### Example 7 — Identify symbolic links

```bash
ls -l /bin
```

**Possible output**

```text
lrwxrwxrwx 1 root root 7 Dec 22 10:00 /bin -> usr/bin
```

The `l` indicates a symbolic link, and `->` shows its target.

---

## Understanding File Permissions

Consider the following entry:

```text
-rw-r--r-- 1 user user 1228 Dec 22 10:00 notes.txt
```

| Field | Value | Meaning |
|---|---|---|
| File type | `-` | Regular file |
| Permissions | `rw-r--r--` | Access permissions |
| Link count | `1` | Number of hard links |
| Owner | `user` | File owner |
| Group | `user` | Associated group |
| Size | `1228` | Apparent size in bytes |
| Timestamp | `Dec 22 10:00` | Modification time |
| Name | `notes.txt` | Filename |

### Permission breakdown

```text
-     rw-     r--     r--
|      |       |       |
Type  Owner   Group   Others
```

| Symbol | Meaning |
|---|---|
| `r` | Read |
| `w` | Write |
| `x` | Execute or traverse |
| `-` | Permission not granted |

### Common file types

| Symbol | File type |
|---|---|
| `-` | Regular file |
| `d` | Directory |
| `l` | Symbolic link |
| `b` | Block device |
| `c` | Character device |
| `p` | Named pipe |
| `s` | Socket |

> [!NOTE]
> For directories, execute permission allows traversal. Directory permissions behave differently from regular file permissions.

---

## Command Combinations

### Display the first ten lines of a listing

```bash
ls -lah | head -n 10
```

### Inspect recently modified log entries

```bash
ls -lt /var/log | head -n 10
```

### Count visible and hidden directory entries

```bash
ls -1A | wc -l
```

This is a quick estimate for ordinary filenames, not a reliable counting method for filenames containing newlines.

### Understand a command pipeline

```mermaid
flowchart LR
    A["ls -lhS"] --> B["head -n 10"]
    B --> C["First 10 output lines"]
```

- `ls -lhS` generates a size-sorted listing.
- `|` passes standard output to the next command.
- `head -n 10` displays the first ten lines.

---

## Real-World Applications

| Scenario | Command | Purpose |
|---|---|---|
| Configuration inspection | `ls -lah /etc` | Review configuration directory entries |
| Log troubleshooting | `ls -lt /var/log` | Identify recently updated entries |
| Storage investigation | `ls -lhS .` | Compare apparent file sizes |
| Permission review | `ls -ld /tmp` | Inspect directory permissions |
| Ownership inspection | `ls -ln .` | Display numeric user and group IDs |
| Project navigation | `ls -AF .` | Identify hidden entries and file types |

---

## Cybersecurity Applications

The following examples are intended for authorized security assessments, CTF environments, and systems you own or have permission to inspect.

### 1. Hidden file enumeration

```bash
ls -la .
```

Useful for identifying hidden configuration files and directories during filesystem enumeration.

### 2. SSH permission auditing

```bash
ls -ld ~/.ssh
ls -la ~/.ssh
```

Inspect SSH directory permissions and ownership without displaying private key contents.

### 3. Temporary directory inspection

```bash
ls -lah /tmp
```

Review unexpected files, ownership, and timestamps during security investigations.

### 4. Log file enumeration

```bash
ls -lt /var/log
```

Identify recently updated log entries before further investigation.

### 5. Configuration permission auditing

```bash
ls -l /etc/passwd /etc/shadow
```

Compare ownership and permission settings for important Linux account files.

> [!IMPORTANT]
> File metadata provides useful security clues, but it does not prove that a file is malicious or that a system has been compromised.

---

## Common Mistakes

| Mistake | Correct understanding |
|---|---|
| Assuming hidden files are encrypted | A leading dot only hides a name from default listings |
| Using `ls -h` alone | Combine it with `-l` or `-s` to display sizes |
| Treating directory size as total usage | Use `du` to measure recursive disk usage |
| Assuming timestamps indicate creation time | Default long listings show modification time |
| Parsing `ls` output in scripts | Use structured alternatives such as `find` where appropriate |

> [!WARNING]
> Recursive listings such as `ls -R /` may produce enormous output and encounter inaccessible directories. Start with a specific path.

### Linux and macOS compatibility

Linux commonly uses GNU `ls`, while macOS uses BSD `ls`.

Most short options in this guide work on both systems. GNU long options may not be available on macOS.

GNU Linux:

```bash
ls --color=auto
```

macOS:

```bash
ls -G
```

---

## Hands-on Practice

Try these exercises on your own system or an authorized Linux lab.

- [ ] List all visible files in your current directory.
- [ ] Display hidden files and directories.
- [ ] Identify file owners and permissions.
- [ ] Sort entries from largest to smallest.
- [ ] Inspect the permissions of `/tmp`.
- [ ] Find recently modified log entries.
- [ ] Identify a symbolic link and its target.

### Practice commands

```bash
ls
ls -a
ls -lah
ls -lhS
ls -ld /tmp
ls -lt /var/log
ls -i
```

---

## Quick Reference

```bash
ls                 # Basic listing
ls -a              # Include hidden entries
ls -lah            # Detailed readable listing
ls -lhS            # Sort by size
ls -lt             # Newest modifications first
ls -ltr            # Oldest modifications first
ls -ld DIRECTORY   # Inspect directory metadata
ls -i              # Display inode numbers
ls -F              # Display file-type indicators
```

## Key Takeaways

- `ls` is a fundamental filesystem enumeration command.
- Hidden files begin with a dot.
- Long listings reveal permissions, ownership, size, and timestamps.
- Directory metadata is not the same as recursive disk usage.
- File listings are a starting point for security analysis.

---

## Related Commands

| Command | Purpose |
|---|---|
| [cd](cd.md) | Navigate directories |
| [cat](cat.md) | Read file contents |
| [file](file.md) | Identify file types |
| [du](du.md) | Analyze disk usage |
| [find](find.md) | Search files by metadata |
| `stat` | Inspect detailed file metadata |
| `pwd` | Display the working directory |

## References

- [GNU Coreutils — ls invocation](https://www.gnu.org/software/coreutils/manual/html_node/ls-invocation.html)
- [Linux manual — ls(1)](https://man7.org/linux/man-pages/man1/ls.1.html)
- Local documentation: `man ls`

---

[Back to Linux Basics](README.md)

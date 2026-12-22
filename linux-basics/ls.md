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

The following outputs are illustrative Linux examples. Actual results vary depending on the distribution, filesystem, configuration, and available files.

### Example 1 — Basic directory listing

Display visible files and directories in the current working directory.

**Command**

```bash
ls
```

**Example Output**

```text
Documents  Downloads  Projects  notes.txt
```

**Output Breakdown**

| Entry | Description |
|---|---|
| `Documents` | Example directory for documents |
| `Downloads` | Example directory for downloaded files |
| `Projects` | Example directory for projects |
| `notes.txt` | Example text file |

By default, `ls` displays entry names without detailed information.

The names alone do not reliably establish whether an entry is a file or directory. Use `ls -l` or `ls -F` to inspect its type.

---

### Example 2 — Display hidden files

**Command**

```bash
ls -a
```

**Command Breakdown**

| Component | Purpose |
|---|---|
| `ls` | List directory contents |
| `-a` | Include hidden entries |

**Example Output**

```text
.  ..  .bashrc  .config  Documents  notes.txt
```

**Output Breakdown**

| Entry | Meaning |
|---|---|
| `.` | Current directory |
| `..` | Parent directory |
| `.bashrc` | Bash shell configuration file |
| `.config` | Common directory for application configurations |
| `Documents` | Visible directory in this example |
| `notes.txt` | Visible file in this example |

Linux treats names beginning with a dot as hidden by convention.

To include hidden entries without displaying `.` and `..`:

```bash
ls -A
```

> [!NOTE]
> Hidden files are not necessarily protected, encrypted, or malicious. Their visibility and access permissions are separate concepts.

---

### Example 3 — Detailed file listing

Inspect file types, permissions, ownership, sizes, and modification timestamps.

**Command**

```bash
ls -lah
```

**Command Breakdown**

| Component | Purpose |
|---|---|
| `ls` | List directory contents |
| `-l` | Display detailed file metadata |
| `-a` | Include hidden entries |
| `-h` | Display human-readable sizes |

Metadata means information about a file, rather than its actual contents.

**Example Output**

```text
total 24K
drwxr-xr-x  3 user user 4.0K Dec 22 10:00 .
drwxr-xr-x 10 user user 4.0K Dec 22 09:00 ..
-rw-r--r--  1 user user 1.2K Dec 22 10:00 notes.txt
-rw-------  1 user user  220 Dec 21 08:30 .bashrc
drwxr-xr-x  2 user user 4.0K Dec 22 09:45 Projects
```

#### Understanding each output field

Consider the following entry:

```text
-rw-r--r-- 1 user user 1.2K Dec 22 10:00 notes.txt
```

| Field | Value | Meaning |
|---|---|---|
| Type and permissions | `-rw-r--r--` | File type and access permissions |
| Hard link count | `1` | Number of hard links referring to the file |
| Owner | `user` | User account that owns the file |
| Group | `user` | Group associated with the file |
| Size | `1.2K` | Approximate apparent file size |
| Date and time | `Dec 22 10:00` | Last content modification time |
| Filename | `notes.txt` | Name of the file |

A hard link is a directory entry that refers to the same underlying file inode. An inode is a filesystem structure that stores file metadata.

The first and second `user` fields represent different concepts: the owner account and the associated group. They can have identical names.

#### Understanding the permission string

```text
-rw-r--r--
```

```mermaid
flowchart TD
    A["-rw-r--r--"] --> B["- : File type"]
    A --> C["rw- : Owner"]
    A --> D["r-- : Group"]
    A --> E["r-- : Others"]
    classDef type fill:#8957e5,color:#ffffff,stroke:#8957e5
    classDef owner fill:#2563eb,color:#ffffff,stroke:#2563eb
    classDef group fill:#238636,color:#ffffff,stroke:#238636
    classDef others fill:#9a6700,color:#ffffff,stroke:#9a6700
    class B type
    class C owner
    class D group
    class E others
```

The first character identifies the file type. The remaining nine characters represent three sets of permissions.

| User class | Meaning |
|---|---|
| Owner | The user account that owns the file |
| Group | Users belonging to the file's associated group |
| Others | Users who are neither the owner nor members of that group |

A group is a collection of user accounts used to manage shared access. Group membership does not automatically grant administrator privileges.

#### Permission symbols

| Symbol | Name | Regular file | Directory |
|---|---|---|---|
| `r` | Read | Read file contents | List entry names |
| `w` | Write | Modify file contents | Create, delete, or rename entries when traversal is also permitted |
| `x` | Execute | Execute a suitable program or script | Enter or traverse the directory and access known paths |
| `-` | Not granted | Corresponding permission is absent | Corresponding permission is absent |

#### Who can access notes.txt?

The permissions are `rw-r--r--`.

| User class | Read | Write | Execute |
|---|---|---|---|
| Owner | Yes | Yes | No |
| Group | Yes | No | No |
| Others | Yes | No | No |

The owner can read and modify the file. Group members and other users can read it, but cannot modify or execute it through these permission bits.

> [!IMPORTANT]
> These tables describe ordinary Unix permission bits. Parent directory permissions, access control lists, filesystem restrictions, and privileged processes may affect actual access. The root account can bypass many ordinary permission checks.

#### Compare the entries

| Entry | Permissions | Numeric mode | Interpretation |
|---|---|---|---|
| `notes.txt` | `-rw-r--r--` | `644` | Owner reads and writes; group and others read |
| `.bashrc` | `-rw-------` | `600` | Only the owner has read and write permission |
| `Projects` | `drwxr-xr-x` | `755` | Owner can list, modify entries, and traverse; group and others can list and traverse |

#### Understanding file sizes

| Value | Meaning |
|---|---|
| `1.2K` | Approximately 1.2 KiB |
| `220` | 220 bytes |
| `4.0K` | Approximately 4 KiB |
| `total 24K` | Allocated filesystem block usage for the listed entries |

One KiB equals 1024 bytes.

The size shown for a directory does not represent the combined size of all files inside it.

To measure recursive disk usage, use:

```bash
du -sh Projects
```

See [du — Disk Usage](du.md).

---

### Example 4 — Sort entries by size

**Command**

```bash
ls -lhS
```

**Command Breakdown**

| Component | Purpose |
|---|---|
| `-l` | Display detailed metadata |
| `-h` | Display human-readable sizes |
| `-S` | Sort by apparent size, largest first |

**Example Output**

```text
-rw-r--r-- 1 user user  25M Dec 22 10:00 archive.tar
-rw-r--r-- 1 user user  12M Dec 22 09:30 report.pdf
-rw-r--r-- 1 user user 2.1K Dec 21 08:00 notes.txt
```

**Output Breakdown**

| Position | File | Size | Interpretation |
|---|---|---|---|
| 1 | `archive.tar` | 25 MiB | Largest file in this example |
| 2 | `report.pdf` | 12 MiB | Second largest |
| 3 | `notes.txt` | 2.1 KiB | Smallest file in this example |

All three entries are regular files with mode `644`. The owner can read and write them, while group members and others have read permission.

See [Understanding File Permissions](#understanding-file-permissions) for the permission calculation.

To display the smallest entries first:

```bash
ls -lhSr
```

The `-r` option reverses the sorting order.

> [!NOTE]
> Sorting directories by their displayed size does not measure the combined size of their contents. Use `du` for recursive disk usage.

---

### Example 5 — Sort by modification time

Identify which entries were modified most recently.

**Command**

```bash
ls -lt /var/log
```

**Command Breakdown**

| Component | Purpose |
|---|---|
| `-l` | Display detailed metadata |
| `-t` | Sort by modification time, newest first |
| `/var/log` | Common Linux system log directory |

A log is a record of events generated by an operating system, application, or service.

**Example Output**

```text
-rw-r----- 1 syslog adm  20480 Dec 22 14:30 auth.log
-rw-r----- 1 syslog adm  10240 Dec 22 12:15 syslog
-rw-r--r-- 1 root   root  4096 Dec 20 08:00 dpkg.log
```

#### Understanding the log files

| File | Typical purpose |
|---|---|
| `auth.log` | Authentication, login, SSH, and sudo-related events |
| `syslog` | General system and service events |
| `dpkg.log` | Package installation, removal, and upgrade events |

These filenames are common on certain Debian-based systems. Other distributions may use different files or systemd journals.

#### Understanding the output fields

Consider the first entry:

```text
-rw-r----- 1 syslog adm 20480 Dec 22 14:30 auth.log
```

| Field | Meaning |
|---|---|
| First character: `-` | Regular file |
| Owner: `rw-` | Owner can read and write |
| Group: `r--` | Group members can read |
| Others: `---` | No ordinary read, write, or execute permission |
| `1` | Hard link count |
| `syslog` | File owner, typically a service account |
| `adm` | Associated group, commonly used for log access |
| `20480` | File size in bytes, equivalent to 20 KiB |
| `Dec 22 14:30` | Last modification timestamp |
| `auth.log` | Filename |

The numeric permission mode is `640`.

#### Why are the files displayed in this order?

| Position | File | Last modified | Reason |
|---|---|---|---|
| 1 | `auth.log` | Dec 22, 14:30 | Most recently modified |
| 2 | `syslog` | Dec 22, 12:15 | Modified earlier |
| 3 | `dpkg.log` | Dec 20, 08:00 | Least recently modified among these entries |

The `-t` option sorts entries by their modification timestamps, not by filename, file size, or creation time.

#### Reverse the sorting order

**Command**

```bash
ls -ltr /var/log
```

The additional `-r` option reverses the sorting order.

**Example Output**

```text
-rw-r--r-- 1 root   root  4096 Dec 20 08:00 dpkg.log
-rw-r----- 1 syslog adm  10240 Dec 22 12:15 syslog
-rw-r----- 1 syslog adm  20480 Dec 22 14:30 auth.log
```

The oldest modification now appears first.

> [!TIP]
> During an authorized incident investigation, modification times can help prioritize which log files to inspect. A recent timestamp alone does not prove malicious activity.

---

### Example 6 — Inspect a directory itself

Inspect the metadata of a directory instead of listing its contents.

**Command**

```bash
ls -ld /tmp
```

**Command Breakdown**

| Component | Purpose |
|---|---|
| `-l` | Display detailed metadata |
| `-d` | Display the directory itself |
| `/tmp` | Common directory for temporary files |

**Example Output**

```text
drwxrwxrwt 12 root root 4096 Dec 22 10:00 /tmp
```

#### Output Breakdown

| Field | Meaning |
|---|---|
| `d` | Directory |
| First `rwx` | Owner can list, modify entries, and traverse |
| Second `rwx` | Group can list, modify entries, and traverse |
| `rwt` | Others can list, modify entries, and traverse, subject to the sticky bit |
| `12` | Directory hard link count |
| First `root` | Owner account |
| Second `root` | Associated group |
| `4096` | Directory's reported size in bytes |
| `Dec 22 10:00` | Last directory modification time |
| `/tmp` | Directory path |

#### Understanding directory permissions

| Permission | Owner | Group | Others |
|---|---|---|---|
| Read — list entry names | Yes | Yes | Yes |
| Write — modify directory entries | Yes | Yes | Yes, with restrictions |
| Execute — enter or traverse | Yes | Yes | Yes |

Directory execute permission means traversal, not executing the directory as a program.

#### What is the sticky bit?

The sticky bit is a special permission that restricts deletion and renaming of entries in shared directories.

| Symbol | Meaning |
|---|---|
| `t` | Sticky bit set and others' execute permission enabled |
| `T` | Sticky bit set but others' execute permission disabled |

For example, Alice and Bob can both create files inside `/tmp`. However, Bob normally cannot delete or rename Alice's files because of the sticky bit.

The file owner, directory owner, or a suitably privileged process can generally perform these operations.

The sticky bit does not prevent reading or modifying a file when that file's own permissions allow it.

The numeric permission mode of this example is `1777`.

| Digit | Meaning |
|---|---|
| `1` | Sticky bit |
| First `7` | Owner: read + write + execute |
| Second `7` | Group: read + write + execute |
| Third `7` | Others: read + write + execute |

#### Compare the commands

| Command | Result |
|---|---|
| `ls -l /tmp` | Display the contents of the directory |
| `ls -ld /tmp` | Display metadata for the directory itself |

> [!NOTE]
> On macOS, `/tmp` may be a symbolic link. The output shown here represents a common Linux configuration.

---

### Example 7 — Identify symbolic links

A symbolic link, also called a symlink, is a special file that stores a path to another file or directory.

**Command**

```bash
ls -ld /bin
```

**Command Breakdown**

| Component | Purpose |
|---|---|
| `-l` | Display detailed metadata |
| `-d` | Inspect the entry itself |
| `/bin` | Traditional path for essential command binaries |

**Possible Output**

```text
lrwxrwxrwx 1 root root 7 Dec 22 10:00 /bin -> usr/bin
```

**Output Breakdown**

| Field | Meaning |
|---|---|
| `l` | Symbolic link |
| `rwxrwxrwx` | Displayed symbolic link permission bits |
| `1` | Hard link count |
| First `root` | Link owner |
| Second `root` | Associated group |
| `7` | Length of the stored target path in bytes |
| `Dec 22 10:00` | Link modification timestamp |
| `/bin` | Symbolic link path |
| `->` | Indicates the link target |
| `usr/bin` | Relative target path |

Because the link is located directly under `/`, the relative target `usr/bin` resolves to `/usr/bin`.

```mermaid
flowchart LR
    A["/bin — Symbolic link"] --> B["/usr/bin — Target directory"]
    classDef link fill:#8957e5,color:#ffffff,stroke:#8957e5
    classDef target fill:#2563eb,color:#ffffff,stroke:#2563eb
    class A link
    class B target
```

#### Inspect the stored target

```bash
readlink /bin
```

**Possible Output**

```text
usr/bin
```

The `readlink` command displays the path stored inside a symbolic link.

On Linux, ordinary symbolic link permission bits generally do not determine access to the target. The target's permissions and relevant directory permissions matter.

> [!NOTE]
> Not every Linux distribution uses a symbolic link for `/bin`. A symbolic link can also point to a nonexistent target; this is called a dangling or broken link.

---

## Understanding File Permissions

File permissions control which users can read, modify, or execute files and traverse directories.

For a detailed output example, see [Example 3](#example-3--detailed-file-listing).

### Common file types

The first character in a long listing identifies the entry type.

| Symbol | Type | Description |
|---|---|---|
| `-` | Regular file | Text, program, image, or other file data |
| `d` | Directory | Contains filesystem entries |
| `l` | Symbolic link | Stores a path to another entry |
| `b` | Block device | Interface to block-oriented devices |
| `c` | Character device | Interface to character-oriented devices |
| `p` | Named pipe | Allows processes to exchange data |
| `s` | Socket | Endpoint used for communication between processes |

### Numeric permission values

Each permission has a numeric value.

| Symbol | Permission | Value |
|---|---|---|
| `r` | Read | 4 |
| `w` | Write | 2 |
| `x` | Execute | 1 |
| `-` | Not granted | 0 |

Add the values within each permission group.

```text
rwx = 4 + 2 + 1 = 7
rw- = 4 + 2 + 0 = 6
r-x = 4 + 0 + 1 = 5
r-- = 4 + 0 + 0 = 4
--- = 0 + 0 + 0 = 0
```

### Common permission modes

| Symbolic permissions | Numeric mode | Typical meaning |
|---|---|---|
| `rw-r--r--` | `644` | Owner reads/writes; others read |
| `rw-------` | `600` | Owner-only read/write |
| `rwxr-xr-x` | `755` | Owner has full permissions; others read/execute |
| `rwx------` | `700` | Owner-only read/write/execute |
| `rwxrwxrwx` | `777` | All three classes have all ordinary permissions |
| `rwxrwxrwt` | `1777` | Shared directory with sticky bit |

> [!WARNING]
> Mode 777 grants broad access and is not a general solution to permission errors. Use the minimum permissions required.

### Security relevance

Understanding permissions is essential for identifying overly permissive files, reviewing configuration security, auditing shared directories, and recognizing access-control problems during authorized security assessments.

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

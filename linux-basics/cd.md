# cd — Change Directory

![Linux](https://img.shields.io/badge/Linux-Fundamentals-2563EB)
![Level](https://img.shields.io/badge/Level-Beginner-238636)
![Security](https://img.shields.io/badge/Focus-Cybersecurity-8957E5)

Navigate the Linux filesystem, understand directory paths, and move efficiently between working environments.

[Back to Linux Basics](README.md)

---

## Table of Contents

- [Overview](#overview)
- [How It Works](#how-it-works)
- [Syntax](#syntax)
- [Essential Options](#essential-options)
- [Understanding Paths](#understanding-paths)
- [Special Directory Symbols](#special-directory-symbols)
- [Practical Examples](#practical-examples)
- [Directory Permissions](#directory-permissions)
- [Command Combinations](#command-combinations)
- [Real-World Applications](#real-world-applications)
- [Cybersecurity Applications](#cybersecurity-applications)
- [Common Errors and Mistakes](#common-errors-and-mistakes)
- [Hands-on Practice](#hands-on-practice)
- [Quick Reference](#quick-reference)
- [Key Takeaways](#key-takeaways)
- [Related Commands](#related-commands)
- [References](#references)

---

## Overview

The `cd` command stands for **change directory**.

It changes the current working directory of the shell, allowing users to navigate between directories in the filesystem.

The current working directory is the directory from which relative paths are interpreted and commands normally operate.

Use `pwd` to identify your current location:

```bash
pwd
```

**Example Output**

```text
/home/user
```

This means the current working directory is `/home/user`.

## How It Works

Unlike many Linux commands, `cd` is a shell built-in.

A shell is a command interpreter that receives commands and executes them. Bash and Zsh are common examples.

A built-in command is implemented directly inside the shell rather than requiring a separate executable program.

`cd` must change the working directory of the current shell. An external child process cannot normally change its parent shell's working directory.

```mermaid
flowchart LR
    A["Current directory: /home/user"] --> B["cd Documents"]
    B --> C["New directory: /home/user/Documents"]
    classDef location fill:#2563eb,color:#ffffff,stroke:#2563eb
    classDef command fill:#8957e5,color:#ffffff,stroke:#8957e5
    class A,C location
    class B command
```

> [!NOTE]
> A successful `cd` command normally produces no output. Use `pwd` to verify the new location. The command `cd -` normally prints the destination directory.

---

## Syntax

```bash
cd [OPTIONS] [DIRECTORY]
```

| Component | Meaning |
|---|---|
| `cd` | Change the current working directory |
| `OPTIONS` | Modify how directory navigation is handled |
| `DIRECTORY` | Destination directory path |

## Essential Options

The following options are supported by common shells such as Bash and Zsh.

| Option | Purpose |
|---|---|
| `-L` | Use logical paths, preserving symbolic link components where applicable |
| `-P` | Use physical paths, resolving symbolic links |
| `--` | End option processing |

Unlike commands such as `ls`, the exact behavior and available options of `cd` depend on the shell.

---

## Understanding Paths

A path identifies the location of a file or directory in the filesystem.

### Linux filesystem structure

```mermaid
flowchart TD
    A["/ — Root directory"] --> B["home"]
    A --> C["etc"]
    A --> D["var"]
    A --> E["tmp"]
    B --> F["user"]
    F --> G["Documents"]
    F --> H["Downloads"]
    D --> I["log"]
    classDef root fill:#8957e5,color:#ffffff,stroke:#8957e5
    classDef directory fill:#2563eb,color:#ffffff,stroke:#2563eb
    classDef target fill:#238636,color:#ffffff,stroke:#238636
    class A root
    class B,C,D,E,F directory
    class G,H,I target
```

| Directory | Typical purpose |
|---|---|
| `/` | Root of the entire filesystem |
| `/home` | Home directories of regular users |
| `/home/user` | Example user's personal directory |
| `/etc` | System configuration files |
| `/var` | Variable data such as logs and caches |
| `/var/log` | Common location for system logs |
| `/tmp` | Temporary files |
| `/root` | Home directory of the root user |

> [!IMPORTANT]
> `/` and `/root` are different. The first is the root of the filesystem. The second is normally the home directory of the privileged root account.

### Absolute paths

An absolute path starts from the filesystem root.

```bash
cd /var/log
```

The destination is independent of your current working directory.

### Relative paths

A relative path is interpreted from the current working directory, subject to shell settings such as `CDPATH`.

If the current directory is `/home/user`:

```bash
cd Documents
```

The resulting directory is:

```text
/home/user/Documents
```

### Absolute vs relative paths

| Feature | Absolute path | Relative path |
|---|---|---|
| Starts with `/` | Yes | No |
| Depends on current location | No | Normally yes |
| Example | `/home/user/Documents` | `Documents` |
| Typical use | Known system locations | Navigation within projects |

---

## Special Directory Symbols

| Symbol | Meaning | Example |
|---|---|---|
| `/` | Filesystem root | `cd /` |
| `~` | Current user's home directory | `cd ~` |
| `.` | Current directory | `cd .` |
| `..` | Parent directory | `cd ..` |
| `../..` | Two parent directory levels | `cd ../..` |
| `-` | Previous working directory | `cd -` |

The tilde (`~`) is expanded by the shell into a home directory path.

The symbols `.` and `..` represent directory relationships.

The argument `-` has a special meaning when used with `cd`: return to the previous working directory.

---

## Practical Examples

The following outputs are illustrative Linux examples. Actual paths depend on your operating system, username, shell, and filesystem.

Each example states its starting location where necessary.

### Example 1 — Navigate using an absolute path

**Purpose**

Move directly to a known system directory.

**Command**

```bash
cd /etc
pwd
```

**Command Breakdown**

| Component | Purpose |
|---|---|
| `cd` | Change the working directory |
| `/etc` | Absolute path to the configuration directory |
| `pwd` | Print the current working directory |

**Example Output**

```text
/etc
```

**Output Breakdown**

| Component | Meaning |
|---|---|
| `/` | Start from the filesystem root |
| `etc` | Configuration directory directly under the root |

The output comes from `pwd`, not from `cd`.

The shell is now operating inside `/etc`.

For example:

```bash
ls
```

This lists the contents of `/etc`.

---

### Example 2 — Navigate using a relative path

Assume the current working directory is:

```text
/home/user
```

**Command**

```bash
cd Documents
pwd
```

**Command Breakdown**

| Component | Purpose |
|---|---|
| `cd` | Change directory |
| `Documents` | Relative destination path |
| `pwd` | Verify the resulting location |

**Example Output**

```text
/home/user/Documents
```

**Output Breakdown**

| Path component | Meaning |
|---|---|
| `/` | Filesystem root |
| `home` | Regular user home directories |
| `user` | Example user account's home directory |
| `Documents` | Destination subdirectory |

Because `Documents` does not begin with `/`, it is normally resolved relative to the current directory.

> [!TIP]
> Use relative paths when navigating within a project and absolute paths when accessing known system locations.

---

### Example 3 — Move to the parent directory

Assume the current directory is:

```text
/home/user/Documents
```

**Command**

```bash
cd ..
pwd
```

**Command Breakdown**

| Component | Meaning |
|---|---|
| `cd` | Change directory |
| `..` | Parent of the current directory |
| `pwd` | Verify the new location |

**Example Output**

```text
/home/user
```

The shell moves one directory level upward.

```mermaid
flowchart BT
    A["Documents — Starting location"] -->|"cd .."| B["user — Destination"]
    B --> C["home"]
    C --> D["/"]
    classDef start fill:#2563eb,color:#ffffff,stroke:#2563eb
    classDef destination fill:#238636,color:#ffffff,stroke:#238636
    class A start
    class B destination
```

To move two levels upward from `/home/user/Documents`:

```bash
cd ../..
pwd
```

**Example Output**

```text
/home
```

Each `..` represents one parent directory level.

At the filesystem root, moving to the parent directory keeps you at `/`.

---

### Example 4 — Return to the home directory

**Command**

```bash
cd ~
pwd
```

**Example Output**

```text
/home/user
```

**Command Breakdown**

| Component | Purpose |
|---|---|
| `cd` | Change directory |
| `~` | Shell expansion of the user's home directory |
| `pwd` | Verify the destination |

The home directory normally contains a user's personal files, projects, and application configuration files.

The following command also normally returns to the home directory:

```bash
cd
```

#### Compare the commands

| Command | Typical destination |
|---|---|
| `cd` | Directory specified by `HOME` |
| `cd ~` | Current user's home directory |
| `cd /home/user` | Explicit absolute path |

`HOME` is an environment variable that normally stores the user's home directory path.

An environment variable is a named value available to the shell and its child processes.

Inspect its value:

```bash
echo "$HOME"
```

**Example Output**

```text
/home/user
```

> [!NOTE]
> On macOS, regular user home directories are normally located under `/Users`, rather than `/home`.

---

### Example 5 — Return to the previous directory

**Purpose**

Switch between two working locations without repeatedly typing their full paths.

Assume the starting directory is `/home/user`.

```bash
cd /var/log
pwd
```

**Example Output**

```text
/var/log
```

Now return to the previous location:

```bash
cd -
```

**Example Output**

```text
/home/user
```

Run the same command again:

```bash
cd -
```

**Example Output**

```text
/var/log
```

```mermaid
flowchart LR
    A["/home/user"] -->|"cd /var/log"| B["/var/log"]
    B -->|"cd -"| A
    classDef directory fill:#2563eb,color:#ffffff,stroke:#2563eb
    class A,B directory
```

#### Understanding PWD and OLDPWD

| Variable | Meaning |
|---|---|
| `PWD` | Current working directory as tracked by the shell |
| `OLDPWD` | Previous working directory |

```bash
echo "$PWD"
echo "$OLDPWD"
```

**Example Output**

```text
/var/log
/home/user
```

The first line shows the current directory.

The second line shows the previous directory.

`cd -` normally uses the value of `OLDPWD` to determine its destination.

---

### Example 6 — Navigate to a hidden directory

Assume the current directory is `/home/user` and `.config` exists.

**Command**

```bash
cd .config
pwd
```

**Example Output**

```text
/home/user/.config
```

**Output Breakdown**

| Component | Meaning |
|---|---|
| `/home/user` | User's home directory |
| `.config` | Hidden configuration directory |

A name beginning with a dot is hidden from ordinary `ls` listings.

To display hidden entries:

```bash
ls -la
```

Hidden directories are not automatically encrypted or protected.

Their accessibility depends on filesystem permissions.

See [ls — List Directory Contents](ls.md).

---

### Example 7 — Navigate to directories containing spaces

Assume a directory named `My Projects` exists.

**Command**

```bash
cd "My Projects"
pwd
```

**Example Output**

```text
/home/user/My Projects
```

#### Why are quotation marks necessary?

Without quotation marks:

```bash
cd My Projects
```

The shell normally interprets `My` and `Projects` as separate arguments.

Bash may report:

```text
bash: cd: too many arguments
```

Some other shells may interpret the arguments differently.

Quotation marks preserve the directory name as one argument.

#### Alternative method

```bash
cd My\ Projects
```

The backslash escapes the space, preventing it from separating arguments.

| Method | Meaning |
|---|---|
| `cd "My Projects"` | Double-quoted path |
| `cd 'My Projects'` | Single-quoted path |
| `cd My\ Projects` | Escaped space |

Double quotes allow certain shell expansions, such as `$HOME`. Single quotes preserve their contents literally.

---

### Example 8 — Navigate between sibling directories

Sibling directories share the same parent directory.

Assume the current location is:

```text
/home/user/Documents
```

**Command**

```bash
cd ../Downloads
pwd
```

**Command Breakdown**

| Component | Purpose |
|---|---|
| `..` | Move to the parent directory |
| `/` | Separate path components |
| `Downloads` | Enter the sibling directory |

**Example Output**

```text
/home/user/Downloads
```

```mermaid
flowchart TD
    A["/home/user"] --> B["Documents"]
    A --> C["Downloads"]
    B -.->|"cd ../Downloads"| C
    classDef parent fill:#8957e5,color:#ffffff,stroke:#8957e5
    classDef start fill:#2563eb,color:#ffffff,stroke:#2563eb
    classDef destination fill:#238636,color:#ffffff,stroke:#238636
    class A parent
    class B start
    class C destination
```

This avoids typing the complete absolute path.

---

### Example 9 — Logical and physical navigation

A symbolic link is a special filesystem entry that stores a path to another file or directory.

Assume the following symbolic link exists:

```text
/home/user/project-link -> /opt/project
```

**Logical navigation**

```bash
cd -L /home/user/project-link
pwd -L
```

**Example Output**

```text
/home/user/project-link
```

**Physical navigation**

```bash
cd -P /home/user/project-link
pwd -P
```

**Example Output**

```text
/opt/project
```

**Command Breakdown**

| Component | Purpose |
|---|---|
| `cd -L` | Navigate using logical path handling |
| `cd -P` | Resolve symbolic links during navigation |
| `pwd -L` | Display the logical working directory |
| `pwd -P` | Display the physical working directory |

```mermaid
flowchart TD
    A["project-link — Symbolic link"] --> B["/opt/project — Target"]
    A --> C["Logical path: /home/user/project-link"]
    B --> D["Physical path: /opt/project"]
    classDef link fill:#8957e5,color:#ffffff,stroke:#8957e5
    classDef target fill:#2563eb,color:#ffffff,stroke:#2563eb
    classDef result fill:#238636,color:#ffffff,stroke:#238636
    class A link
    class B target
    class C,D result
```

Both paths refer to the same directory in this example, but the shell may represent the working location differently.

This distinction matters when investigating filesystem layouts and symbolic links.

See [ls — Identify symbolic links](ls.md#example-7--identify-symbolic-links).

---

### Example 10 — Navigate to a directory beginning with a hyphen

Assume a directory named `-backup` exists.

A leading hyphen can cause the shell built-in to interpret the name as an option.

**Command**

```bash
cd -- -backup
pwd
```

**Example Output**

```text
/home/user/-backup
```

**Command Breakdown**

| Component | Meaning |
|---|---|
| `--` | End option processing |
| `-backup` | Literal directory name |

Alternatively:

```bash
cd ./-backup
```

The `./` prefix explicitly identifies the path as relative to the current directory.

---

## Directory Permissions

The ability to enter a directory depends on its permissions and the permissions of relevant parent directories.

### Understanding directory access

| Permission | Symbol | Numeric value | Directory behavior |
|---|---|---:|---|
| Read | `r` | 4 | List entry names |
| Write | `w` | 2 | Create, delete, or rename entries when traversal is permitted |
| Execute | `x` | 1 | Enter or traverse the directory |

Directory execute permission does not mean executing the directory as a program.

It means the user can traverse the directory and access known paths within it, subject to other permission checks.

### Inspect directory permissions

**Command**

```bash
ls -ld /home/user/private
```

**Example Output**

```text
drwx------ 2 user user 4096 Dec 22 10:00 /home/user/private
```

**Output Breakdown**

| Field | Meaning |
|---|---|
| `d` | Directory |
| `rwx` | Owner can list, modify entries, and traverse |
| `---` | Group has no ordinary permissions |
| `---` | Others have no ordinary permissions |
| `2` | Directory hard link count |
| First `user` | Owner account |
| Second `user` | Associated group |
| `4096` | Reported directory size in bytes |
| `Dec 22 10:00` | Last modification timestamp |
| `/home/user/private` | Directory path |

### Who can enter the directory?

| User class | Read | Write | Traverse |
|---|---|---|---|
| Owner | Yes | Yes | Yes |
| Group | No | No | No |
| Others | No | No | No |

The numeric permission mode is `700`.

```text
Owner:  rwx = 4 + 2 + 1 = 7
Group:  --- = 0
Others: --- = 0

Result: 700
```

If a regular user lacks the required traversal permission, attempting to enter the directory may produce a permission error.

```text
bash: cd: /home/user/private: Permission denied
```

> [!IMPORTANT]
> Parent directory permissions, access control lists, and privileged processes can affect actual access. These examples describe ordinary Unix permission bits.

See [Understanding File Permissions](ls.md#understanding-file-permissions) for more details.

---

## Command Combinations

Combining navigation commands with other utilities makes filesystem inspection more efficient.

### Understanding shell operators

| Operator | Meaning |
|---|---|
| `&&` | Run the next command only if the previous command succeeds |
| `;` | Run the next command regardless of the previous command's success |
| `\|\|` | Run the next command only if the previous command fails |
| `\|` | Pass standard output from one command to the next |

Commands communicate success or failure through an exit status.

An exit status of `0` conventionally indicates success. A nonzero status normally indicates failure or another command-specific condition.

---

### Combination 1 — Navigate and list directory contents

**Command**

```bash
cd /etc && ls -lah
```

**Command Breakdown**

| Component | Purpose |
|---|---|
| `cd /etc` | Navigate to the configuration directory |
| `&&` | Continue only if navigation succeeds |
| `ls -l` | Display detailed metadata |
| `-a` | Include hidden entries |
| `-h` | Display human-readable sizes |

**Example Output (excerpt)**

```text
-rw-r--r-- 1 root root  220 Dec 22 10:00 hostname
-rw-r--r-- 1 root root 1.2K Dec 22 09:00 hosts
drwxr-xr-x 2 root root 4.0K Dec 21 08:00 ssh
```

**Output Breakdown**

| Entry | Typical purpose |
|---|---|
| `hostname` | System hostname configuration |
| `hosts` | Local hostname-to-IP address mappings |
| `ssh` | SSH configuration directory |

The first two entries are regular files. The third is a directory, indicated by `d`.

The owner and associated group are both named `root`.

The command displays metadata, not file contents.

---

### Combination 2 — Navigate and verify the location

**Command**

```bash
cd /var/log && pwd
```

**Example Output**

```text
/var/log
```

| Component | Purpose |
|---|---|
| `cd /var/log` | Enter the log directory |
| `&&` | Continue only on success |
| `pwd` | Display the resulting location |

```mermaid
flowchart TD
    A["cd /var/log"] --> B{"Navigation successful?"}
    B -->|Yes| C["Run pwd"]
    B -->|No| D["Skip pwd"]
    C --> E["Display /var/log"]
    classDef command fill:#2563eb,color:#ffffff,stroke:#2563eb
    classDef success fill:#238636,color:#ffffff,stroke:#238636
    classDef failure fill:#b42318,color:#ffffff,stroke:#b42318
    class A,C command
    class E success
    class D failure
```

Using `&&` avoids accidentally running the next command from an unintended directory.

---

### Combination 3 — Handle navigation failures

**Command**

```bash
cd /nonexistent-directory || echo "Navigation failed"
```

**Command Breakdown**

| Component | Purpose |
|---|---|
| `cd /nonexistent-directory` | Attempt to enter the specified directory |
| `\|\|` | Continue only if navigation fails |
| `echo` | Display a message |

**Example Output**

```text
bash: cd: /nonexistent-directory: No such file or directory
Navigation failed
```

The first line is the shell's error message.

The second line is generated by `echo`.

This assumes the specified directory does not exist.

---

### Combination 4 — Inspect recent log entries

**Command**

```bash
cd /var/log && ls -lt | head -n 5
```

**Command Breakdown**

| Component | Purpose |
|---|---|
| `cd /var/log` | Enter the system log directory |
| `&&` | Continue only if navigation succeeds |
| `ls -l` | Display detailed metadata |
| `-t` | Sort by modification time, newest first |
| `\|` | Pass the listing to the next command |
| `head -n 5` | Display the first five output lines |

**Example Output**

```text
total 40
-rw-r----- 1 syslog adm  20480 Dec 22 14:30 auth.log
-rw-r----- 1 syslog adm  10240 Dec 22 12:15 syslog
-rw-r--r-- 1 root   root  4096 Dec 20 08:00 dpkg.log
-rw-r--r-- 1 root   root  4096 Dec 19 09:00 alternatives.log
```

**Output Breakdown**

| File | Typical purpose |
|---|---|
| `auth.log` | Authentication-related events |
| `syslog` | General system and service events |
| `dpkg.log` | Debian package management events |
| `alternatives.log` | Changes to Debian alternatives configuration |

The files appear in descending modification-time order.

The `total` line counts toward the five output lines.

The command does not read or analyze actual log messages.

Log filenames vary between Linux distributions.

---

### Combination 5 — Temporarily navigate using a subshell

A subshell is a separate shell execution environment whose working-directory changes do not affect the parent shell.

Assume the current directory is `/home/user`.

**Command**

```bash
(cd /etc && pwd)
pwd
```

**Example Output**

```text
/etc
/home/user
```

**Output Breakdown**

| Line | Meaning |
|---|---|
| `/etc` | Working directory inside the subshell |
| `/home/user` | Unchanged working directory of the parent shell |

The parentheses create a subshell environment.

This is useful when inspecting another directory without permanently changing your working location.

---

### Quick comparison

| Combination | Purpose |
|---|---|
| `cd /etc && ls -lah` | Navigate and inspect directory contents |
| `cd /var/log && pwd` | Navigate and verify the location |
| `cd /missing \|\| echo "Failed"` | Handle navigation failure |
| `cd /var/log && ls -lt \| head -n 5` | Inspect recently modified entries |
| `(cd /etc && pwd)` | Temporarily change location |

---

## Real-World Applications

| Scenario | Command | Practical purpose |
|---|---|---|
| Project development | `cd ~/Projects` | Enter a development workspace |
| Configuration inspection | `cd /etc && ls` | Locate system configuration entries |
| Log troubleshooting | `cd /var/log && ls -lt` | Identify recently modified logs |
| Temporary file inspection | `cd /tmp && ls -lah` | Inspect temporary directory entries |
| Location verification | `cd /etc && pwd` | Confirm successful navigation |
| Switching workspaces | `cd -` | Return to the previous directory |
| Filesystem investigation | `cd -P /path/to/link` | Resolve a directory's physical path |

The paths must exist and the user must have sufficient traversal permissions.

---

## Cybersecurity Applications

The following examples are intended for authorized security assessments, CTF environments, and systems you own or have permission to inspect.

CTF stands for Capture the Flag: a controlled environment used to practice cybersecurity skills.

### 1. Filesystem enumeration

Enumeration is the systematic collection of information about a system.

**Command**

```bash
cd / && ls -lah
```

**Purpose**

Understand the top-level filesystem structure before investigating specific directories.

**What to look for**

- Standard system directories.
- Unexpected directory names.
- Directory ownership and permissions.
- Symbolic links and mounted locations.

An unfamiliar directory name alone does not indicate malicious activity.

### 2. System configuration inspection

**Command**

```bash
cd /etc && ls -lah
```

**Purpose**

Locate system configuration entries during an authorized configuration review.

| Entry | Security relevance |
|---|---|
| `/etc/ssh` | SSH service and client configuration |
| `/etc/passwd` | Local user account information |
| `/etc/group` | Local group information |
| `/etc/sudoers` | Configuration governing sudo authorization |

SSH stands for Secure Shell, a protocol commonly used for secure remote access.

`sudo` allows authorized users to execute commands under another account, commonly root.

Listing these entries does not automatically grant permission to read or modify them.

### 3. Temporary directory investigation

**Command**

```bash
cd /tmp && ls -lah
```

**Purpose**

Review temporary files and directories during an authorized security investigation.

Inspect ownership, modification timestamps, permissions, and unexpected entries.

Temporary files are commonly created by legitimate applications. Their presence is not proof of compromise.

### 4. Log directory navigation

**Command**

```bash
cd /var/log && ls -lt
```

**Purpose**

Locate available logs and identify recently modified entries before examining their contents.

This is useful during troubleshooting and incident response.

Incident response is the process of investigating, containing, and recovering from security incidents.

### 5. Access-control assessment

**Command**

```bash
ls -ld /root
cd /root
```

A regular user may receive:

```text
bash: cd: /root: Permission denied
```

This demonstrates that filesystem navigation is restricted by access permissions.

A permission error is not automatically a vulnerability.

Do not attempt to bypass access restrictions without explicit authorization.

### 6. Symbolic link investigation

**Command**

```bash
cd -P /path/to/directory-link && pwd -P
```

**Purpose**

Determine the physical location of an authorized directory target rather than relying only on its logical path.

Replace the example path with an existing directory or symbolic link.

> [!IMPORTANT]
> `cd` is a navigation command. It does not exploit vulnerabilities, elevate privileges, read protected files, or bypass filesystem permissions.

---

## Common Errors and Mistakes

### Error 1 — No such file or directory

```bash
cd /missing-directory
```

**Possible Output**

```text
bash: cd: /missing-directory: No such file or directory
```

**Meaning**

The requested path or one of its components does not exist, or a symbolic link target is missing.

Check the spelling and inspect the parent directory.

### Error 2 — Not a directory

```bash
cd /etc/hosts
```

**Possible Output**

```text
bash: cd: /etc/hosts: Not a directory
```

**Meaning**

`/etc/hosts` is normally a regular file, not a directory.

Use `file` or `ls -l` to inspect the entry type.

### Error 3 — Permission denied

```bash
cd /root
```

**Possible Output for an unprivileged user**

```text
bash: cd: /root: Permission denied
```

**Meaning**

The user lacks the required access or traversal permission.

Inspect the relevant directory permissions:

```bash
ls -ld /root
```

Do not change permissions merely to eliminate an error.

### Error 4 — Case sensitivity

```bash
cd documents
```

If the actual directory is named `Documents`, the command may fail on a case-sensitive filesystem.

Linux filesystems are commonly case-sensitive. macOS filesystems are often case-insensitive by default, although configurations vary.

### Error 5 — Attempting to use sudo cd

```bash
sudo cd /root
```

This normally fails because `cd` is a shell built-in, not an ordinary external executable.

Even changing directories inside a separate privileged shell would not change the working directory of the original shell.

### Other common mistakes

| Mistake | Correct understanding |
|---|---|
| Confusing `/` with `~` | Root directory and user home are different |
| Confusing `cd -` with `cd ..` | Previous location and parent directory are different |
| Using `cd` on a regular file | `cd` requires a directory destination |
| Forgetting quotes around spaces | Quote or escape the path |
| Assuming no output means failure | Successful `cd` is normally silent |
| Using `;` when success is required | Use `&&` to conditionally continue |

---

## Linux and macOS Compatibility

Most basic `cd` operations work in Bash and Zsh on both Linux and macOS.

| Feature | Typical Linux | Typical macOS |
|---|---|---|
| User home | `/home/user` | `/Users/user` |
| Root user home | `/root` | `/var/root` |
| Common interactive shell | Bash or Zsh | Zsh |
| Filesystem case sensitivity | Usually sensitive | Often insensitive by default |
| Temporary directory | `/tmp` | `/tmp`, commonly a symbolic link |

Use `pwd`, `echo "$HOME"`, and your shell's documentation to verify your environment.

---

## Hands-on Practice

### Lab — Create a safe navigation workspace

The following commands create a dedicated practice directory inside your home directory.

```bash
mkdir -p ~/linux-cd-lab/Documents
mkdir -p ~/linux-cd-lab/Downloads
mkdir -p ~/linux-cd-lab/.config
mkdir -p ~/linux-cd-lab/"My Projects"
```

**Command Breakdown**

| Component | Meaning |
|---|---|
| `mkdir` | Create directories |
| `-p` | Create missing parent directories and tolerate existing directories |
| `~` | User's home directory |
| `linux-cd-lab` | Dedicated practice workspace |

**Lab structure**

```text
linux-cd-lab/
├── .config/
├── Documents/
├── Downloads/
└── My Projects/
```

### Practice tasks

- [ ] Enter the practice workspace using an absolute path or home-relative path.
- [ ] Navigate into `Documents`.
- [ ] Return to its parent directory.
- [ ] Navigate from `Documents` to `Downloads` using a relative path.
- [ ] Enter the hidden `.config` directory.
- [ ] Navigate into `My Projects` using quotation marks.
- [ ] Switch between two directories using `cd -`.
- [ ] Verify each location using `pwd`.
- [ ] Use `&&` to combine navigation and listing.
- [ ] Trigger a harmless missing-directory error and interpret it.

### Practice commands

```bash
cd ~/linux-cd-lab
pwd

cd Documents
pwd

cd ../Downloads
pwd

cd ../.config
pwd

cd "../My Projects"
pwd

cd -
pwd

cd ~/linux-cd-lab && ls -lah
```

### Expected learning outcomes

After completing this lab, you should be able to navigate using absolute and relative paths, understand directory relationships, handle spaces, verify locations, and recognize common navigation errors.

---

## Quick Reference

```bash
cd                    # Return to home directory
cd ~                  # Navigate to home directory
cd /                  # Navigate to filesystem root
cd .                  # Stay at current location
cd ..                 # Move one level upward
cd ../..              # Move two levels upward
cd -                  # Return to previous directory
cd /etc               # Navigate using an absolute path
cd Documents          # Navigate using a relative path
cd ../Downloads       # Navigate to a sibling directory
cd "My Projects"      # Navigate to a name containing spaces
cd My\ Projects       # Escape a space
cd -L DIRECTORY       # Logical path handling
cd -P DIRECTORY       # Physical path handling
cd -- -backup         # Handle a leading hyphen
cd /etc && ls         # Navigate and list on success
cd /etc && pwd        # Navigate and verify
(cd /etc && pwd)      # Temporarily navigate in a subshell
```

## Key Takeaways

- `cd` changes the current shell's working directory.
- Absolute paths begin at the filesystem root.
- Relative paths normally depend on the current location.
- `..` represents the parent directory.
- `cd -` returns to the previous working directory.
- Directory execute permission controls traversal.
- `pwd` verifies the current location.
- `&&` prevents the next command from running after failed navigation.
- Logical and physical paths can differ when symbolic links are involved.
- Filesystem navigation is fundamental to system administration and cybersecurity enumeration.

---

## Related Commands

| Command | Purpose |
|---|---|
| [ls](ls.md) | List directory contents and inspect permissions |
| [cat](cat.md) | Read file contents |
| [file](file.md) | Identify file types |
| [du](du.md) | Analyze disk usage |
| [find](find.md) | Search the filesystem |
| `pwd` | Print the working directory |
| `mkdir` | Create directories |
| `readlink` | Display symbolic link targets |
| `stat` | Inspect filesystem metadata |
| `pushd` | Change directory using a directory stack |
| `popd` | Return to a directory from the stack |

## References

- [GNU Bash — Bourne Shell Builtins](https://www.gnu.org/software/bash/manual/html_node/Bourne-Shell-Builtins.html)
- [POSIX — cd utility](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/cd.html)
- [Linux manual — path_resolution(7)](https://man7.org/linux/man-pages/man7/path_resolution.7.html)
- [Zsh — Shell Builtin Commands](https://zsh.sourceforge.io/Doc/Release/Shell-Builtin-Commands.html)
- Bash documentation: `help cd`
- Zsh documentation: `man zshbuiltins`

---

[Back to Linux Basics](README.md)

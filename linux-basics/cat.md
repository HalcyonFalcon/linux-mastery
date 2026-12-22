# cat — Concatenate and Display Files

![Linux](https://img.shields.io/badge/Linux-Fundamentals-2563EB)
![Level](https://img.shields.io/badge/Level-Beginner-238636)
![Security](https://img.shields.io/badge/Focus-Cybersecurity-8957E5)

Read file contents, concatenate files, understand input and output streams, and build practical text-processing workflows.

[Back to Linux Basics](README.md)

---

## Table of Contents

- [Overview](#overview)
- [How It Works](#how-it-works)
- [Syntax](#syntax)
- [Essential Options](#essential-options)
- [Understanding Input and Output](#understanding-input-and-output)
- [Practical Examples](#practical-examples)
- [Shell Redirection](#shell-redirection)
- [Understanding Heredocs](#understanding-heredocs)
- [Command Combinations](#command-combinations)
- [Real-World Applications](#real-world-applications)
- [Cybersecurity Applications](#cybersecurity-applications)
- [Choosing the Right Command](#choosing-the-right-command)
- [Common Errors and Mistakes](#common-errors-and-mistakes)
- [Linux and macOS Compatibility](#linux-and-macos-compatibility)
- [Hands-on Practice](#hands-on-practice)
- [Quick Reference](#quick-reference)
- [Key Takeaways](#key-takeaways)
- [Related Commands](#related-commands)
- [References](#references)

---

## Overview

The `cat` command stands for **concatenate**.

Concatenation means joining multiple pieces of data together in sequence.

The command reads data from files or standard input and writes it to standard output.

Common uses include:

- Displaying the contents of small text files.
- Joining multiple files.
- Displaying line numbers.
- Identifying tabs and line endings.
- Inspecting configuration files.
- Passing file contents into text-processing pipelines.

> [!NOTE]
> The `cat` command does not directly create, overwrite, or append to destination files. These operations are commonly performed through shell redirection.

## How It Works

When a filename is supplied, `cat` reads the file and sends its contents to standard output.

```mermaid
flowchart LR
    A["Text file"] --> B["cat"]
    B --> C["Standard output"]
    C --> D["Terminal"]
    classDef input fill:#8957e5,color:#ffffff,stroke:#8957e5
    classDef command fill:#2563eb,color:#ffffff,stroke:#2563eb
    classDef output fill:#238636,color:#ffffff,stroke:#238636
    class A input
    class B command
    class C,D output
```

When multiple files are supplied, their contents are written sequentially in the specified order.

```mermaid
flowchart TD
    A["file1.txt"] --> C["cat"]
    B["file2.txt"] --> C
    C --> D["Contents of file1 followed by file2"]
    classDef input fill:#8957e5,color:#ffffff,stroke:#8957e5
    classDef command fill:#2563eb,color:#ffffff,stroke:#2563eb
    classDef output fill:#238636,color:#ffffff,stroke:#238636
    class A,B input
    class C command
    class D output
```

The original input files remain unchanged during ordinary reading and concatenation.

---

## Syntax

```bash
cat [OPTIONS] [FILE]...
```

| Component | Meaning |
|---|---|
| `cat` | Command name |
| `OPTIONS` | Modify how data is displayed |
| `FILE` | File to read |
| `...` | Indicates that multiple filenames may be supplied |
| `-` | Read from standard input at this position |

If no filename is supplied, `cat` reads from standard input.

## Essential Options

| Option | GNU long form | Purpose |
|---|---|---|
| `-n` | `--number` | Number all output lines |
| `-b` | `--number-nonblank` | Number nonempty output lines |
| `-s` | `--squeeze-blank` | Reduce repeated empty lines to one |
| `-E` | `--show-ends` | Display `$` at line endings |
| `-T` | `--show-tabs` | Display tabs as `^I` |
| `-v` | `--show-nonprinting` | Display certain nonprinting characters visibly |
| `-A` | `--show-all` | Equivalent to `-vET` on GNU cat |
| `-e` | — | Equivalent to `-vE` on GNU cat |
| `-t` | — | Equivalent to `-vT` on GNU cat |
| `--` | — | End option processing |

> [!TIP]
> When `-b` and `-n` are used together, `-b` takes precedence. GNU-specific options may not be available on macOS.

---

## Understanding Input and Output

Linux commands commonly communicate through three standard data streams.

A stream is a sequence of data moving into or out of a process.

A process is a running instance of a program.

### Standard streams

| Stream | Short name | File descriptor | Purpose |
|---|---|---:|---|
| Standard input | stdin | 0 | Receives input data |
| Standard output | stdout | 1 | Produces normal output |
| Standard error | stderr | 2 | Produces error and diagnostic messages |

A file descriptor is a number used by a process to refer to an open file or communication stream.

```mermaid
flowchart LR
    A["stdin — 0"] --> B["cat process"]
    B --> C["stdout — 1"]
    B --> D["stderr — 2"]
    classDef input fill:#8957e5,color:#ffffff,stroke:#8957e5
    classDef process fill:#2563eb,color:#ffffff,stroke:#2563eb
    classDef output fill:#238636,color:#ffffff,stroke:#238636
    classDef error fill:#b42318,color:#ffffff,stroke:#b42318
    class A input
    class B process
    class C output
    class D error
```

### Normal output versus error output

**Command**

```bash
cat notes.txt
```

**Possible standard output**

```text
Linux fundamentals
Filesystem navigation
```

If the file does not exist:

**Possible standard error**

```text
cat: notes.txt: No such file or directory
```

The normal file contents and the error message are different streams, even though both may appear in the same terminal.

This distinction becomes important when redirecting output into files.

---

## Practical Examples

All outputs below are illustrative. Actual results depend on the contents of the files and the operating system.

The example files can be created using the [Hands-on Practice](#hands-on-practice) section.

### Example 1 — Display a text file

**Purpose**

Read a small text file directly in the terminal.

**Command**

```bash
cat notes.txt
```

**Command Breakdown**

| Component | Purpose |
|---|---|
| `cat` | Read data and write it to standard output |
| `notes.txt` | Input file |

**Example Output**

```text
Linux fundamentals
Filesystem navigation
File permissions
```

**Output Breakdown**

| Line | Meaning |
|---|---|
| `Linux fundamentals` | First line stored in the file |
| `Filesystem navigation` | Second line |
| `File permissions` | Third line |

The output is the actual text stored inside the file.

Unlike `ls`, which displays filenames and metadata, `cat` displays file contents.

```bash
ls -l notes.txt
cat notes.txt
```

| Command | Information displayed |
|---|---|
| `ls -l notes.txt` | Permissions, ownership, size, timestamp and filename |
| `cat notes.txt` | Actual file contents |

---

### Example 2 — Concatenate multiple files

Assume two files contain the following text.

**file1.txt**

```text
Linux
Networking
```

**file2.txt**

```text
Python
Cybersecurity
```

**Command**

```bash
cat file1.txt file2.txt
```

**Command Breakdown**

| Component | Purpose |
|---|---|
| `cat` | Read and concatenate input |
| `file1.txt` | First input file |
| `file2.txt` | Second input file |

**Example Output**

```text
Linux
Networking
Python
Cybersecurity
```

**Output Breakdown**

| Output lines | Source |
|---|---|
| Lines 1–2 | `file1.txt` |
| Lines 3–4 | `file2.txt` |

The files are read in the order specified.

Reversing the filenames reverses the order of the combined contents.

```bash
cat file2.txt file1.txt
```

**Example Output**

```text
Python
Cybersecurity
Linux
Networking
```

> [!NOTE]
> `cat` does not automatically insert a separator or newline between files. If the first file does not end with a newline, the next file's contents may continue on the same line.

---

### Example 3 — Display line numbers

**Command**

```bash
cat -n notes.txt
```

**Command Breakdown**

| Component | Purpose |
|---|---|
| `-n` | Number every output line |
| `notes.txt` | File to inspect |

**Example Output**

```text
     1  Linux fundamentals
     2  Filesystem navigation
     3  File permissions
```

**Output Breakdown**

| Component | Meaning |
|---|---|
| `1`, `2`, `3` | Generated line numbers |
| Remaining text | Original file contents |

Line numbers are added to the displayed output.

They are not written into the original file.

This is useful when discussing specific lines of configuration files, scripts, and error reports.

---

### Example 4 — Number only nonempty lines

Assume `spacing.txt` contains text separated by empty lines.

**Command**

```bash
cat -n spacing.txt
```

**Example Output**

```text
     1  Linux
     2
     3
     4  Networking
     5
     6  Cybersecurity
```

Now use `-b`:

```bash
cat -b spacing.txt
```

**Example Output**

```text
     1  Linux


     2  Networking

     3  Cybersecurity
```

**Output Breakdown**

| Option | Empty lines | Nonempty lines |
|---|---|---|
| `-n` | Numbered | Numbered |
| `-b` | Not numbered | Numbered |

The empty lines remain present when using `-b`. Only their numbering is omitted.

A line containing spaces or tabs is not an empty line and may still receive a number.

---

### Example 5 — Reduce repeated empty lines

**Command**

```bash
cat -s spacing.txt
```

**Command Breakdown**

| Component | Purpose |
|---|---|
| `-s` | Squeeze consecutive empty lines |
| `spacing.txt` | Input file |

**Example Output**

```text
Linux

Networking

Cybersecurity
```

Multiple consecutive empty lines are reduced to one empty line.

This can make text reports and configuration output easier to read.

It does not remove every empty line or modify the original file.

---

### Example 6 — Identify line endings

A newline is a control character used to mark the end of a line.

On Linux, a newline is commonly represented by LF, meaning Line Feed.

**Command — GNU/Linux**

```bash
cat -E notes.txt
```

**Example Output**

```text
Linux fundamentals$
Filesystem navigation$
File permissions$
```

**Output Breakdown**

| Symbol | Meaning |
|---|---|
| Text before `$` | Original line contents |
| `$` | Visual marker showing the line ending |

The `$` characters are generated by `cat -E`. They are not necessarily part of the original file.

On macOS, use:

```bash
cat -e notes.txt
```

The `-e` option also enables visible representation of certain nonprinting characters.

---

### Example 7 — Identify tab characters

A tab is a whitespace character commonly used to separate fields or align text.

Assume `fields.txt` contains actual tab characters between the fields.

**Command — GNU/Linux**

```bash
cat -T fields.txt
```

**Example Output**

```text
username^Irole
alice^Iuser
bob^Iadmin
```

**Output Breakdown**

| Component | Meaning |
|---|---|
| `username` | First column heading |
| `^I` | Visible representation of a tab character |
| `role` | Second column heading |
| `alice` | Example username |
| `user` | Example role label |

The `^I` sequence represents a tab. It is not two literal characters stored in the original file.

The role labels in this example are text data, not proof of actual system privileges.

On macOS, use:

```bash
cat -t fields.txt
```

This also enables visible representation of certain nonprinting characters.

---

### Example 8 — Inspect nonprinting characters

Some characters affect how text is interpreted without appearing as ordinary letters or numbers.

These are commonly called control or nonprinting characters.

**Command — GNU/Linux**

```bash
cat -A fields.txt
```

**Example Output**

```text
username^Irole$
alice^Iuser$
bob^Iadmin$
```

**Command Breakdown**

| Component | Purpose |
|---|---|
| `-A` | Enable `-v`, `-E`, and `-T` together |
| `-v` | Display certain nonprinting characters visibly |
| `-E` | Display line-ending markers |
| `-T` | Display tab markers |

**Output Breakdown**

| Marker | Meaning |
|---|---|
| `^I` | Tab |
| `$` | Line ending |
| `^M` | Carriage return, when present |

#### Linux versus Windows line endings

| Format | Characters | Common environment |
|---|---|---|
| LF | Line Feed | Linux and modern macOS |
| CRLF | Carriage Return + Line Feed | Windows |

A file using CRLF line endings may produce:

```text
Linux^M$
Networking^M$
```

The `^M` marker represents a carriage return.

Unexpected CRLF endings can cause problems in some Linux scripts and configuration files.

On macOS, a comparable inspection command is:

```bash
cat -et fields.txt
```

> [!IMPORTANT]
> `cat -A` does not identify every possible encoding problem or invisible Unicode character. Use appropriate byte-level inspection tools when necessary.

---

### Example 9 — Read from standard input

**Command**

```bash
cat
```

Type the following text and press Enter:

```text
Hello Linux
```

In a typical interactive terminal, you may see:

```text
Hello Linux
Hello Linux
```

**Why does the text appear twice?**

| Line | Source |
|---|---|
| First `Hello Linux` | Terminal echo of the text you typed |
| Second `Hello Linux` | Output produced by cat |

The terminal normally echoes keyboard input while `cat` copies its input to standard output.

Press `Ctrl+D` on an empty input line to signal end-of-file.

End-of-file, abbreviated EOF, indicates that no more input is available.

| Keyboard shortcut | Purpose |
|---|---|
| `Ctrl+D` | Signal EOF under normal terminal settings |
| `Ctrl+C` | Interrupt the running command |

---

### Example 10 — Combine files with standard input

The special filename `-` tells `cat` to read from standard input.

**Command**

```bash
printf 'Additional note\n' | cat file1.txt -
```

**Command Breakdown**

| Component | Purpose |
|---|---|
| `printf` | Produce formatted text |
| `\n` | Represent a newline in the format string |
| `\|` | Pass output into the next command |
| `cat file1.txt` | Read the first file |
| `-` | Read from standard input after the file |

**Example Output**

```text
Linux
Networking
Additional note
```

The first two lines come from `file1.txt`.

The final line comes from the output of `printf`.

---

## Shell Redirection

Redirection is a shell feature that changes where a command receives input or sends output.

The shell processes redirection operators before executing the command.

### Essential redirection operators

| Operator | Meaning |
|---|---|
| `>` | Redirect stdout to a file, creating or truncating it |
| `>>` | Append stdout to a file |
| `<` | Read stdin from a file |
| `2>` | Redirect stderr to a file |
| `2>>` | Append stderr to a file |
| `2>&1` | Redirect stderr to the current stdout destination |
| `\|` | Connect one command's stdout to another command's stdin |

---

### Example 1 — Create a text file

**Command**

```bash
cat > new-notes.txt
```

Type:

```text
Learning Linux
Understanding file permissions
```

Press `Ctrl+D` on an empty line to finish.

**Verify**

```bash
cat new-notes.txt
```

**Example Output**

```text
Learning Linux
Understanding file permissions
```

**Command Breakdown**

| Component | Purpose |
|---|---|
| `cat` | Read keyboard input through stdin |
| `>` | Redirect stdout into a file |
| `new-notes.txt` | Destination file |

```mermaid
flowchart LR
    A["Keyboard input"] --> B["cat"]
    B --> C["Shell redirection: >"]
    C --> D["new-notes.txt"]
    classDef input fill:#8957e5,color:#ffffff,stroke:#8957e5
    classDef command fill:#2563eb,color:#ffffff,stroke:#2563eb
    classDef output fill:#238636,color:#ffffff,stroke:#238636
    class A input
    class B,C command
    class D output
```

> [!WARNING]
> If `new-notes.txt` already exists, `>` normally truncates it before cat begins reading input. Truncation means reducing the existing file contents to zero length.

---

### Example 2 — Append text to an existing file

**Command**

```bash
cat >> new-notes.txt
```

Type:

```text
Practicing command combinations
```

Press `Ctrl+D` on an empty line.

**Verify**

```bash
cat new-notes.txt
```

**Example Output**

```text
Learning Linux
Understanding file permissions
Practicing command combinations
```

The original contents remain, and the new text is added at the end.

| Operator | Existing contents |
|---|---|
| `>` | Normally removed before new output is written |
| `>>` | Preserved, with new output appended |

Appending does not automatically insert a newline between old and new contents.

---

### Example 3 — Merge files into a new file

**Command**

```bash
cat file1.txt file2.txt > combined.txt
```

**Command Breakdown**

| Component | Purpose |
|---|---|
| `file1.txt file2.txt` | Input files in the specified order |
| `>` | Redirect combined output |
| `combined.txt` | Destination file |

**Verify**

```bash
cat combined.txt
```

**Example Output**

```text
Linux
Networking
Python
Cybersecurity
```

The original input files remain unchanged, provided the destination is a separate file.

> [!WARNING]
> Never redirect output into one of the input files, as in `cat file1.txt file2.txt > file1.txt`. The shell can truncate the input before cat reads it.

---

### Example 4 — Read input using redirection

**Command**

```bash
cat < notes.txt
```

**Example Output**

```text
Linux fundamentals
Filesystem navigation
File permissions
```

**Command Breakdown**

| Component | Purpose |
|---|---|
| `cat` | Read from standard input |
| `<` | Connect a file to standard input |
| `notes.txt` | Input source |

Compare:

```bash
cat notes.txt
cat < notes.txt
```

Both normally produce the same visible output for a readable regular file.

The difference is that the first command passes a filename to `cat`, while the second uses the shell to connect the file to standard input.

---

### Example 5 — Redirect error messages

Assume `missing.txt` does not exist.

**Command**

```bash
cat missing.txt 2> errors.txt
```

**Command Breakdown**

| Component | Purpose |
|---|---|
| `cat missing.txt` | Attempt to read the file |
| `2` | Standard error file descriptor |
| `>` | Redirect the selected stream |
| `errors.txt` | Destination for error messages |

The terminal normally displays no error message because stderr is redirected.

**Inspect the error file**

```bash
cat errors.txt
```

**Example Output**

```text
cat: missing.txt: No such file or directory
```

The error has been recorded rather than eliminated.

---

### Example 6 — Separate normal output and errors

**Command**

```bash
cat notes.txt missing.txt > output.txt 2> errors.txt
```

**Result**

| Destination | Contents |
|---|---|
| `output.txt` | Successfully read file contents |
| `errors.txt` | Error messages for the missing file |

**Inspect normal output**

```bash
cat output.txt
```

**Example Output**

```text
Linux fundamentals
Filesystem navigation
File permissions
```

**Inspect errors**

```bash
cat errors.txt
```

**Example Output**

```text
cat: missing.txt: No such file or directory
```

This separation is useful when collecting command output for troubleshooting and authorized security assessments.

To send both streams to one file:

```bash
cat notes.txt missing.txt > combined-output.txt 2>&1
```

The shell first redirects stdout to `combined-output.txt`, then makes stderr use the same destination.

Redirection order matters.

---

### Understanding /dev/null

`/dev/null` is a special device that discards data written to it.

**Command**

```bash
cat notes.txt missing.txt 2>/dev/null
```

**Example Output**

```text
Linux fundamentals
Filesystem navigation
File permissions
```

The missing-file error is discarded.

The successful file contents remain visible.

> [!CAUTION]
> Suppressing error messages does not fix the underlying problem. During troubleshooting or security investigations, preserving errors may be more useful than hiding them.

---

## Understanding Heredocs

A here-document, commonly called a heredoc, provides multiline input directly from a shell command or script.

### Create a multiline file

**Command**

```bash
cat > lab-config.txt <<'CONFIG'
environment=development
logging=enabled
debug=false
CONFIG
```

**Verify**

```bash
cat lab-config.txt
```

**Example Output**

```text
environment=development
logging=enabled
debug=false
```

**Command Breakdown**

| Component | Purpose |
|---|---|
| `cat` | Read standard input |
| `> lab-config.txt` | Redirect output into the destination file |
| `<<` | Begin a heredoc |
| `'CONFIG'` | Quoted delimiter marking the input boundary |
| Final `CONFIG` | End of the heredoc |

A delimiter is a marker used to identify where a block of input ends.

The closing delimiter must appear on its own line without additional spaces.

Quoting the opening delimiter prevents shell expansions inside the heredoc body.

### Quoted versus unquoted delimiters

**Quoted delimiter**

```bash
cat <<'TEXT'
Home directory: $HOME
TEXT
```

**Example Output**

```text
Home directory: $HOME
```

The variable name is preserved literally.

**Unquoted delimiter**

```bash
cat <<TEXT
Home directory: $HOME
TEXT
```

**Example Output**

```text
Home directory: /home/user
```

The shell expands `$HOME` into its value.

| Delimiter | Variable expansion |
|---|---|
| `<<'TEXT'` | Disabled |
| `<<TEXT` | Enabled |

> [!TIP]
> Use a quoted heredoc delimiter when writing documentation, scripts, or configuration examples containing literal dollar signs and shell expressions.

---

## Command Combinations

Combining commands allows Linux users to filter, search, count, and organize text efficiently.

### Supporting commands

| Command | Purpose |
|---|---|
| `grep` | Search text for matching patterns |
| `head` | Display the beginning of input |
| `tail` | Display the end of input |
| `wc` | Count lines, words, characters, or bytes |
| `sort` | Sort text lines |
| `uniq` | Process adjacent repeated lines |
| `less` | Browse text interactively |

---

### Combination 1 — Search text for errors

Assume `application.log` contains:

```text
INFO Application started
ERROR Connection failed
INFO Retrying connection
ERROR Request timed out
INFO Application stopped
```

**Command**

```bash
cat application.log | grep -i "error"
```

**Command Breakdown**

| Component | Purpose |
|---|---|
| `cat application.log` | Read log contents |
| `\|` | Pass output into grep |
| `grep` | Select matching lines |
| `-i` | Ignore uppercase and lowercase differences |
| `"error"` | Search pattern |

**Example Output**

```text
ERROR Connection failed
ERROR Request timed out
```

**Output Breakdown**

| Line | Meaning |
|---|---|
| `ERROR Connection failed` | A connection attempt failed |
| `ERROR Request timed out` | A request exceeded its allowed waiting time |

The command selects lines containing the word sequence `error`, regardless of letter case.

It does not establish the underlying cause of the errors.

#### More efficient alternative

```bash
grep -i "error" application.log
```

Because `grep` can read files directly, `cat` is unnecessary here.

> [!TIP]
> Use a pipeline when multiple commands provide useful processing stages. Avoid unnecessary cat commands when another utility can read the input directly.

---

### Combination 2 — Combine files and display the first lines

**Command**

```bash
cat file1.txt file2.txt | head -n 3
```

**Command Breakdown**

| Component | Purpose |
|---|---|
| `cat file1.txt file2.txt` | Concatenate both files |
| `\|` | Pass the combined text |
| `head` | Display the beginning of input |
| `-n 3` | Select the first three lines |

**Example Output**

```text
Linux
Networking
Python
```

The first two lines come from `file1.txt`.

The third line comes from `file2.txt`.

The remaining line, `Cybersecurity`, is not displayed.

---

### Combination 3 — Count lines across multiple files

**Command**

```bash
cat file1.txt file2.txt | wc -l
```

**Example Output**

```text
4
```

**Command Breakdown**

| Component | Purpose |
|---|---|
| `cat` | Combine both input files |
| `\|` | Send combined contents to wc |
| `wc -l` | Count newline characters |

```mermaid
flowchart LR
    A["file1.txt: 2 lines"] --> C["cat"]
    B["file2.txt: 2 lines"] --> C
    C --> D["wc -l"]
    D --> E["Result: 4"]
    classDef input fill:#8957e5,color:#ffffff,stroke:#8957e5
    classDef command fill:#2563eb,color:#ffffff,stroke:#2563eb
    classDef output fill:#238636,color:#ffffff,stroke:#238636
    class A,B input
    class C,D command
    class E output
```

The result is four because the example files contain four newline characters in total.

If the final line does not end with a newline, `wc -l` may report fewer lines than expected.

---

### Combination 4 — Sort and remove repeated lines

Assume `tools.txt` contains:

```text
nmap
grep
nmap
curl
grep
```

**Command**

```bash
cat tools.txt | sort | uniq
```

**Command Breakdown**

| Component | Purpose |
|---|---|
| `cat tools.txt` | Read the input file |
| `sort` | Arrange lines in sorted order |
| `uniq` | Reduce adjacent identical lines to one |
| `\|` | Connect processing stages |

**Example Output**

```text
curl
grep
nmap
```

#### Why is sort used before uniq?

`uniq` only detects adjacent repeated lines.

Sorting places identical lines next to each other.

```mermaid
flowchart LR
    A["Original text"] --> B["sort"]
    B --> C["Identical lines grouped"]
    C --> D["uniq"]
    D --> E["Unique lines"]
    classDef command fill:#2563eb,color:#ffffff,stroke:#2563eb
    classDef output fill:#238636,color:#ffffff,stroke:#238636
    class B,D command
    class E output
```

A shorter alternative is:

```bash
sort -u tools.txt
```

The `-u` option produces unique sorted lines.

Sorting order may depend on locale settings, which control language-specific sorting behavior.

---

### Combination 5 — Count repeated entries

**Command**

```bash
sort tools.txt | uniq -c
```

**Example Output**

```text
      1 curl
      2 grep
      2 nmap
```

**Output Breakdown**

| Count | Entry | Interpretation |
|---:|---|---|
| 1 | curl | Appears once |
| 2 | grep | Appears twice |
| 2 | nmap | Appears twice |

The `-c` option adds the number of adjacent occurrences before each unique line.

This pattern is useful when analyzing repeated events, labels, and text records.

Here, cat is intentionally omitted because sort can read the file directly.

---

### Combination 6 — Browse combined files

**Command**

```bash
cat file1.txt file2.txt | less
```

**Command Breakdown**

| Component | Purpose |
|---|---|
| `cat` | Combine both files |
| `\|` | Send the combined text to less |
| `less` | Display the text in an interactive pager |

A pager is a program that allows users to browse text one screen at a time.

| Key | Action |
|---|---|
| `Space` | Move forward one screen |
| `b` | Move backward one screen |
| `/pattern` | Search forward |
| `n` | Repeat the search |
| `q` | Quit |

For a single file, prefer:

```bash
less application.log
```

---

### Quick comparison

| Combination | Purpose |
|---|---|
| `cat file1.txt file2.txt` | Concatenate files |
| `cat file1.txt file2.txt \| head -n 3` | Preview combined contents |
| `cat file1.txt file2.txt \| wc -l` | Count combined newlines |
| `grep -i "error" application.log` | Search for error messages |
| `sort tools.txt \| uniq -c` | Count repeated entries |
| `cat file1.txt file2.txt \| less` | Browse combined text |

---

## Real-World Applications

| Scenario | Command | Practical purpose |
|---|---|---|
| Operating system identification | `cat /etc/os-release` | Identify Linux distribution and version |
| Configuration inspection | `cat /etc/hostname` | Inspect configured hostname |
| Local network configuration | `cat /etc/hosts` | Review local hostname mappings |
| Code review | `cat -n script.sh` | Display source code with line numbers |
| Report generation | `cat report1.txt report2.txt > combined.txt` | Merge text reports |
| Formatting investigation | `cat -A config.txt` | Inspect tabs and line endings on GNU/Linux |
| Troubleshooting | `grep -i "error" application.log` | Locate matching error messages |
| Error collection | `cat input.txt 2> errors.txt` | Record diagnostic output |

These commands require the specified files to exist and the user to have sufficient permissions.

---

## Cybersecurity Applications

The following examples are intended for authorized security assessments, CTF environments, and systems you own or have permission to inspect.

### 1. Operating system enumeration

Enumeration means systematically collecting information about a system.

**Command**

```bash
cat /etc/os-release
```

**Example Output (excerpt)**

```text
PRETTY_NAME="Ubuntu 24.04 LTS"
NAME="Ubuntu"
VERSION_ID="24.04"
ID=ubuntu
ID_LIKE=debian
```

**Output Breakdown**

| Field | Meaning |
|---|---|
| `PRETTY_NAME` | Human-readable distribution name |
| `NAME` | Distribution name |
| `VERSION_ID` | Distribution version identifier |
| `ID` | Machine-readable distribution identifier |
| `ID_LIKE` | Related distribution families |

LTS means Long-Term Support.

**Security relevance**

Identifying the operating system helps determine applicable documentation, package management tools, security advisories, and assessment procedures.

An operating system version alone does not prove that a vulnerability is present.

---

### 2. Local account information inspection

**Command**

```bash
cat /etc/passwd
```

**Example Output (excerpt)**

```text
root:x:0:0:root:/root:/bin/bash
alice:x:1000:1000:Alice:/home/alice:/bin/bash
```

Each line describes a local account using colon-separated fields.

**Output Breakdown**

| Position | Example value | Meaning |
|---|---|---|
| 1 | `alice` | Account name |
| 2 | `x` | Password information is normally stored separately |
| 3 | `1000` | User ID, or UID |
| 4 | `1000` | Primary group ID, or GID |
| 5 | `Alice` | Descriptive account information |
| 6 | `/home/alice` | Home directory |
| 7 | `/bin/bash` | Configured login shell |

A UID is a numeric identifier assigned to a user account.

A GID is a numeric identifier assigned to a group.

On Linux, UID 0 identifies an account with root identity.

**Security relevance**

Account information is useful during authorized user-account reviews and access-control assessments.

The `/etc/passwd` file normally does not contain password hashes on modern Linux systems using shadow passwords.

> [!IMPORTANT]
> Account information does not establish that an account is currently active, compromised, or accessible.

---

### 3. Local hostname mapping inspection

**Command**

```bash
cat /etc/hosts
```

**Example Output**

```text
127.0.0.1 localhost
127.0.1.1 lab-machine
```

**Output Breakdown**

| Component | Meaning |
|---|---|
| `127.0.0.1` | IPv4 loopback address |
| `localhost` | Conventional local hostname |
| `127.0.1.1` | Another address in the IPv4 loopback range |
| `lab-machine` | Example system hostname |

A loopback address refers to the local system rather than a remote network device.

The hosts file provides local hostname-to-address mappings.

**Security relevance**

Reviewing unexpected hostname mappings can help investigate name-resolution problems and unauthorized configuration changes.

An unfamiliar mapping should be verified against the expected system configuration before drawing conclusions.

---

### 4. Authentication log review

On systems that maintain `/var/log/auth.log`, authorized users may inspect authentication-related events.

For large logs, use a filtering utility rather than displaying the entire file.

**Command**

```bash
grep -i "failed password" /var/log/auth.log
```

**Example Output (illustrative)**

```text
Dec 22 10:15:03 lab sshd[1234]: Failed password for alice from 192.0.2.10 port 54321 ssh2
```

**Output Breakdown**

| Field | Meaning |
|---|---|
| `Dec 22 10:15:03` | Event timestamp |
| `lab` | Example hostname |
| `sshd` | SSH server process |
| `[1234]` | Process ID |
| `Failed password` | Password authentication failed |
| `alice` | Account referenced by the event |
| `192.0.2.10` | Example source IP address |
| `54321` | Source network port |
| `ssh2` | SSH protocol version indicator |

A process ID, abbreviated PID, identifies a running process.

SSH stands for Secure Shell, a protocol used for secure remote communication.

The address `192.0.2.10` belongs to a range reserved for documentation examples.

**Security relevance**

Failed authentication events can help identify login problems and patterns requiring further investigation.

A single failed login does not establish that an attack occurred.

Log access may require additional permissions, and some Linux systems store authentication events in a system journal instead.

---

### 5. Inspect script contents before execution

**Command**

```bash
cat -n script.sh
```

**Example Output**

```text
     1  #!/bin/bash
     2  echo "Starting system check"
     3  pwd
     4  ls -lah
```

**Output Breakdown**

| Line | Meaning |
|---|---|
| 1 | Shebang identifying the intended script interpreter |
| 2 | Print a status message |
| 3 | Display the current working directory |
| 4 | Display detailed directory contents |

A shebang is a line beginning with `#!` that identifies the interpreter used when executing a script directly.

**Security relevance**

Reading a script before execution helps users understand its intended behavior.

However, reading visible source code alone does not guarantee that a script is safe. It may depend on other files, programs, or environmental conditions.

The cat command displays the script without executing its contents.

---

### 6. Identify unexpected text formatting

**Command — GNU/Linux**

```bash
cat -A lab-config.txt
```

**Possible Output**

```text
environment=development$
logging=enabled^M$
debug=false$
```

**Output Breakdown**

| Marker | Meaning |
|---|---|
| `$` | Line-ending marker |
| `^M` | Carriage return |

The second line contains an unexpected carriage return in this example.

**Security relevance**

Unexpected control characters or inconsistent line endings may cause configuration parsing problems or make text harder to interpret.

Their presence alone does not prove malicious manipulation.

For unknown or binary files, identify the file type before displaying raw contents.

```bash
file unknown-file
```

See [file — Identify File Types](file.md).

---

## Choosing the Right Command

The cat command is useful, but it is not always the most appropriate tool.

| Command | Best used for |
|---|---|
| `cat` | Small text files and concatenation |
| `less` | Large text files and interactive reading |
| `head` | Previewing the beginning of a file |
| `tail` | Inspecting the end of a file |
| `tail -f` | Following newly appended log data |
| `grep` | Searching for matching text |
| `file` | Identifying file types |
| `xxd` | Inspecting hexadecimal byte representations |
| `od` | Displaying byte-level representations |

Hexadecimal is a base-16 numbering system commonly used to represent binary data.

### Compare practical commands

```bash
cat notes.txt
less application.log
head -n 5 application.log
tail -n 5 application.log
grep -i "error" application.log
```

| Command | Result |
|---|---|
| `cat notes.txt` | Display the entire small file |
| `less application.log` | Browse the log interactively |
| `head -n 5` | Display the first five lines |
| `tail -n 5` | Display the last five lines |
| `grep -i "error"` | Display matching lines |

> [!TIP]
> Choose a command based on the information you need, rather than displaying an entire file unnecessarily.

---

## Common Errors and Mistakes

### Error 1 — No such file or directory

**Command**

```bash
cat missing.txt
```

**Possible Output**

```text
cat: missing.txt: No such file or directory
```

**Meaning**

The specified file or a required path component does not exist.

Check the current directory and filename:

```bash
pwd
ls -lah
```

---

### Error 2 — Permission denied

**Command**

```bash
cat private.txt
```

**Possible Output**

```text
cat: private.txt: Permission denied
```

**Meaning**

The current user lacks the required access permissions.

Inspect the file metadata:

```bash
ls -l private.txt
```

**Example Output**

```text
-rw------- 1 alice alice 120 Dec 22 10:00 private.txt
```

| Component | Meaning |
|---|---|
| `-` | Regular file |
| `rw-` | Owner can read and write |
| `---` | Group has no ordinary permissions |
| `---` | Others have no ordinary permissions |
| `alice alice` | Owner and associated group |
| `120` | File size in bytes |

The numeric permission mode is `600`.

An ordinary user other than the owner cannot normally read this file through these permission bits.

Actual access also depends on directory permissions, access control lists, and applicable privileges.

See [Understanding File Permissions](ls.md#understanding-file-permissions).

---

### Error 3 — Is a directory

**Command**

```bash
cat /etc
```

**Possible Output**

```text
cat: /etc: Is a directory
```

**Meaning**

The supplied path is a directory rather than a readable regular file.

Use:

```bash
ls -lah /etc
```

This lists the directory's entries.

---

### Error 4 — Accidentally overwriting a file

The following is an unsafe example and should not be executed on important files:

```bash
cat notes.txt > notes.txt
```

The shell may truncate `notes.txt` before cat reads it.

```mermaid
flowchart TD
    A["Shell receives command"] --> B["Output file is truncated"]
    B --> C["cat attempts to read the file"]
    C --> D["Original contents may be lost"]
    classDef warning fill:#b42318,color:#ffffff,stroke:#b42318
    class B,D warning
```

Use a separate destination when creating transformed or combined output.

```bash
cat notes.txt > notes-copy.txt
```

The destination must not refer to the same underlying file through a hard link or symbolic link.

---

### Error 5 — Displaying binary or unknown files

Binary files may contain bytes that are not intended to be displayed as ordinary terminal text.

Printing unknown binary data may produce unreadable output or terminal control sequences.

Identify the file first:

```bash
file unknown-file
```

**Possible Output**

```text
unknown-file: ELF 64-bit LSB pie executable, x86-64
```

ELF stands for Executable and Linkable Format, a common Linux format for executables and related binary objects.

For controlled byte-level inspection:

```bash
xxd -l 64 unknown-file
```

| Component | Purpose |
|---|---|
| `xxd` | Display hexadecimal and text representations |
| `-l 64` | Limit inspection to 64 bytes |
| `unknown-file` | Input file |

This avoids dumping the entire binary file directly into the terminal.

---

### Other common mistakes

| Mistake | Correct understanding |
|---|---|
| Assuming cat modifies the input file | Ordinary cat operations only read input |
| Confusing `>` and `>>` | Overwrite versus append |
| Assuming line numbers are saved | `-n` changes output, not the original file |
| Assuming `-b` removes empty lines | It only skips numbering them |
| Assuming cat inserts separators | Files are concatenated without automatic separators |
| Using cat for every text search | grep can read files directly |
| Displaying very large logs | Prefer less, tail, head, or grep |
| Hiding every error with `/dev/null` | Important diagnostic information may be lost |

---

## Linux and macOS Compatibility

Linux commonly uses GNU cat, while macOS uses a BSD-derived implementation.

Most basic operations work on both systems.

| Operation | GNU/Linux | macOS |
|---|---|---|
| Display contents | `cat file.txt` | `cat file.txt` |
| Number all lines | `cat -n file.txt` | `cat -n file.txt` |
| Number nonempty lines | `cat -b file.txt` | `cat -b file.txt` |
| Squeeze empty lines | `cat -s file.txt` | `cat -s file.txt` |
| Show line endings | `cat -E file.txt` | `cat -e file.txt` |
| Show tabs | `cat -T file.txt` | `cat -t file.txt` |
| Combined visible-character inspection | `cat -A file.txt` | `cat -et file.txt` |

The macOS `-e` and `-t` options also enable visible representation of certain nonprinting characters.

System paths also differ between Linux and macOS.

For example, `/etc/os-release` is common on Linux but is not a standard macOS system identification file.

Use local documentation to verify supported options:

```bash
man cat
```

---

## Hands-on Practice

### Lab — Create a dedicated text-processing workspace

Create a new temporary practice directory.

```bash
lab_dir=$(mktemp -d "$HOME/linux-cat-lab.XXXXXX")
cd "$lab_dir" && pwd
```

**Command Breakdown**

| Component | Meaning |
|---|---|
| `mktemp -d` | Create a uniquely named temporary directory |
| `XXXXXX` | Template replaced with unique characters |
| `$(...)` | Capture command output |
| `lab_dir` | Variable storing the created directory path |
| `cd "$lab_dir"` | Enter the practice directory |
| `&& pwd` | Verify the location if navigation succeeds |

If directory creation or navigation fails, stop and resolve the error before continuing.

### Create practice files

```bash
printf 'Linux fundamentals\nFilesystem navigation\nFile permissions\n' > notes.txt

printf 'Linux\nNetworking\n' > file1.txt

printf 'Python\nCybersecurity\n' > file2.txt

printf 'Linux\n\n\nNetworking\n\nCybersecurity\n' > spacing.txt

printf 'username\trole\nalice\tuser\nbob\tadmin\n' > fields.txt

printf 'nmap\ngrep\nnmap\ncurl\ngrep\n' > tools.txt
```

The `printf` command generates formatted text.

| Escape sequence | Meaning |
|---|---|
| `\n` | Newline |
| `\t` | Tab |

Create an illustrative application log:

```bash
cat > application.log <<'LOG'
INFO Application started
ERROR Connection failed
INFO Retrying connection
ERROR Request timed out
INFO Application stopped
LOG
```

### Practice tasks

- [ ] Display the contents of notes.txt.
- [ ] Concatenate file1.txt and file2.txt.
- [ ] Display line numbers.
- [ ] Compare cat -n with cat -b.
- [ ] Reduce repeated empty lines.
- [ ] Identify tab characters and line endings.
- [ ] Merge two files into a separate output file.
- [ ] Append a new line to the combined file.
- [ ] Redirect an error into errors.txt.
- [ ] Search the application log for errors.
- [ ] Count repeated entries in tools.txt.
- [ ] Explain stdin, stdout, and stderr.
- [ ] Explain why redirecting output into an input file is dangerous.

### Practice commands

```bash
cat notes.txt

cat file1.txt file2.txt

cat -n spacing.txt
cat -b spacing.txt
cat -s spacing.txt

cat -et fields.txt

cat file1.txt file2.txt > combined.txt

printf 'Additional practice\n' >> combined.txt

cat combined.txt

cat missing.txt 2> errors.txt
cat errors.txt

grep -i "error" application.log

sort tools.txt | uniq -c

cat file1.txt file2.txt | wc -l
```

### Expected results

| Task | Expected result |
|---|---|
| Read notes.txt | Three lines of text |
| Concatenate both files | Four lines of text |
| Number spacing.txt with -n | Six numbered lines |
| Number spacing.txt with -b | Three numbered nonempty lines |
| Squeeze spacing.txt | One empty line between text sections |
| Inspect fields.txt | Visible tab and line-ending markers |
| Append to combined.txt | Five lines of text |
| Search application.log | Two matching error lines |
| Count combined newlines | 4 |
| Count repeated tools | curl: 1, grep: 2, nmap: 2 |

After completing the lab, you should understand how text moves between commands, how redirection changes input and output destinations, and how to inspect file contents without unnecessarily modifying the source data.

---

## Quick Reference

```bash
cat file.txt                  # Display file contents
cat file1.txt file2.txt       # Concatenate files
cat -n file.txt               # Number all lines
cat -b file.txt               # Number nonempty lines
cat -s file.txt               # Squeeze repeated empty lines
cat -E file.txt               # Show line endings on GNU/Linux
cat -T file.txt               # Show tabs on GNU/Linux
cat -A file.txt               # Inspect visible control markers on GNU/Linux
cat -et file.txt              # Comparable inspection on macOS
cat                           # Read from standard input
cat > new.txt                 # Write input through shell redirection
cat >> existing.txt           # Append input through shell redirection
cat < file.txt                # Read file through standard input
cat file1.txt file2.txt > merged.txt
cat missing.txt 2> errors.txt
cat file1.txt file2.txt | wc -l
cat file1.txt file2.txt | head -n 5
grep -i "error" application.log
sort tools.txt | uniq -c
```

## Key Takeaways

- cat reads and concatenates input data.
- Ordinary cat operations do not modify the input files.
- Standard input, output, and error are separate streams.
- Shell redirection controls where input and output go.
- The > operator can truncate existing files.
- The >> operator appends output.
- Pipes connect command output to another command's input.
- Line numbering and visible-character options change displayed output.
- Large files are often better inspected with less, head, tail, or grep.
- File contents provide useful security information but require context and interpretation.
- Unknown binary files should be identified before displaying their raw contents.

---

## Related Commands

| Command | Purpose |
|---|---|
| [ls](ls.md) | List files and inspect metadata |
| [cd](cd.md) | Navigate directories |
| [file](file.md) | Identify file types |
| [du](du.md) | Analyze disk usage |
| [find](find.md) | Search the filesystem |
| `less` | Browse text interactively |
| `head` | Display the beginning of input |
| `tail` | Display the end of input |
| `grep` | Search text |
| `wc` | Count text properties |
| `sort` | Sort lines |
| `uniq` | Process adjacent repeated lines |
| `printf` | Generate formatted output |
| `xxd` | Inspect hexadecimal byte representations |

## References

- [GNU Coreutils — cat invocation](https://www.gnu.org/software/coreutils/manual/html_node/cat-invocation.html)
- [Linux manual — cat(1)](https://man7.org/linux/man-pages/man1/cat.1.html)
- [GNU Bash — Redirections](https://www.gnu.org/software/bash/manual/html_node/Redirections.html)
- [GNU Bash — Pipelines](https://www.gnu.org/software/bash/manual/html_node/Pipelines.html)
- [Linux manual — passwd(5)](https://man7.org/linux/man-pages/man5/passwd.5.html)
- [Linux manual — os-release(5)](https://man7.org/linux/man-pages/man5/os-release.5.html)
- Local documentation: `man cat`

---

[Back to Linux Basics](README.md)

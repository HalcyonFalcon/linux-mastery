# file — Identify File Types

![Linux](https://img.shields.io/badge/Linux-Fundamentals-2563EB)
![Level](https://img.shields.io/badge/Level-Beginner-238636)
![Security](https://img.shields.io/badge/Focus-Cybersecurity-8957E5)

Identify file formats, inspect file signatures, understand binary and text data, and recognize misleading file extensions.

[Back to Linux Basics](README.md)

---

## Table of Contents

- [Overview](#overview)
- [How It Works](#how-it-works)
- [Syntax](#syntax)
- [Essential Options](#essential-options)
- [Understanding File Types](#understanding-file-types)
- [Magic Bytes and File Signatures](#magic-bytes-and-file-signatures)
- [Understanding Text Encoding](#understanding-text-encoding)
- [Understanding MIME Types](#understanding-mime-types)
- [Understanding Executable Formats](#understanding-executable-formats)
- [Practical Examples](#practical-examples)
- [Command Combinations](#command-combinations)
- [Real-World Applications](#real-world-applications)
- [Cybersecurity Applications](#cybersecurity-applications)
- [Common Errors and Mistakes](#common-errors-and-mistakes)
- [Linux and macOS Compatibility](#linux-and-macos-compatibility)
- [Hands-on Practice](#hands-on-practice)
- [Quick Reference](#quick-reference)
- [Key Takeaways](#key-takeaways)
- [Related Commands](#related-commands)
- [References](#references)

---

## Overview

The `file` command identifies the probable type and format of a file by examining its filesystem properties and contents.

Unlike commands that rely primarily on filenames or extensions, `file` examines characteristics of the actual data.

Common uses include:

- Identifying unknown files.
- Distinguishing text files from binary files.
- Recognizing executable formats.
- Identifying compressed files and archives.
- Detecting misleading file extensions.
- Inspecting character encodings.
- Determining MIME types.
- Performing initial file analysis during security investigations.

### Why file extensions are not enough

A file extension is the suffix at the end of a filename.

| Filename | Extension | Common expected format |
|---|---|---|
| `notes.txt` | `.txt` | Plain text |
| `photo.png` | `.png` | PNG image |
| `report.pdf` | `.pdf` | PDF document |
| `program.exe` | `.exe` | Windows executable |
| `archive.zip` | `.zip` | ZIP archive |

However, renaming a file does not normally change its internal format.

A PNG image renamed to `notes.txt` still contains PNG image data.

```mermaid
flowchart LR
    A["photo.png"] --> B["Rename file"]
    B --> C["notes.txt"]
    C --> D["Internal PNG data remains unchanged"]
    classDef original fill:#2563eb,color:#ffffff,stroke:#2563eb
    classDef operation fill:#8957e5,color:#ffffff,stroke:#8957e5
    classDef result fill:#238636,color:#ffffff,stroke:#238636
    class A,C original
    class B operation
    class D result
```

> [!IMPORTANT]
> A filename extension is a naming convention, not proof of a file's actual format or safety.

---

## How It Works

The `file` utility commonly performs three categories of tests.

| Test | Purpose |
|---|---|
| Filesystem tests | Examine filesystem metadata and special file types |
| Magic tests | Compare file data against known format-identification rules |
| Language tests | Examine text characteristics and possible text formats |

### 1. Filesystem tests

These tests identify properties such as:

- Regular files.
- Directories.
- Symbolic links.
- Empty files.
- Device files.
- Named pipes.
- Sockets.

### 2. Magic tests

These tests examine patterns within file contents.

Known patterns are compared against rules stored in a magic database.

The magic database contains format-identification rules describing byte patterns, offsets, numeric values, strings, and other characteristics associated with known file formats.

### 3. Language tests

When appropriate, the utility examines text characteristics to identify possible encodings, scripts, and text formats.

```mermaid
flowchart TD
    A["Input file"] --> B["Filesystem tests"]
    B --> C{"Recognized?"}
    C -->|Yes| G["Report file type"]
    C -->|No| D["Magic tests"]
    D --> E{"Recognized?"}
    E -->|Yes| G
    E -->|No| F["Text and language tests"]
    F --> H["Report probable format or generic data"]
    classDef input fill:#8957e5,color:#ffffff,stroke:#8957e5
    classDef process fill:#2563eb,color:#ffffff,stroke:#2563eb
    classDef result fill:#238636,color:#ffffff,stroke:#238636
    class A input
    class B,D,F process
    class G,H result
```

The diagram represents the general identification process. Exact behavior depends on the implementation, options, and installed magic database.

> [!NOTE]
> The file command provides a classification based on available evidence. It does not guarantee that a file is valid, complete, harmless, or correctly identified.

---

## Syntax

```bash
file [OPTIONS] FILE...
```

| Component | Meaning |
|---|---|
| `file` | Identify file types |
| `OPTIONS` | Modify identification or output behavior |
| `FILE` | Path to a file or filesystem entry |
| `...` | Multiple paths may be supplied |

### Basic usage

```bash
file notes.txt
```

### Multiple files

```bash
file notes.txt photo.png archive.zip
```

### Standard input

```bash
printf 'Hello Linux\n' | file -
```

The `-` argument tells file to inspect data received through standard input.

---

## Essential Options

| Option | Long form | Purpose |
|---|---|---|
| `-b` | `--brief` | Omit the filename from the output |
| `-i` | `--mime` on GNU/Linux | Display MIME type and encoding |
| — | `--mime-type` | Display only the MIME type |
| — | `--mime-encoding` | Display only the encoding classification |
| `-L` | `--dereference` | Follow symbolic links |
| `-h` | `--no-dereference` | Inspect symbolic links without following them |
| `-z` | `--uncompress` | Attempt to inspect compressed contents |
| `-k` | `--keep-going` | Continue searching for additional magic matches |
| `-f` | `--files-from` | Read input filenames from a specified file |
| `-0` | `--print0` | Add a NUL character after the filename |
| `-m` | `--magic-file` | Use a specified magic database or magic rules file |
| `-v` | `--version` | Display version information |
| `--` | — | End option processing |

A NUL character is a byte with numeric value zero. It is different from the printable character `0`.

> [!IMPORTANT]
> Short options can differ between operating systems. In particular, macOS file may interpret `-i` differently from GNU/Linux. Prefer `--mime` or `--mime-type` for MIME inspection.

---

## Understanding File Types

Linux systems contain several categories of filesystem entries.

| Type | Description | Example |
|---|---|---|
| Regular file | Stores data | `notes.txt` |
| Directory | Contains filesystem entries | `/etc` |
| Symbolic link | Stores a path to another entry | `/bin` on some systems |
| Character device | Provides a character-oriented device interface | `/dev/null` |
| Block device | Provides block-oriented storage access | `/dev/sda` |
| Named pipe | Provides interprocess communication | A FIFO created with mkfifo |
| Socket | Provides a communication endpoint | A Unix domain socket |

See [ls — File Types and Permissions](ls.md) for filesystem type indicators.

### Regular file formats

Regular files can contain different forms of data.

| Category | Examples |
|---|---|
| Plain text | TXT, configuration files |
| Structured text | JSON, XML, CSV |
| Source code | Python, C, JavaScript |
| Images | PNG, JPEG, GIF |
| Documents | PDF, DOCX |
| Executables | ELF, PE, Mach-O |
| Archives | TAR, ZIP |
| Compressed data | GZIP, XZ, BZIP2 |
| Audio and video | WAV, MP3, MP4 |

### Text versus binary files

A text file stores data intended to be interpreted as characters using a particular encoding.

A binary file stores data that generally requires format-specific interpretation rather than ordinary text display.

All files ultimately consist of bytes.

```mermaid
flowchart TD
    A["File data — Sequence of bytes"] --> B["Text interpretation"]
    A --> C["Binary format interpretation"]
    B --> D["Characters and readable text"]
    C --> E["Images, executables, compressed data"]
    classDef data fill:#8957e5,color:#ffffff,stroke:#8957e5
    classDef category fill:#2563eb,color:#ffffff,stroke:#2563eb
    classDef result fill:#238636,color:#ffffff,stroke:#238636
    class A data
    class B,C category
    class D,E result
```

The distinction depends on how the data is intended to be interpreted.

---

## Magic Bytes and File Signatures

### Understanding bytes

A bit is a binary digit with a value of either `0` or `1`.

A byte normally consists of eight bits.

One byte can represent 256 possible values, ranging from 0 to 255.

### Understanding hexadecimal

Hexadecimal is a base-16 numbering system commonly used to represent byte values.

It uses the following symbols:

```text
0 1 2 3 4 5 6 7 8 9 A B C D E F
```

Two hexadecimal digits can represent one byte.

| Decimal | Binary | Hexadecimal |
|---:|---|---|
| 0 | `00000000` | `00` |
| 10 | `00001010` | `0A` |
| 65 | `01000001` | `41` |
| 127 | `01111111` | `7F` |
| 255 | `11111111` | `FF` |

For example, the ASCII character `A` has decimal value 65, represented as hexadecimal `41`.

### What are magic bytes?

Magic bytes are recognizable byte patterns associated with particular file formats.

A file signature is an identifying pattern that can help distinguish one format from another.

Many formats contain signatures near the beginning of the file. Other identification rules examine data at different offsets or use multiple conditions.

An offset is a position measured from the beginning of a file.

Offset `0` refers to the first byte.

### Common file signatures

| Format | Common hexadecimal signature | Typical location |
|---|---|---|
| PNG | `89 50 4E 47 0D 0A 1A 0A` | Beginning |
| JPEG | `FF D8 FF` | Beginning |
| GIF87a | `47 49 46 38 37 61` | Beginning |
| GIF89a | `47 49 46 38 39 61` | Beginning |
| PDF | `25 50 44 46 2D` | Header |
| ELF | `7F 45 4C 46` | Beginning |
| DOS/PE candidate | `4D 5A` | Beginning |
| ZIP local file header | `50 4B 03 04` | Commonly at beginning |
| GZIP | `1F 8B` | Beginning |
| XZ | `FD 37 7A 58 5A 00` | Beginning |
| SQLite 3 | `53 51 4C 69 74 65 20 66` | Beginning of its longer signature |

These patterns are useful identification clues, not complete format-validation rules.

For example, ZIP-based document formats can share ZIP signatures, and an `MZ` header alone does not establish that a file is a valid PE executable.

### Inspecting a PNG signature

Assume `image.png` is a PNG image.

```bash
xxd -l 8 image.png
```

**Example Output**

```text
00000000: 8950 4e47 0d0a 1a0a  .PNG....
```

**Command Breakdown**

| Component | Purpose |
|---|---|
| `xxd` | Display file bytes in hexadecimal |
| `-l 8` | Read at most eight bytes |
| `image.png` | Input file |

**Output Breakdown**

| Component | Meaning |
|---|---|
| `00000000` | Starting byte offset in hexadecimal |
| `8950 4e47 0d0a 1a0a` | First eight bytes |
| `.PNG....` | Printable-character representation |

The dots in the right-hand column represent bytes that are not displayed as ordinary printable characters.

### PNG signature breakdown

| Byte | Meaning |
|---|---|
| `89` | Non-ASCII signature byte |
| `50` | ASCII character P |
| `4E` | ASCII character N |
| `47` | ASCII character G |
| `0D` | Carriage return |
| `0A` | Line feed |
| `1A` | Control character SUB |
| `0A` | Line feed |

```mermaid
flowchart LR
    A["89"] --> B["50 4E 47"]
    B --> C["0D 0A 1A 0A"]
    A1["Non-ASCII byte"] -.-> A
    B1["PNG"] -.-> B
    C1["Control bytes"] -.-> C
    classDef signature fill:#2563eb,color:#ffffff,stroke:#2563eb
    classDef explanation fill:#8957e5,color:#ffffff,stroke:#8957e5
    class A,B,C signature
    class A1,B1,C1 explanation
```

> [!IMPORTANT]
> A recognizable signature does not prove that the remainder of a file is valid. A malformed or deliberately modified file may still contain recognizable magic bytes.

---

## Understanding Text Encoding

Character encoding defines how characters are represented using numeric values and bytes.

### ASCII

ASCII stands for American Standard Code for Information Interchange.

Standard ASCII defines 128 values, ranging from 0 to 127.

| Character | Decimal | Hexadecimal |
|---|---:|---|
| `A` | 65 | `41` |
| `B` | 66 | `42` |
| `a` | 97 | `61` |
| `0` | 48 | `30` |
| Space | 32 | `20` |
| Line feed | 10 | `0A` |

Example:

```bash
printf 'ABC\n' | xxd
```

**Example Output**

```text
00000000: 4142 430a  ABC.
```

| Byte | Interpretation |
|---|---|
| `41` | A |
| `42` | B |
| `43` | C |
| `0A` | Newline |

### Unicode

Unicode is a standard that assigns identifiers, called code points, to characters used across different languages and writing systems.

Unicode supports:

- English letters.
- Bengali characters.
- Arabic characters.
- Chinese characters.
- Mathematical symbols.
- Emoji.

Unicode itself is not a single byte encoding.

### UTF-8

UTF-8 is an encoding used to represent Unicode code points as bytes.

It uses between one and four bytes per Unicode code point.

ASCII characters use the same single-byte values in UTF-8.

| Character | Unicode code point | UTF-8 bytes |
|---|---|---|
| A | `U+0041` | `41` |
| é | `U+00E9` | `C3 A9` |
| Bengali letter KA | `U+0995` | `E0 A6 95` |
| Euro sign | `U+20AC` | `E2 82 AC` |

### Compare ASCII and UTF-8

```mermaid
flowchart TD
    A["Text characters"] --> B["ASCII encoding"]
    A --> C["UTF-8 encoding"]
    B --> D["A = 41"]
    C --> E["A = 41"]
    C --> F["é = C3 A9"]
    C --> G["Bengali KA = E0 A6 95"]
    classDef input fill:#8957e5,color:#ffffff,stroke:#8957e5
    classDef encoding fill:#2563eb,color:#ffffff,stroke:#2563eb
    classDef bytes fill:#238636,color:#ffffff,stroke:#238636
    class A input
    class B,C encoding
    class D,E,F,G bytes
```

### Inspect text encoding

```bash
file notes.txt
```

**Possible Output**

```text
notes.txt: ASCII text
```

For a file containing non-ASCII UTF-8 characters:

```text
unicode.txt: Unicode text, UTF-8 text
```

These classifications describe the detected text characteristics.

> [!NOTE]
> Encoding detection is not always conclusive. ASCII-only data is also valid UTF-8, and some byte sequences may be valid under multiple encodings.

---

## Understanding MIME Types

MIME stands for Multipurpose Internet Mail Extensions.

A MIME type, also called a media type, describes the format or category of data.

MIME types are commonly used in:

- Web browsers.
- HTTP requests and responses.
- Email attachments.
- File upload systems.
- Application programming interfaces.

### MIME type structure

```text
type/subtype
```

For example:

```text
image/png
```

| Component | Meaning |
|---|---|
| `image` | General media category |
| `/` | Separator |
| `png` | Specific media subtype |

### Common MIME types

| MIME type | Description |
|---|---|
| `text/plain` | Plain text |
| `text/html` | HTML document |
| `application/json` | JSON data |
| `application/pdf` | PDF document |
| `image/png` | PNG image |
| `image/jpeg` | JPEG image |
| `application/zip` | ZIP archive |
| `application/gzip` | GZIP data |
| `application/octet-stream` | Generic binary data |
| `audio/mpeg` | MPEG audio |
| `video/mp4` | MP4 video |

### Inspect MIME information

```bash
file --mime notes.txt
```

**Example Output**

```text
notes.txt: text/plain; charset=us-ascii
```

**Output Breakdown**

| Component | Meaning |
|---|---|
| `notes.txt` | Input filename |
| `text/plain` | Detected media type |
| `charset` | Character encoding parameter |
| `us-ascii` | Detected ASCII encoding |

For a PNG image:

```bash
file --mime image.png
```

**Example Output**

```text
image.png: image/png; charset=binary
```

The `binary` classification indicates that file does not interpret the data as ordinary encoded text.

It is not a character encoding in the same sense as UTF-8.

> [!IMPORTANT]
> A MIME type supplied by a browser, uploader, or filename-based application should not be treated as proof of the actual file format.

---

## Understanding Executable Formats

An executable is a file containing instructions or other information that an operating system can use to run a program.

Different operating systems commonly use different native executable formats.

| Format | Full name | Common platform |
|---|---|---|
| ELF | Executable and Linkable Format | Linux |
| PE | Portable Executable | Windows |
| Mach-O | Mach Object | macOS |
| Shell script | Text interpreted by a shell | Unix-like systems |

### ELF — Linux

ELF is used for executables, shared libraries, object files, and other binary objects.

Its identifying signature begins with:

```text
7F 45 4C 46
```

The last three bytes represent the ASCII letters ELF.

**Command**

```bash
file -L /bin/ls
```

**Example Output (illustrative)**

```text
/bin/ls: ELF 64-bit LSB pie executable, x86-64, dynamically linked, stripped
```

### Output Breakdown

| Component | Meaning |
|---|---|
| `ELF` | Executable and Linkable Format |
| `64-bit` | ELF class uses 64-bit structures |
| `LSB` | Little-endian byte ordering |
| `pie executable` | Position-independent executable |
| `x86-64` | Target processor architecture |
| `dynamically linked` | Uses shared libraries at runtime |
| `stripped` | Certain symbol or debugging information has been removed |

### Understanding architecture

Processor architecture defines characteristics of the instructions and execution model supported by a processor.

| Architecture | Common usage |
|---|---|
| `x86-64` | 64-bit Intel and AMD systems |
| `ARM` | Various ARM-based systems |
| `AArch64` | 64-bit ARM architecture |
| `arm64` | Common alternative name for 64-bit ARM |

A file compiled for one architecture may not run natively on another architecture.

### Understanding endianness

Endianness describes the order in which the bytes of a multibyte value are stored.

Consider the hexadecimal value:

```text
0x12345678
```

| Byte order | Bytes at increasing memory addresses |
|---|---|
| Big-endian | `12 34 56 78` |
| Little-endian | `78 56 34 12` |

```mermaid
flowchart TD
    A["Value: 0x12345678"] --> B["Big-endian"]
    A --> C["Little-endian"]
    B --> D["12 | 34 | 56 | 78"]
    C --> E["78 | 56 | 34 | 12"]
    classDef value fill:#8957e5,color:#ffffff,stroke:#8957e5
    classDef order fill:#2563eb,color:#ffffff,stroke:#2563eb
    classDef bytes fill:#238636,color:#ffffff,stroke:#238636
    class A value
    class B,C order
    class D,E bytes
```

LSB in this file output indicates little-endian data encoding.

### Understanding dynamic linking

A dynamically linked executable uses shared libraries during execution.

A library contains reusable code and other program resources.

| Linking method | General behavior |
|---|---|
| Static linking | Required library code is incorporated into the executable |
| Dynamic linking | Shared libraries are loaded separately as needed |

### Understanding PIE

PIE stands for Position-Independent Executable.

A PIE executable can be loaded at different suitable virtual memory addresses.

This supports security mechanisms such as Address Space Layout Randomization, abbreviated ASLR.

ASLR randomizes aspects of a process's memory layout to make memory locations less predictable.

PIE does not, by itself, guarantee that an executable is secure.

### Understanding stripped binaries

Compiled programs may contain symbol names and debugging information.

Symbols can identify functions, variables, and other program entities.

A stripped executable has had certain symbol or debugging information removed.

This can reduce file size and make some forms of debugging or analysis less convenient.

A stripped executable is not necessarily malicious.

---

### PE — Windows

PE stands for Portable Executable.

It is commonly used by Windows executable files and dynamic-link libraries.

Examples include:

- `.exe` files.
- `.dll` files.
- Some `.sys` driver files.

**Command**

```bash
file sample.exe
```

**Possible Output**

```text
sample.exe: PE32+ executable (console) x86-64, for MS Windows
```

**Output Breakdown**

| Component | Meaning |
|---|---|
| `PE32+` | 64-bit-capable PE format |
| `executable` | Identified as an executable image |
| `console` | Console subsystem |
| `x86-64` | Target architecture |
| `MS Windows` | Intended operating system |

PE files commonly begin with the DOS header signature:

```text
4D 5A
```

This represents the ASCII characters MZ.

A valid PE image also contains a PE signature at an offset specified by its header.

The MZ signature alone is insufficient to identify a valid PE executable.

---

### Mach-O — macOS

Mach-O stands for Mach Object.

It is the native binary format commonly used by macOS.

**Command**

```bash
file /bin/ls
```

**Possible Output on Apple Silicon**

```text
/bin/ls: Mach-O 64-bit executable arm64
```

**Output Breakdown**

| Component | Meaning |
|---|---|
| `Mach-O` | Native macOS binary format |
| `64-bit` | 64-bit binary format |
| `executable` | Executable file |
| `arm64` | Target architecture |

Some macOS binaries are universal binaries containing multiple architecture slices.

For example, a universal binary may contain both `x86_64` and `arm64` code.

The actual output depends on the installed binary and macOS version.

---

### Shell scripts

A shell script is a text file containing commands interpreted by a shell.

**Example script**

```bash
#!/bin/bash
echo "Hello Linux"
```

**Command**

```bash
file script.sh
```

**Possible Output**

```text
script.sh: Bourne-Again shell script, ASCII text executable
```

| Component | Meaning |
|---|---|
| `Bourne-Again shell script` | Script associated with Bash |
| `ASCII text` | Detected text encoding |
| `executable` | Executable-script classification |

The first line is called a shebang.

```text
#!/bin/bash
```

It identifies the intended interpreter when the script is executed directly.

The classification does not prove that the current user has permission to execute the file.

Inspect permission bits separately:

```bash
ls -l script.sh
```

> [!IMPORTANT]
> Identifying an executable format does not execute the program and does not establish whether the program is safe.

---

## Practical Examples

All example outputs are illustrative. Exact descriptions depend on the operating system, file contents, file utility version, and magic database.

### Example 1 — Identify a plain text file

**Command**

```bash
file notes.txt
```

**Example Output**

```text
notes.txt: ASCII text
```

**Output Breakdown**

| Component | Meaning |
|---|---|
| `notes.txt` | Input filename |
| `ASCII text` | Detected text classification |

The file contains data recognized as ASCII text.

It can normally be inspected using:

```bash
cat notes.txt
```

See [cat — Concatenate and Display Files](cat.md).

---

### Example 2 — Identify a directory

**Command**

```bash
file /etc
```

**Example Output on Linux**

```text
/etc: directory
```

**Output Breakdown**

| Component | Meaning |
|---|---|
| `/etc` | Input path |
| `directory` | Filesystem entry type |

The command identifies the entry as a directory.

It does not recursively identify the files stored inside it.

To inspect its contents:

```bash
ls -lah /etc
```

---

### Example 3 — Identify multiple files

**Command**

```bash
file notes.txt image.png archive.gz
```

**Example Output**

```text
notes.txt:  ASCII text
image.png:  PNG image data, 800 x 600, 8-bit/color RGB, non-interlaced
archive.gz: gzip compressed data
```

**Output Breakdown**

| File | Detected format |
|---|---|
| `notes.txt` | Plain ASCII text |
| `image.png` | PNG image |
| `archive.gz` | GZIP compressed data |

#### Understanding the PNG output

| Component | Meaning |
|---|---|
| `PNG image data` | Portable Network Graphics format |
| `800 x 600` | Width and height in pixels |
| `8-bit/color` | Eight bits per color channel |
| `RGB` | Red, green, and blue color channels |
| `non-interlaced` | Image does not use PNG interlacing |

A pixel is an individual picture element in a digital image.

Interlacing is a technique that allows an image to be reconstructed progressively through multiple passes.

---

### Example 4 — Display only the detected type

**Command**

```bash
file -b notes.txt
```

**Example Output**

```text
ASCII text
```

**Command Breakdown**

| Component | Purpose |
|---|---|
| `file` | Identify file type |
| `-b` | Brief output without the filename |
| `notes.txt` | Input file |

Compare:

```text
Normal output: notes.txt: ASCII text
Brief output:  ASCII text
```

Brief output is useful when passing classifications into other commands or scripts.

---

### Example 5 — Identify MIME type and encoding

**Command**

```bash
file --mime notes.txt
```

**Example Output**

```text
notes.txt: text/plain; charset=us-ascii
```

To display only the MIME type:

```bash
file -b --mime-type notes.txt
```

**Example Output**

```text
text/plain
```

To display only the encoding classification:

```bash
file -b --mime-encoding notes.txt
```

**Example Output**

```text
us-ascii
```

| Option | Information displayed |
|---|---|
| `--mime` | MIME type and encoding |
| `--mime-type` | MIME type only |
| `--mime-encoding` | Encoding classification only |
| `-b` | Omit filename |

---

### Example 6 — Detect a misleading extension

Assume `document.txt` actually contains PNG image data.

**Command**

```bash
file document.txt
```

**Example Output**

```text
document.txt: PNG image data, 800 x 600, 8-bit/color RGB, non-interlaced
```

**Output Breakdown**

| Evidence | Interpretation |
|---|---|
| Filename extension | Suggests plain text |
| Detected format | PNG image |
| Conclusion | Filename and detected contents disagree |

```mermaid
flowchart TD
    A["document.txt"] --> B["Extension suggests text"]
    A --> C["file inspects contents"]
    C --> D["PNG image detected"]
    B --> E["Compare results"]
    D --> E
    E --> F["Extension mismatch"]
    classDef input fill:#8957e5,color:#ffffff,stroke:#8957e5
    classDef process fill:#2563eb,color:#ffffff,stroke:#2563eb
    classDef warning fill:#b42318,color:#ffffff,stroke:#b42318
    class A input
    class B,C,D,E process
    class F warning
```

The mismatch may result from accidental renaming, application behavior, or deliberate concealment.

Additional investigation is necessary to determine the reason.

---

### Example 7 — Identify compressed files

Assume `notes.txt.gz` is a GZIP-compressed text file.

**Command**

```bash
file notes.txt.gz
```

**Possible Output**

```text
notes.txt.gz: gzip compressed data, was "notes.txt"
```

**Output Breakdown**

| Component | Meaning |
|---|---|
| `notes.txt.gz` | Current filename |
| `gzip compressed data` | Detected compression format |
| `was "notes.txt"` | Original filename stored in the GZIP header, when present |

To attempt identification of the compressed contents:

```bash
file -z notes.txt.gz
```

**Possible Output**

```text
notes.txt.gz: ASCII text (gzip compressed data)
```

The outer format is GZIP.

The detected inner content is ASCII text.

### Compression versus archiving

| Concept | Purpose |
|---|---|
| Compression | Reduce the storage size of data |
| Archiving | Combine files and associated metadata into a container |

| Format | General purpose |
|---|---|
| `.gz` | GZIP-compressed data stream |
| `.tar` | TAR archive |
| `.tar.gz` | GZIP-compressed TAR archive |
| `.zip` | Archive format supporting compression |

```mermaid
flowchart LR
    A["Multiple files"] --> B["TAR archive"]
    B --> C["GZIP compression"]
    C --> D["archive.tar.gz"]
    classDef input fill:#8957e5,color:#ffffff,stroke:#8957e5
    classDef process fill:#2563eb,color:#ffffff,stroke:#2563eb
    classDef output fill:#238636,color:#ffffff,stroke:#238636
    class A input
    class B,C process
    class D output
```

> [!WARNING]
> Compressed files from untrusted sources can require substantial processing resources. Inspect suspicious compressed data in an isolated, resource-limited environment.

---

### Example 8 — Inspect symbolic links

Assume `notes-link` is a symbolic link pointing to `notes.txt`.

**Command**

```bash
file -h notes-link
```

**Example Output**

```text
notes-link: symbolic link to notes.txt
```

To inspect the target instead:

```bash
file -L notes-link
```

**Example Output**

```text
notes-link: ASCII text
```

**Command Breakdown**

| Option | Behavior |
|---|---|
| `-h` | Inspect the symbolic link itself |
| `-L` | Follow the link and inspect its target |

```mermaid
flowchart TD
    A["notes-link"] --> B["notes.txt"]
    A --> C["file -h: symbolic link"]
    B --> D["file -L: ASCII text"]
    classDef link fill:#8957e5,color:#ffffff,stroke:#8957e5
    classDef target fill:#2563eb,color:#ffffff,stroke:#2563eb
    classDef result fill:#238636,color:#ffffff,stroke:#238636
    class A link
    class B target
    class C,D result
```

A symbolic link and its target are separate filesystem entries.

If the target does not exist, the link is commonly described as a broken or dangling symbolic link.

See [cd — Logical and Physical Navigation](cd.md#example-9--logical-and-physical-navigation).

---

### Example 9 — Identify an empty file

**Command**

```bash
file empty.txt
```

**Example Output**

```text
empty.txt: empty
```

The file contains zero bytes of data.

Verify its size:

```bash
ls -l empty.txt
```

**Example Output**

```text
-rw-r--r-- 1 user user 0 Dec 22 10:00 empty.txt
```

The `0` in the size field indicates zero bytes.

An empty file can be a legitimate placeholder, an intentionally created marker, or the result of an incomplete operation.

---

### Example 10 — Identify a special device file

**Command**

```bash
file /dev/null
```

**Possible Output on Linux**

```text
/dev/null: character special (1/3)
```

**Output Breakdown**

| Component | Meaning |
|---|---|
| `/dev/null` | Special device path |
| `character special` | Character device classification |
| `1` | Major device number in this Linux example |
| `3` | Minor device number in this Linux example |

A major device number generally identifies a device driver or device category.

A minor device number distinguishes devices or functions associated with that major number.

Data written to `/dev/null` is discarded.

Reading from `/dev/null` returns end-of-file.

See [cat — Understanding /dev/null](cat.md#understanding-devnull).

Device numbers and descriptions can differ across operating systems.

---

### Example 11 — Identify data from standard input

**Command**

```bash
printf 'Hello Linux\n' | file -
```

**Example Output**

```text
/dev/stdin: ASCII text
```

Some implementations may label the input differently.

**Command Breakdown**

| Component | Purpose |
|---|---|
| `printf` | Generate formatted text |
| `\n` | Add a newline |
| `\|` | Connect standard output to standard input |
| `file -` | Identify data received through standard input |

The data does not need to be saved as a regular file before being inspected.

However, identification from a stream can have limitations compared with inspecting a complete regular file.

---

### Example 12 — Identify filenames from a list

Assume `file-list.txt` contains:

```text
notes.txt
image.png
notes.txt.gz
```

**Command**

```bash
file -f file-list.txt
```

**Example Output**

```text
notes.txt:    ASCII text
image.png:    PNG image data
notes.txt.gz: gzip compressed data
```

**Command Breakdown**

| Component | Purpose |
|---|---|
| `file` | Identify file formats |
| `-f` | Read input filenames from a list |
| `file-list.txt` | File containing one input path per line |

This is useful when processing a prepared inventory of files.

The list contains filenames, not the contents of the files being inspected.

---

## Command Combinations

Combining file identification with other utilities helps build efficient analysis workflows.

### Supporting commands

| Command | Purpose |
|---|---|
| `ls` | Inspect filesystem metadata |
| `find` | Search for filesystem entries |
| `grep` | Filter matching text |
| `xxd` | Inspect hexadecimal byte representations |
| `od` | Display byte-level representations |
| `head` | Display the beginning of text input |
| `sha256sum` | Calculate SHA-256 file hashes on GNU/Linux |
| `shasum` | Calculate hashes on macOS and other supported systems |

---

### Combination 1 — Compare metadata and detected format

**Command**

```bash
ls -l image.png && file image.png
```

**Example Output**

```text
-rw-r--r-- 1 user user 24576 Dec 22 10:00 image.png
image.png: PNG image data, 800 x 600, 8-bit/color RGB, non-interlaced
```

**Command Breakdown**

| Component | Purpose |
|---|---|
| `ls -l` | Display permissions, ownership, size, and timestamp |
| `&&` | Continue only if the previous command succeeds |
| `file` | Identify the file format |

**Output Breakdown**

| Evidence | Information |
|---|---|
| `-rw-r--r--` | Regular file with mode 644 |
| `user user` | Owner and associated group |
| `24576` | File size in bytes, equivalent to 24 KiB |
| `Dec 22 10:00` | Modification timestamp |
| `PNG image data` | Detected internal format |

The commands provide complementary information.

`ls` describes filesystem metadata, while `file` describes the detected format.

---

### Combination 2 — Identify files in the current directory

**Command**

```bash
file ./*
```

**Example Output**

```text
./notes.txt: ASCII text
./image.png: PNG image data
./archive.gz: gzip compressed data
./Documents: directory
```

**Command Breakdown**

| Component | Purpose |
|---|---|
| `file` | Identify each supplied entry |
| `./` | Current directory prefix |
| `*` | Shell wildcard matching names |

A wildcard is a pattern used by the shell to match filenames.

The shell expands `./*` into matching paths before executing file.

By default, this pattern normally excludes hidden entries.

It also does not recursively inspect nested directories.

The `./` prefix helps prevent filenames beginning with a hyphen from being interpreted as command options.

---

### Combination 3 — Filter detected text files

**Command**

```bash
file ./* | grep -i "text"
```

**Example Output**

```text
./notes.txt: ASCII text
./config.txt: Unicode text, UTF-8 text
```

**Command Breakdown**

| Component | Purpose |
|---|---|
| `file ./*` | Identify matching entries |
| `\|` | Pass classification output to grep |
| `grep -i` | Perform case-insensitive matching |
| `"text"` | Search pattern |

The command filters output lines containing the string `text`.

> [!NOTE]
> This is a convenient human-readable filter, not a reliable file-type validation mechanism. The matching word may appear in a filename rather than its classification.

---

### Combination 4 — Recursively identify regular files

**Command**

```bash
find . -type f -exec file {} +
```

**Example Output**

```text
./notes.txt: ASCII text
./images/photo.png: PNG image data
./reports/report.pdf: PDF document
```

**Command Breakdown**

| Component | Purpose |
|---|---|
| `find` | Search the filesystem |
| `.` | Start from the current directory |
| `-type f` | Select regular files |
| `-exec` | Execute a command using matching paths |
| `file` | Command to execute |
| `{}` | Placeholder for matched paths |
| `+` | Pass multiple matched paths per invocation when possible |

```mermaid
flowchart LR
    A["Current directory"] --> B["find . -type f"]
    B --> C["Matched regular files"]
    C --> D["file"]
    D --> E["File classifications"]
    classDef input fill:#8957e5,color:#ffffff,stroke:#8957e5
    classDef command fill:#2563eb,color:#ffffff,stroke:#2563eb
    classDef output fill:#238636,color:#ffffff,stroke:#238636
    class A input
    class B,D command
    class E output
```

This recursively identifies regular files, including hidden regular files within accessible directories.

It does not follow symbolic links by default.

See [find — Search the Filesystem](find.md).

---

### Combination 5 — Verify file signatures manually

**Command**

```bash
file image.png && xxd -l 16 image.png
```

**Example Output**

```text
image.png: PNG image data, 800 x 600, 8-bit/color RGB, non-interlaced
00000000: 8950 4e47 0d0a 1a0a 0000 000d 4948 4452  .PNG........IHDR
```

**Output Breakdown**

| Bytes | Meaning |
|---|---|
| `89 50 4E 47 0D 0A 1A 0A` | PNG signature |
| `00 00 00 0D` | Length of the following IHDR chunk data: 13 bytes |
| `49 48 44 52` | ASCII characters IHDR |

A chunk is a structured section within a PNG file.

IHDR is the image header chunk containing essential image properties.

The command displays only the first 16 bytes, not the complete file structure.

---

### Combination 6 — Identify and hash a file

A cryptographic hash function converts input data into a fixed-length digest.

SHA-256 stands for Secure Hash Algorithm 256-bit.

Its output contains 256 bits, commonly represented using 64 hexadecimal characters.

**Command — GNU/Linux**

```bash
file sample.bin && sha256sum sample.bin
```

**Command — macOS**

```bash
file sample.bin && shasum -a 256 sample.bin
```

**Example Output (illustrative)**

```text
sample.bin: data
a1b2c3d4e5f60718293a4b5c6d7e8f90123456789abcdef0123456789abcdef0  sample.bin
```

**Output Breakdown**

| Component | Meaning |
|---|---|
| `data` | Generic file classification |
| 64 hexadecimal characters | Illustrative SHA-256 digest |
| `sample.bin` | Filename associated with the digest |

The displayed digest is an example value, not a calculated hash of a supplied file.

### Why use both commands?

| Command | Question answered |
|---|---|
| `file` | What format does the data appear to use? |
| `sha256sum` | What is the SHA-256 digest of the current data? |

A hash is useful for comparing file contents and recording file integrity.

A matching trusted reference hash provides strong evidence that the compared file contents are identical.

A hash alone does not establish whether a file is safe.

---

### Quick comparison

| Combination | Purpose |
|---|---|
| `ls -l sample.bin && file sample.bin` | Compare metadata and format |
| `file ./*` | Identify visible directory entries |
| `file ./* \| grep -i "text"` | Filter text-related descriptions |
| `find . -type f -exec file {} +` | Recursively classify regular files |
| `file image.png && xxd -l 16 image.png` | Compare classification with header bytes |
| `file sample.bin && sha256sum sample.bin` | Record format and hash |

---

## Real-World Applications

| Scenario | Command | Practical purpose |
|---|---|---|
| Unknown download | `file download.bin` | Identify probable format |
| Image inspection | `file photo.png` | Inspect image format and reported dimensions |
| Text troubleshooting | `file config.txt` | Detect text encoding characteristics |
| Archive inspection | `file archive.tar.gz` | Identify compression format |
| Software development | `file ./program` | Inspect executable architecture and format |
| Web development | `file --mime-type upload.bin` | Obtain detected MIME classification |
| Filesystem inventory | `find . -type f -exec file {} +` | Classify regular files recursively |
| Symbolic link inspection | `file -h link` | Identify a link without following it |
| Integrity documentation | `file sample.bin && sha256sum sample.bin` | Record format and hash |

These examples require appropriate access permissions and existing input files.

---

## Cybersecurity Applications

The following examples are intended for authorized security assessments, CTF environments, digital forensics, and systems you own or have permission to inspect.

### 1. Detect misleading file extensions

**Command**

```bash
file invoice.pdf
```

**Possible Output**

```text
invoice.pdf: PE32+ executable (GUI) x86-64, for MS Windows
```

**Output Breakdown**

| Evidence | Interpretation |
|---|---|
| `.pdf` extension | Filename suggests a PDF document |
| `PE32+` | Detected Windows executable format |
| `GUI` | Graphical user interface subsystem |
| `x86-64` | Target processor architecture |

**Security relevance**

A mismatch between the filename and detected format may indicate a renamed or disguised file.

This is useful during attachment inspection, incident response, and suspicious-download investigations.

Do not execute an unexpected executable merely to determine its behavior.

A format mismatch alone does not prove malicious intent.

---

### 2. Initial static malware analysis

Static analysis examines a program or file without executing the target program.

**Command**

```bash
file suspicious.bin
```

**Possible Output**

```text
suspicious.bin: ELF 64-bit LSB executable, x86-64, dynamically linked, stripped
```

**Information obtained**

| Property | Detected information |
|---|---|
| Format | ELF |
| Architecture | x86-64 |
| ELF class | 64-bit |
| Byte order | Little-endian |
| Linking | Dynamic |
| Symbol information | Stripped |

**Security relevance**

This information helps an analyst choose suitable binary-analysis tools and understand the target platform.

For example, a Linux ELF binary and a Windows PE binary generally require different format-specific analysis.

> [!WARNING]
> Static inspection is not risk-free. File-analysis utilities can contain parser vulnerabilities. Handle genuinely suspicious samples in an isolated analysis environment using updated tools.

---

### 3. Digital forensics and evidence classification

Digital forensics involves identifying, preserving, examining, and interpreting digital evidence.

**Command**

```bash
file evidence.bin
```

**Possible Output**

```text
evidence.bin: SQLite 3.x database
```

SQLite is a database engine that commonly stores structured information in a single database file.

**Security relevance**

File identification helps determine which analysis tools are appropriate for recovered or unknown data.

Forensic workflows should preserve original evidence, document hashes, and perform analysis on verified working copies.

Ordinary file reads may affect access-time metadata depending on filesystem settings.

---

### 4. Web application file-upload assessment

Web applications may accept user-supplied files such as images and documents.

A secure upload mechanism should not rely solely on filename extensions or client-provided MIME types.

**Command**

```bash
file -b --mime-type uploaded-file
```

**Possible Output**

```text
image/png
```

**Security relevance**

Content-based identification can provide one layer of file-upload validation.

However, it should be combined with:

- Server-side file-type allowlists.
- Format-specific parsing and validation.
- File-size and processing limits.
- Safe filename generation.
- Appropriate storage permissions.
- Storage outside executable web locations where practical.
- Additional security scanning when appropriate.

```mermaid
flowchart TD
    A["Uploaded file"] --> B["Size and policy checks"]
    B --> C["Content-based identification"]
    C --> D["Format-specific validation"]
    D --> E["Safe storage"]
    E --> F["Controlled access"]
    classDef input fill:#8957e5,color:#ffffff,stroke:#8957e5
    classDef validation fill:#2563eb,color:#ffffff,stroke:#2563eb
    classDef result fill:#238636,color:#ffffff,stroke:#238636
    class A input
    class B,C,D validation
    class E,F result
```

> [!IMPORTANT]
> The file utility alone is not a complete upload security control. Files can be malformed, contain unexpected embedded data, or satisfy more than one format interpretation.

---

### 5. CTF file identification

CTF challenges sometimes provide files with missing or misleading extensions.

**Command**

```bash
file challenge
```

**Possible Output**

```text
challenge: gzip compressed data
```

**Interpretation**

Although the filename has no extension, its contents are recognized as GZIP data.

A reasonable next step is to inspect the compression format using appropriate tools within the authorized challenge environment.

The `file` command is particularly useful during introductory filesystem and data-format challenges.

---

### 6. Inspect unknown data before displaying it

**Command**

```bash
file unknown.dat
```

**Possible Output**

```text
unknown.dat: data
```

The generic `data` classification means the utility did not produce a more specific description.

It does not establish that the file is encrypted, compressed, corrupted, or malicious.

A limited byte-level inspection may provide additional clues:

```bash
xxd -l 64 unknown.dat
```

This displays at most 64 bytes rather than dumping the complete file into the terminal.

---

### 7. Binary architecture identification

**Command**

```bash
file program
```

**Possible Output**

```text
program: ELF 32-bit LSB executable, Intel 80386, dynamically linked
```

**Output Breakdown**

| Component | Meaning |
|---|---|
| `ELF` | Executable and Linkable Format |
| `32-bit` | 32-bit ELF class |
| `LSB` | Little-endian byte ordering |
| `Intel 80386` | 32-bit x86 architecture |
| `dynamically linked` | Uses shared libraries |

**Security relevance**

Architecture identification helps select compatible debugging, disassembly, and reverse-engineering tools.

A disassembler translates machine instructions into a human-readable assembly representation.

Reverse engineering involves examining a system or program to understand its structure and behavior.

The file command provides initial classification, not a complete reverse-engineering analysis.

---

## Common Errors and Mistakes

### Error 1 — Assuming extensions determine format

```bash
file image.txt
```

**Possible Output**

```text
image.txt: PNG image data
```

The extension suggests text, but the detected format is PNG.

Always distinguish the filename from the internal data format.

---

### Error 2 — File does not exist

```bash
file missing.txt
```

**Possible Output**

```text
missing.txt: cannot open 'missing.txt' (No such file or directory)
```

**Meaning**

The specified file or a required path component does not exist.

Check the current location and available entries:

```bash
pwd
ls -lah
```

---

### Error 3 — Permission denied

```bash
file private.bin
```

**Possible Output**

```text
private.bin: regular file, no read permission
```

The utility may identify filesystem metadata without being able to inspect the file contents.

Inspect permissions:

```bash
ls -l private.bin
```

See [ls — File Permissions](ls.md#understanding-file-permissions).

Do not change access permissions simply to eliminate an identification error.

---

### Error 4 — Confusing generic data with encryption

```bash
file unknown.bin
```

**Possible Output**

```text
unknown.bin: data
```

Possible explanations include:

- An unsupported binary format.
- Random data.
- Encrypted data.
- Compressed data without a recognized signature.
- An incomplete or damaged file.

The output alone does not establish which explanation is correct.

---

### Error 5 — Confusing file type with execution permission

```bash
file script.sh
ls -l script.sh
```

**Possible Output**

```text
script.sh: Bourne-Again shell script, ASCII text executable
-rw-r--r-- 1 user user 40 Dec 22 10:00 script.sh
```

The file utility recognizes the script format.

However, the permission bits do not contain an execute bit.

File format and filesystem execution permission are separate properties.

---

### Error 6 — Assuming identification guarantees safety

```text
document.pdf: PDF document, version 1.7
```

This identifies the probable document format.

It does not prove that the document contains no harmful content, malformed structures, or embedded objects.

The same principle applies to images, archives, scripts, and executables.

---

### Error 7 — Assuming file always reports failures through stderr

Some file implementations report identification or access failures as part of their normal output.

For example:

```text
missing.txt: cannot open 'missing.txt' (No such file or directory)
```

Therefore, redirecting only stderr may not capture every failed identification.

Automation should account for both output behavior and exit status.

Consult the local manual before relying on file as a validation mechanism.

---

### Other common mistakes

| Mistake | Correct understanding |
|---|---|
| Trusting filename extensions | Inspect actual data characteristics |
| Treating magic bytes as complete validation | Examine the full format when necessary |
| Assuming data means encrypted | It means no more specific classification was reported |
| Confusing ASCII and Unicode | ASCII is a character encoding; Unicode defines characters and code points |
| Assuming MIME types prove safety | MIME describes a media category |
| Confusing executable format and permission | Inspect both file format and permission bits |
| Assuming stripped binaries are malicious | Stripping is common in legitimate software |
| Running unknown executables to identify them | Use appropriate static inspection first |
| Assuming file recursively scans directories | Use find for recursive enumeration |

---

## Linux and macOS Compatibility

The file utility is available on many Linux distributions and macOS.

Both commonly use implementations based on the file/libmagic project, but installed versions and options can differ.

| Operation | GNU/Linux | macOS |
|---|---|---|
| Basic identification | `file sample` | `file sample` |
| Brief output | `file -b sample` | `file -b sample` |
| MIME information | `file --mime sample` | `file --mime sample` |
| MIME type only | `file --mime-type sample` | `file --mime-type sample` |
| Encoding only | `file --mime-encoding sample` | `file --mime-encoding sample` |
| Follow symbolic links | `file -L link` | `file -L link` |
| Inspect symbolic link | `file -h link` | `file -h link` |
| Inspect compressed data | `file -z sample.gz` | `file -z sample.gz` |
| SHA-256 hashing | `sha256sum sample` | `shasum -a 256 sample` |
| Common native executable | ELF | Mach-O |

### Check your installed version

```bash
file --version
```

### Read local documentation

```bash
man file
```

> [!NOTE]
> Linux distributions may ship different versions or implementations of file. Always verify options using the documentation for your actual environment.

---

## Hands-on Practice

### Lab — Create a dedicated file-identification workspace

Create a unique practice directory inside your home directory.

```bash
lab_dir=$(mktemp -d "$HOME/linux-file-lab.XXXXXX")
cd "$lab_dir" && pwd
```

| Component | Meaning |
|---|---|
| `mktemp -d` | Create a unique temporary directory |
| `XXXXXX` | Template replaced with unique characters |
| `$(...)` | Capture command output |
| `lab_dir` | Store the generated directory path |
| `cd "$lab_dir"` | Enter the practice directory |
| `pwd` | Verify the current location |

If directory creation or navigation fails, stop and resolve the error before continuing.

---

### Task 1 — Create an ASCII text file

```bash
printf 'Learning Linux\nFile identification\n' > notes.txt
```

Inspect it:

```bash
file notes.txt
```

**Expected Output**

```text
notes.txt: ASCII text
```

---

### Task 2 — Create a UTF-8 text file

```bash
printf 'Caf\303\251\n' > unicode.txt
```

The octal escape sequences represent the UTF-8 bytes for the character é.

Octal is a base-8 numbering system.

| Octal | Hexadecimal |
|---|---|
| `303` | `C3` |
| `251` | `A9` |

Inspect the file:

```bash
file unicode.txt
xxd unicode.txt
```

**Expected Classification**

```text
unicode.txt: Unicode text, UTF-8 text
```

**Expected Byte Representation**

```text
00000000: 4361 66c3 a90a  Caf...
```

---

### Task 3 — Create a file with a misleading extension

```bash
cp notes.txt fake-image.png
```

Inspect both files:

```bash
file notes.txt fake-image.png
```

**Expected Output**

```text
notes.txt:      ASCII text
fake-image.png: ASCII text
```

**Command Breakdown**

| Component | Meaning |
|---|---|
| `cp` | Copy a file |
| `notes.txt` | Source file |
| `fake-image.png` | Destination filename |

The destination has a PNG extension but contains the same text data as the source.

---

### Task 4 — Create an empty file

```bash
touch empty.txt
file empty.txt
```

**Expected Output**

```text
empty.txt: empty
```

The touch command creates an empty file when the specified file does not already exist.

For existing files, touch normally updates timestamps instead.

---

### Task 5 — Create compressed data

```bash
gzip -c notes.txt > notes.txt.gz
```

**Command Breakdown**

| Component | Purpose |
|---|---|
| `gzip` | Compress data using GZIP |
| `-c` | Write compressed data to standard output |
| `notes.txt` | Input file |
| `>` | Redirect compressed output |
| `notes.txt.gz` | Destination file |

Inspect both layers:

```bash
file notes.txt.gz
file -z notes.txt.gz
```

**Expected Classifications**

```text
notes.txt.gz: gzip compressed data
notes.txt.gz: ASCII text (gzip compressed data)
```

The original notes.txt remains unchanged.

---

### Task 6 — Create a symbolic link

```bash
ln -s notes.txt notes-link
```

| Component | Meaning |
|---|---|
| `ln` | Create a link |
| `-s` | Create a symbolic link |
| `notes.txt` | Target path |
| `notes-link` | Link name |

Inspect the link and target:

```bash
file -h notes-link
file -L notes-link
```

**Expected Output**

```text
notes-link: symbolic link to notes.txt
notes-link: ASCII text
```

---

### Task 7 — Create a shell script

```bash
cat > script.sh <<'SCRIPT'
#!/bin/bash
echo "Hello Linux"
SCRIPT
```

Inspect the script without executing it:

```bash
file script.sh
ls -l script.sh
cat -n script.sh
```

Compare:

- Detected script format.
- Filesystem permissions.
- Actual source code.

---

### Task 8 — Inspect a known system executable

```bash
file -L /bin/ls
```

On Linux, the output commonly identifies an ELF binary.

On macOS, the output commonly identifies a Mach-O binary or universal binary.

Identify the following information where available:

- Executable format.
- Architecture.
- 32-bit or 64-bit classification.
- Linking information.
- Symbol information.

---

### Task 9 — Compare hashes of identical files

**GNU/Linux**

```bash
sha256sum notes.txt fake-image.png
```

**macOS**

```bash
shasum -a 256 notes.txt fake-image.png
```

Both files should produce the same SHA-256 digest because their contents are identical.

Their different filenames do not affect the calculated content hash.

---

### Task 10 — Classify the entire lab

```bash
find . -type f -exec file {} +
```

This identifies regular files within the practice workspace.

The symbolic link is excluded because `-type f` selects regular files rather than symbolic links.

### Practice checklist

- [ ] Identify an ASCII text file.
- [ ] Identify UTF-8 encoded text.
- [ ] Inspect bytes using xxd.
- [ ] Explain hexadecimal byte representations.
- [ ] Detect a misleading file extension.
- [ ] Identify an empty file.
- [ ] Identify GZIP-compressed data.
- [ ] Compare outer and inner compressed formats.
- [ ] Inspect a symbolic link and its target.
- [ ] Identify a shell script without executing it.
- [ ] Identify the native executable format of your operating system.
- [ ] Compare SHA-256 hashes of identical file contents.
- [ ] Recursively classify regular files.
- [ ] Explain why file identification does not guarantee safety.

### Expected learning outcomes

After completing this lab, you should understand the difference between filenames and internal file formats, recognize common signatures, interpret encoding and executable classifications, and perform basic file identification using multiple supporting commands.

---

## Quick Reference

```bash
file sample                       # Identify file type
file file1 file2                  # Identify multiple files
file -b sample                    # Brief output
file --mime sample                # MIME type and encoding
file --mime-type sample           # MIME type only
file --mime-encoding sample       # Encoding classification only
file -L link                      # Follow symbolic link
file -h link                      # Inspect symbolic link itself
file -z archive.gz                # Inspect compressed contents
file -k sample                    # Continue searching for magic matches
file -f file-list.txt             # Read filenames from a list
file ./*                          # Identify visible directory entries
file -L /bin/ls                   # Identify a system executable
file sample && xxd -l 16 sample   # Identify and inspect header bytes
find . -type f -exec file {} +    # Recursively classify regular files
file sample && sha256sum sample   # Identify and hash on GNU/Linux
file sample && shasum -a 256 sample # Identify and hash on macOS
file --version                    # Display version information
man file                          # Read local documentation
```

## Key Takeaways

- File extensions do not establish actual file formats.
- The file utility examines metadata and data characteristics.
- Magic bytes provide recognizable format-identification patterns.
- File signatures alone do not guarantee format validity.
- ASCII and UTF-8 describe character encodings.
- Unicode defines characters and code points.
- MIME types describe media categories.
- ELF, PE, and Mach-O are important executable formats.
- File format and execution permissions are separate properties.
- Symbolic links and their targets can have different classifications.
- Compression and archiving are different concepts.
- Generic data output does not prove encryption.
- Cryptographic hashes help compare file contents.
- File identification is an initial analysis step, not proof of safety.

---

## Related Commands

| Command | Purpose |
|---|---|
| [ls](ls.md) | Inspect filesystem metadata and permissions |
| [cd](cd.md) | Navigate directories |
| [cat](cat.md) | Read and concatenate text files |
| [du](du.md) | Analyze disk usage |
| [find](find.md) | Search and enumerate filesystem entries |
| `xxd` | Inspect hexadecimal byte representations |
| `od` | Display byte-level representations |
| `stat` | Inspect filesystem metadata |
| `readlink` | Display symbolic link targets |
| `strings` | Extract printable character sequences |
| `readelf` | Inspect ELF structures |
| `objdump` | Inspect object files and disassemble supported binaries |
| `sha256sum` | Calculate SHA-256 hashes |
| `shasum` | Calculate cryptographic hashes |
| `gzip` | Compress and decompress GZIP data |
| `tar` | Create and inspect TAR archives |

## References

- [File/libmagic project](https://www.darwinsys.com/file/)
- [Linux manual — file(1)](https://man7.org/linux/man-pages/man1/file.1.html)
- [Linux manual — magic(5)](https://man7.org/linux/man-pages/man5/magic.5.html)
- [Linux manual — elf(5)](https://man7.org/linux/man-pages/man5/elf.5.html)
- [Microsoft — PE Format](https://learn.microsoft.com/en-us/windows/win32/debug/pe-format)
- [Unicode Standard](https://www.unicode.org/standard/standard.html)
- [IANA — Media Types](https://www.iana.org/assignments/media-types/media-types.xhtml)
- [W3C — PNG Specification](https://www.w3.org/TR/png-3/)
- [OWASP — File Upload Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html)
- Local documentation: `man file`
- Local documentation: `man magic`

---

[Back to Linux Basics](README.md)

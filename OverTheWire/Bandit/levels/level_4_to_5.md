
# Bandit Level 4 → Level 5

## Overview

| Item | Details |
|---|---|
| Platform | OverTheWire Bandit |
| Level | 4 → 5 |
| Category | Linux File Operations |
| Difficulty | Beginner |
| Main Commands | `ls`, `cd`, `find`, `file`, `cat` |
| Environment | Kali Linux / SSH |

## Level Goal

The password for the next level is stored in the only human-readable file inside the `inhere` directory.

The directory contains multiple files, but most of them contain data that is not recognized as ordinary text. The objective is to identify the readable file and display its contents.

## 1. Exploring the Directory

After connecting to Bandit 4, I listed the contents of the home directory:

```bash
ls -la
```

The output showed a directory named `inhere`.

I entered it:

```bash
cd inhere
```

Then I listed all its contents, including hidden entries:

```bash
ls -la
```

The directory contained ten files:

```text
-file00
-file01
-file02
-file03
-file04
-file05
-file06
-file07
-file08
-file09
```

All ten files had the same size of 33 bytes. However, their contents were not necessarily the same type.

## 2. Understanding the `find` Command

The `find` command searches for files and directories within a specified location.

Its general syntax is:

```bash
find [path] [expression]
```

I initially tried to search for a file named `human-readable`:

```bash
find "./human-readable"
```

This failed because `find` interpreted the argument as a literal path. There was no file with that name.

I also tried:

```bash
find inhere -type f
```

This failed because I was already inside the `inhere` directory. There was no nested directory named `inhere`.

The correct command was:

```bash
find -type f
```

This searched the current directory and returned all regular files.

### Understanding the command

| Component | Explanation |
|---|---|
| `find` | Starts a search |
| No path specified | Uses the current directory |
| `-type` | Filters results by file type |
| `f` | Selects regular files |

The output listed all ten files.

**Important:** `find` helps locate files, but it does not determine whether their contents are human-readable.

## 3. Identifying the Human-Readable File

To identify the content type of each file, I used:

```bash
file ./*
```

### Understanding the command

| Component | Explanation |
|---|---|
| `file` | Identifies the type of a file |
| `./` | Refers to the current directory |
| `*` | Matches all entries in the directory |

The `./` prefix is particularly useful because the filenames begin with a hyphen (`-`). It prevents them from being interpreted as command-line options.

### Results

```text
./-file00: data
./-file01: data
./-file02: data
./-file03: data
./-file04: data
./-file05: data
./-file06: data
./-file07: ASCII text
./-file08: data
./-file09: data
```

The result identified `-file07` as the only ASCII text file.

- `ASCII text`: The file contains ordinary readable text.
- `data`: The `file` command could not identify the content as a recognized text format.

This allowed me to identify the correct file without opening all ten files individually.

## 4. Retrieving the Password

Once the readable file was identified, I displayed its contents:

```bash
cat ./-file07
```

### Understanding the command

- `cat` displays the contents of a file.
- `./-file07` specifies the file using its relative path.
- The `./` prefix prevents the filename's leading hyphen from being interpreted as an option.

The command successfully displayed the password required to access Bandit Level 5.

## 5. Evidence

![Bandit Level 4 to Level 5 - Human-readable file discovery](../screenshots/level_4_to_5_01-human-readable-file.png)

*The screenshot shows the file-type identification and the successful retrieval command. The password is redacted for publication.*

## 6. Key Takeaways

- `ls -la` displays directory contents, including hidden entries.
- `cd` changes the current working directory.
- `find -type f` searches for regular files in the current directory.
- `file` identifies the content type of files.
- `ASCII text` indicates readable text.
- `./` helps reference filenames beginning with a hyphen.
- `cat` displays the contents of a file.
- Identifying file types is more efficient than opening every file individually.

## 7. Solution

**File containing the password:** `-file07`

**Command used to retrieve it:**

```bash
cat ./-file07
```

The password is intentionally not included in this public write-up.

## 8. Connecting to the Next Level

After obtaining the password, connect to Bandit Level 5:

```bash
ssh bandit5@bandit.labs.overthewire.org -p 2220
```

Enter the password obtained from Level 4 when prompted.

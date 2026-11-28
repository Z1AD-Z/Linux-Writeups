
# Bandit Level 9 → Level 10

## Overview

| Field | Details |
|---|---|
| Platform | OverTheWire |
| Wargame | Bandit |
| Level | 9 → 10 |
| Category | Linux / File Analysis |
| Main Commands | `strings`, `grep` |
| Difficulty | Beginner |

## Objective

The password for the next level is stored in `data.txt`.

The file contains only a few human-readable strings, and the password is preceded by several `=` characters.

The objective is to extract readable text from the file and identify the string containing the password.

## Understanding the Concepts

### 1. The `strings` command

The `strings` command extracts sequences of printable characters from a file.

It is particularly useful when analyzing binary files that contain readable text mixed with non-text data.

**Syntax:**

```bash
strings filename
```

In this challenge:

```bash
strings data.txt
```

This displays the human-readable strings found inside `data.txt`.

### 2. The `grep` command

The `grep` command searches text for lines matching a specified pattern.

**Syntax:**

```bash
grep "pattern" filename
```

In this challenge, we use:

```bash
grep "==="
```

This filters the output and displays only lines containing three consecutive equal signs.

### 3. The Pipe Operator (`|`)

The pipe operator sends the standard output of one command to the standard input of another command.

It allows us to combine commands into a single operation.

In this challenge:

```bash
strings data.txt | grep "==="
```

- `strings data.txt` extracts readable strings.
- `|` passes the extracted text to the next command.
- `grep "==="` filters the output to show matching lines.

## Investigation and Analysis

First, I inspected the contents of the home directory:

```bash
ls -la
```

The listing showed that `data.txt` was present in the home directory.

Next, I extracted the readable strings and filtered the results:

```bash
strings data.txt | grep "==="
```

The output contained several matching lines. By examining them, I identified the line containing the password, which was preceded by several equal signs.

## Evidence

![Readable strings extracted and filtered using strings and grep](../screenshots/level_9_to_10_01-extracting-readable-strings.png)

## Key Takeaways

- `strings` extracts readable character sequences from binary or mixed-content files.
- `grep` filters text according to a specified pattern.
- The pipe operator (`|`) connects commands and enables efficient command-line workflows.
- Combining Linux commands can simplify file analysis and help locate specific information.

## Solution

The following command successfully identifies the password:

```bash
strings data.txt | grep "==="
```

The password is found in the matching line following the sequence of equal signs.

## Connecting to the Next Level

Use the password obtained from this level to connect to Bandit Level 10:

```bash
ssh bandit10@bandit.labs.overthewire.org -p 2220
```


# Bandit Level 7 → Level 8

## Overview

| Item | Details |
|---|---|
| Platform | OverTheWire Bandit |
| Level | 7 → 8 |
| Category | Linux Text Searching |
| Difficulty | Beginner |
| Main Commands | `ls`, `grep` |
| Environment | Kali Linux / SSH |

## Level Goal

The password for the next level is stored in the file `data.txt`, next to the word `millionth`.

The objective is to search the file for a specific keyword and retrieve the corresponding line without manually reading the entire file.

## 1. Exploring the Home Directory

After connecting to Bandit 7, I inspected the home directory:

```bash
ls -la
```

The output showed a file named `data.txt`.

```text
-rw-r----- 1 bandit8 bandit7 4184396 Oct 25 13:37 data.txt
```

The file was approximately 4 MB in size, making manual inspection inefficient.

Instead of displaying the entire file with `cat`, I used `grep` to search for the specific keyword provided in the challenge.

## 2. Understanding the `grep` Command

`grep` is a Linux command-line utility used to search for patterns in files and display matching lines.

Its general syntax is:

```bash
grep "pattern" filename
```

### Understanding the command

| Component | Explanation |
|---|---|
| `grep` | Searches for matching text |
| `"millionth"` | The keyword being searched for |
| `data.txt` | The file being searched |

In this challenge, the keyword `millionth` was provided directly in the level objective.

## 3. Searching for the Keyword

I executed:

```bash
grep "millionth" data.txt
```

### Result

```text
millionth       [PASSWORD]
```

The command returned the line containing the keyword `millionth`, followed by the password for the next level.

This allowed me to retrieve the required information directly without displaying the entire contents of `data.txt`.

## 4. Evidence

![Bandit Level 7 to Level 8 - Grep keyword search](../screenshots/level_7_to_8_01-grep-keyword-search.png)

*The screenshot shows the directory listing and the successful keyword search. The password is redacted for publication.*

## 5. Key Takeaways

- `ls -la` displays files and their metadata.
- `grep` searches for specific text patterns inside files.
- `grep "pattern" filename` displays lines matching the specified pattern.
- Searching with `grep` is more efficient than manually reading large files.
- A command can retrieve specific information without displaying the entire file.

## 6. Solution

**Target file:** `data.txt`

**Search keyword:** `millionth`

**Command used to retrieve the password:**

```bash
grep "millionth" data.txt
```

The password is intentionally not included in this public write-up.

## 7. Connecting to the Next Level

After obtaining the password, connect to Bandit Level 8:

```bash
ssh bandit8@bandit.labs.overthewire.org -p 2220
```

Enter the password obtained from Level 7 when prompted.

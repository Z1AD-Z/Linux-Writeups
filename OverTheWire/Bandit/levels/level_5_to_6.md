
# Bandit Level 5 → Level 6

## Overview

| Item | Details |
|---|---|
| Platform | OverTheWire Bandit |
| Level | 5 → 6 |
| Category | Linux File Search and Permissions |
| Difficulty | Beginner |
| Main Commands | `ls`, `cd`, `find`, `file`, `cat` |
| Environment | Kali Linux / SSH |

## Level Goal

The password for the next level is stored somewhere under the `inhere` directory.

The target file must satisfy all three conditions:

- Human-readable.
- Exactly 1033 bytes in size.
- Not executable.

The objective is to use the `find` command with multiple conditions to identify the correct file.

## 1. Exploring the Directory

After connecting to Bandit 5, I inspected the home directory:

```bash
ls -ls
ls -la
```

The output showed an `inhere` directory.

I entered it:

```bash
cd inhere
```

Then I listed its contents:

```bash
ls -la
```

The directory contained 20 subdirectories, named from `maybehere00` to `maybehere19`.

Each directory could contain multiple files, so manually inspecting every file would be inefficient.

## 2. Understanding the `find` Command

The `find` command allows us to search for files based on specific conditions.

Its general syntax is:

```bash
find [path] [conditions] [action]
```

For this challenge, I needed to combine several conditions:

| Condition | Meaning |
|---|---|
| `.` | Start searching from the current directory |
| `-type f` | Select regular files only |
| `-size 1033c` | Select files exactly 1033 bytes in size |
| `! -executable` | Exclude files that are executable |
| `-exec file {} +` | Execute the `file` command on the matching files |

### Understanding the size condition

The command uses:

```bash
-size 1033c
```

The `c` suffix specifies bytes.

Without the suffix, `find` interprets size using 512-byte blocks by default. Using `c` ensures that the condition refers to the exact byte size.

### Understanding the executable condition

```bash
! -executable
```

- `-executable` matches files that are executable by the current user.
- `!` negates the condition.

Therefore, `! -executable` selects files that are not executable by the current user.

### Understanding `-exec`

```bash
-exec file {} +
```

- `-exec` runs another command on the files found.
- `file` identifies each file's content type.
- `{}` represents the matching file paths.
- `+` passes multiple matching paths to the command efficiently.

This allows `file` to check the content type of the files matching the previous conditions.

## 3. Finding the Target File

I combined the conditions into one command:

```bash
find . -type f -size 1033c ! -executable -exec file {} +
```

The result was:

```text
./maybehere07/.file2: ASCII text, with very long lines (1000)
```

This identified the matching file:

```text
./maybehere07/.file2
```

The `ASCII text` result confirmed that the file contained human-readable text.

The file also matched the required size and non-executable conditions.

## 4. Retrieving the Password

After identifying the target file, I displayed its contents:

```bash
cat ./maybehere07/.file2
```

The command successfully displayed the password required for Bandit Level 6.

## 5. Evidence

![Bandit Level 5 to Level 6 - Find file by properties](../screenshots/level_5_to_6_01-find-file-by-properties.png)

*The screenshot shows the directory exploration, the combined `find` command, the identified ASCII text file, and the successful password retrieval command. The password is redacted for publication.*

## 6. Key Takeaways

- `find` can search recursively through directories.
- `-type f` selects regular files.
- `-size 1033c` searches for files exactly 1033 bytes in size.
- `!` negates a condition.
- `-executable` checks whether a file is executable by the current user.
- `-exec` allows another command to be executed on matching files.
- `{}` represents the matching file paths.
- `+` allows multiple matching paths to be passed to the command efficiently.
- `file` identifies the content type of a file.
- Combining search conditions makes file discovery much more efficient.

## 7. Solution

**Target file:**

```text
./maybehere07/.file2
```

**Command used to identify the file:**

```bash
find . -type f -size 1033c ! -executable -exec file {} +
```

**Command used to retrieve the password:**

```bash
cat ./maybehere07/.file2
```

The password is intentionally not included in this public write-up.

## 8. Connecting to the Next Level

After obtaining the password, connect to Bandit Level 6:

```bash
ssh bandit6@bandit.labs.overthewire.org -p 2220
```

Enter the password obtained from Level 5 when prompted.

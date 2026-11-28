
# Bandit Level 6 → Level 7

## Overview

| Item | Details |
|---|---|
| Platform | OverTheWire Bandit |
| Level | 6 → 7 |
| Category | Linux File Search and Permissions |
| Difficulty | Beginner |
| Main Commands | `ls`, `find`, `cat` |
| Environment | Kali Linux / SSH |

## Level Goal

The password for the next level is stored somewhere on the server.

The target file must satisfy all three conditions:

- Owned by user `bandit7`.
- Owned by group `bandit6`.
- Exactly 33 bytes in size.

The objective is to search the filesystem and identify the file matching these properties.

## 1. Inspecting the Home Directory

After connecting to Bandit 6, I inspected the home directory:

```bash
ls -la
```

The directory contained only standard shell configuration files and no obvious password file.

Since the objective specified that the password was stored somewhere on the server, searching only the home directory would not be sufficient.

I therefore needed to search the filesystem starting from its root directory.

## 2. Understanding the `find` Command

The `find` command allows searching for files and directories using different conditions.

Its general syntax is:

```bash
find [path] [conditions] [action]
```

For this challenge, I needed to combine conditions related to ownership, group membership, and file size.

### Conditions used

| Option | Explanation |
|---|---|
| `/` | Starts searching from the filesystem root |
| `-user bandit7` | Selects files owned by user `bandit7` |
| `-group bandit6` | Selects files belonging to group `bandit6` |
| `-size 33c` | Selects files exactly 33 bytes in size |
| `2>/dev/null` | Redirects standard error to `/dev/null` |

### Understanding file size

```bash
-size 33c
```

The `c` suffix specifies bytes.

Without this suffix, `find` interprets file sizes using 512-byte units by default.

### Understanding error redirection

```bash
2>/dev/null
```

- `2` represents standard error (stderr).
- `>` redirects the output.
- `/dev/null` discards anything sent to it.

Searching from `/` can produce many permission-denied messages. Redirecting standard error keeps the output focused on matching results.

## 3. Searching the Filesystem

I combined the conditions into one command:

```bash
find / -user bandit7 -group bandit6 -size 33c 2>/dev/null
```

### Result

```text
/var/lib/dpkg/info/bandit7.password
```

The command identified the file matching the specified ownership, group, and size conditions.

**Target file:**

```text
/var/lib/dpkg/info/bandit7.password
```

## 4. Retrieving the Password

After identifying the file, I used `cat` to display its contents:

```bash
cat /var/lib/dpkg/info/bandit7.password
```

The command successfully displayed the password required to access Bandit Level 7.

## 5. Evidence

![Bandit Level 6 to Level 7 - Find by owner, group and size](../screenshots/level_6_to_7_01-find-by-owner-group-size.png)

*The screenshot shows the filesystem search, the matching password file, and the successful retrieval command. The password is redacted for publication.*

## 6. Key Takeaways

- `find /` searches from the root of the filesystem.
- `-user` filters files by owner.
- `-group` filters files by group ownership.
- `-size 33c` searches for files exactly 33 bytes in size.
- Multiple conditions can be combined in one `find` command.
- `2>/dev/null` hides error messages by redirecting standard error.
- `cat` displays the contents of a file.

## 7. Solution

**Target file:**

```text
/var/lib/dpkg/info/bandit7.password
```

**Command used to locate the file:**

```bash
find / -user bandit7 -group bandit6 -size 33c 2>/dev/null
```

**Command used to retrieve the password:**

```bash
cat /var/lib/dpkg/info/bandit7.password
```

The password is intentionally not included in this public write-up.

## 8. Connecting to the Next Level

After obtaining the password, connect to Bandit Level 7:

```bash
ssh bandit7@bandit.labs.overthewire.org -p 2220
```

Enter the password obtained from Level 6 when prompted.

# Bandit Level 3 → Level 4

## Overview

| Information | Details |
|---|---|
| Platform | OverTheWire |
| Wargame | Bandit |
| Challenge | Level 3 → Level 4 |
| Starting User | `bandit3` |
| Target User | `bandit4` |
| Difficulty | Beginner |
| Status | Completed |

## 1. Objective

The password for the next level is stored in a hidden file inside the `inhere` directory.

The objective is to navigate into this directory, identify the hidden file, and read its contents to retrieve the password required to access the `bandit4` account.

## 2. Understanding Hidden Files in Linux

In Linux, files and directories whose names begin with a dot (`.`) are considered hidden.

For example:

```text
.hidden
.config
.bashrc
```

These files are not displayed by the standard `ls` command.

### 2.1. Listing Normal Files

I initially used:

```bash
ls
```

This command lists visible files and directories in the current directory.

However, hidden files are excluded from the default output.

### 2.2. Listing Hidden Files

To display hidden files, I used:

```bash
ls -la
```

Explanation:

| Option | Meaning |
|---|---|
| `-l` | Displays files in long format with detailed information. |
| `-a` | Displays all entries, including hidden files. |

The output revealed the `inhere` directory.

## 3. Navigating into the Target Directory

After identifying the directory, I used:

```bash
cd inhere
```

The `cd` command changes the current working directory.

I then inspected its contents:

```bash
ls -la
```

**Output:**

```text
total 12
drwxr-xr-x 2 root    root    4096 Oct 25 13:37 .
drwxr-xr-x 3 root    root    4096 Oct 25 13:37 ..
-rw-r----- 1 bandit4 bandit3   33 Oct 25 13:37 ...Hiding-From-You
```

The output revealed a hidden file named:

```text
...Hiding-From-You
```

Notice that the filename starts with three dots.

## 4. Investigating the Filename

At first, I attempted to read the file using different commands, but they failed.

For example:

```bash
cat "Hiding-From-You"
```

This failed because the filename was incomplete.

The actual filename was:

```text
...Hiding-From-You
```

It is important to remember that Linux filenames are case-sensitive and must match exactly.

### 4.1. Understanding the Three Leading Dots

A filename beginning with a dot is hidden by default.

However, the three dots in this filename are simply part of its name.

They do not represent a special command or directory reference.

The distinction is:

| Expression | Meaning |
|---|---|
| `.` | Current directory |
| `..` | Parent directory |
| `...Hiding-From-You` | A filename beginning with three literal dots |

### 4.2. Why Does `./` Work?

The `./` prefix identifies a file located in the current directory.

For example:

```bash
cat ./filename
```

This tells `cat` to read `filename` from the current directory.

In this challenge:

```bash
cat ./...Hiding-From-You
```

The path is interpreted as:

- `.`: Current directory.
- `/`: Path separator.
- `...Hiding-From-You`: Actual filename.

The `./` prefix is useful because it explicitly identifies the argument as a file path.

### 4.3. Why Were Double Quotes Unnecessary?

Unlike the previous challenge, this filename does not contain spaces.

Therefore, double quotes are not necessary.

Both commands are valid:

```bash
cat ./...Hiding-From-You
```

```bash
cat "./...Hiding-From-You"
```

The first command is sufficient.

## 5. Command History and Troubleshooting

During the investigation, I attempted several commands using incomplete filenames.

Examples:

```bash
cat "Hiding-From-You"
cat -- "Hiding-From-You"
cat "./Hidding-From-You"
```

These attempts failed because the filename did not exactly match the one displayed by `ls -la`.

The main troubleshooting lesson was to carefully inspect the filename before attempting to access it.

## 6. Evidence

The following screenshot documents the hidden-file discovery and successful password retrieval.

![Bandit Level 3 to Level 4 - Hidden File Discovery](../screenshots/level_3_to_4_01-hidden-file-discovery.png)

> Security note: The password must be redacted before publishing this screenshot to GitHub.

## 7. Key Takeaways

- Linux files and directories beginning with a dot are hidden by default.
- `ls` displays visible entries.
- `ls -la` displays all entries, including hidden files, with detailed information.
- `cd` changes the current working directory.
- Linux filenames are case-sensitive.
- A filename can contain multiple leading dots.
- `./` explicitly identifies a file in the current directory.
- Double quotes are useful when filenames contain spaces.
- Tab Autocompletion can help prevent filename typing errors.

## 8. Solution

After navigating into the `inhere` directory and identifying the exact hidden filename using `ls -la`, I used the following command:

```bash
cat "...Hiding-From-You"
```

The command successfully displayed the contents of the hidden file and revealed the password required to access the next level.

### Why Does This Command Work?

- `cat` displays the contents of a file.
- Double quotes preserve the complete filename as a single argument.
- `...Hiding-From-You` is the exact filename identified using `ls -la`.
- The filename begins with dots, not hyphens, so it is not interpreted as a command option.

The `./` prefix is another valid way to specify the file's location, but it was not necessary in this particular solution.

The password is intentionally omitted from this public writeup.

### Connect to the Next Level

Use the retrieved password to connect to the `bandit4` account:

```bash
ssh bandit4@bandit.labs.overthewire.org -p 2220
```

---

**Challenge Status:** Completed

**Author:** Z1AD-Z
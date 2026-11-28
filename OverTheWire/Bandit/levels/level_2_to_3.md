# Bandit Level 2 → Level 3

## Overview

| Information | Details |
|---|---|
| Platform | OverTheWire |
| Wargame | Bandit |
| Challenge | Level 2 → Level 3 |
| Starting User | `bandit2` |
| Target User | `bandit3` |
| Difficulty | Beginner |
| Status | Completed |

## 1. Objective

The password for the next level is stored in a file named:

```text
--spaces in this filename--
```

The file is located in the home directory of the `bandit2` user.

The objective is to access this file, display its contents, and retrieve the password required to connect to the `bandit3` account.

This challenge introduces two important Linux concepts:

- Handling filenames that contain spaces.
- Accessing files whose names begin with hyphens.

## 2. Understanding the Challenge

The target filename creates two potential problems:

```text
--spaces in this filename--
```

First, the filename contains multiple spaces.

Second, it begins with two hyphens (`--`).

To understand how to access it correctly, we need to understand how the shell and Linux commands process filenames.

### 2.1. Why do spaces create a problem?

When we execute a command in the Linux terminal, the shell separates arguments using whitespace.

For example, consider this command:

```bash
cat my file.txt
```

The shell interprets it as multiple arguments:

```text
Argument 1: my
Argument 2: file.txt
```

Consequently, `cat` attempts to read two separate files instead of one file named `my file.txt`.

This behavior is called **word splitting**.

To prevent this problem, we can surround the filename with double quotes (`"`).

For example:

```bash
cat "my file.txt"
```

The shell now treats everything inside the double quotes as a single argument.

The quotation marks are removed by the shell before the command receives the argument.

Therefore, `cat` receives one complete filename:

```text
my file.txt
```

### 2.2. Why does the filename begin with `--`?

In Linux command-line utilities, a hyphen (`-`) at the beginning of an argument is commonly used to introduce command options or flags.

For example:

```bash
ls -l
```

Here, `-l` is an option that tells `ls` to display detailed information.

Our target filename begins with:

```text
--
```

If we execute:

```bash
cat "--spaces in this filename--"
```

the shell correctly preserves the entire filename as one argument.

However, after removing the quotation marks, the argument still begins with `--`.

The `cat` command may therefore interpret it as a command-line option instead of a filename.

### 2.3. Understanding the `./` prefix

To avoid this ambiguity, we can prefix the filename with:

```text
./
```

In Linux:

- `.` represents the current directory.
- `/` separates a directory from the filename.
- `./` means the current directory.

For example:

```bash
./example.txt
```

This represents a file named `example.txt` located in the current directory.

For our challenge, adding `./` changes the beginning of the argument:

```text
Original filename:
--spaces in this filename--

Path with ./:
./--spaces in this filename--
```

Now the argument starts with `.` instead of `-`.

Consequently, `cat` recognizes it as a relative file path rather than an option.

## 3. Combining Both Techniques

We need to solve two separate problems:

| Problem | Solution |
|---|---|
| Filename begins with `--` | Prefix it with `./` |
| Filename contains spaces | Enclose the path in double quotes |

By combining these techniques, we create a command that correctly identifies the target file.

### Understanding the final command

```bash
cat "./--spaces in this filename--"
```

Let's break it down:

| Component | Meaning |
|---|---|
| `cat` | Displays the contents of a file. |
| `"` | Starts double quoting. |
| `./` | Identifies the current directory. |
| `--spaces in this filename--` | The actual filename. |
| `"` | Ends double quoting. |

The shell processes the quotation marks and passes the following single argument to `cat`:

```text
./--spaces in this filename--
```

This solves both problems:

1. The entire path remains one argument because of the double quotes.
2. The path starts with `./`, so it is not interpreted as an option.

## 4. Alternative Methods

There are other ways to handle filenames containing spaces and special characters.

### Method 1: Escape spaces using backslashes

Instead of using double quotes, we can place a backslash (`\`) before every space:

```bash
cat ./--spaces\ in\ this\ filename--
```

The backslash tells the shell to treat each following space as part of the filename instead of an argument separator.

### Method 2: Use the end-of-options marker

Another approach is to use `--` as an end-of-options marker:

```bash
cat -- "--spaces in this filename--"
```

Here, the standalone `--` tells `cat` that no more command options will follow.

The filename is therefore treated as an argument rather than an option.

Both methods can solve this challenge, but the first method using `./` and double quotes is straightforward and easy to remember.

## 5. Evidence

The following screenshot documents the successful execution of the command and retrieval of the next level's password.

![Bandit Level 2 to Level 3 - Filename With Spaces](../screenshots/level_2_to_3_01-spaces-in-filename.png)

> Security note: The password is redacted from the public screenshot and documentation.

## 6. Key Takeaways

- Linux filenames can contain spaces and special characters.
- The shell uses whitespace to separate command arguments.
- Double quotes preserve spaces and keep a filename together as one argument.
- A filename beginning with `-` can be interpreted as a command option.
- The `./` prefix identifies a file in the current directory and prevents its name from being mistaken for an option.
- Backslash escaping is another way to handle spaces.
- The `--` marker can tell a command to stop interpreting subsequent arguments as options.

## 7. Solution

After understanding how the shell processes spaces and how commands interpret arguments beginning with hyphens, the correct command is:

```bash
cat "./--spaces in this filename--"
```

The command successfully displays the contents of the target file, revealing the password required to access the next level.

The password is intentionally omitted from this public writeup.

---

**Challenge Status:** Completed

**Author:** Z1AD-Z

**Platform:** [OverTheWire - Bandit](https://overthewire.org/wargames/bandit/)
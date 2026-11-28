# Bandit Level 1 → Level 2

## Overview

| Information | Details |
|---|---|
| Platform | OverTheWire |
| Wargame | Bandit |
| Challenge | Level 1 → Level 2 |
| Starting User | `bandit1` |
| Target User | `bandit2` |
| Difficulty | Beginner |
| Status | Completed |

## 1. Objective

The password for the next level is stored in a file named `-`, located in the home directory of the `bandit1` user.

The objective is to access this file, display its contents, and retrieve the password required to connect to the `bandit2` account.

## 2. Understanding the Challenge

At first glance, reading a file in Linux seems straightforward. Normally, we can use the `cat` command followed by the filename:

```bash
cat filename
```

However, this challenge introduces an unusual filename:

```text
-
```

The problem is that a standalone hyphen (`-`) has a special meaning in many Unix/Linux command-line utilities.

### Why does `cat -` not work as expected?

When executing:

```bash
cat -
```

the `cat` command interprets the standalone hyphen as **standard input (stdin)**.

Instead of opening a file named `-`, the command waits for input from the terminal.

This behavior is intentional. Many Linux utilities use `-` as a convention to represent standard input or standard output.

It is important to understand that the shell passes the argument `-` to `cat`. It is the `cat` utility itself that assigns this special meaning to it.

### Understanding the `./` prefix

To avoid this ambiguity, we can specify the file using a relative path.

In Linux:

- `.` represents the current directory.
- `/` separates directory names from filenames.
- `./` means the current directory.

Therefore, instead of passing a standalone hyphen, we provide an explicit path to the file.

## 3. Command Analysis

The following commands are useful for understanding and solving this challenge.

### Inspect the directory

```bash
ls -la
```

Lists the contents of the current directory, including hidden files, with detailed information.

### Incorrect approach

```bash
cat -
```

This reads from standard input rather than opening the file named `-`.

### Correct approach

```bash
cat ./-
```

The `./` prefix identifies the target as a file in the current directory.

The command can now access the intended file without interpreting the filename as the special standard-input operand.

## 4. Evidence

The following screenshot documents the successful execution of the command and retrieval of the next level's password.

![Bandit Level 1 to Level 2 - Dashed Filename](../screenshots/level_1_to_2_01-dashed-filename.png)

> Security note: The password must be redacted before publishing this screenshot. OverTheWire's official rules prohibit publishing game credentials.

## 5. Key Takeaways

- Linux filenames can contain special characters, including hyphens.
- A standalone `-` is commonly used to represent standard input or output.
- `cat -` reads from standard input instead of opening a file named `-`.
- The `./` prefix explicitly identifies a file in the current directory.
- Understanding how Linux utilities interpret command-line arguments is essential when working with unusual filenames.

## 6. Solution

After identifying the target file and understanding the special meaning of `-`, the solution is to execute:

```bash
cat ./-
```

The command displays the contents of the file named `-`, revealing the password required for the next level.

The password is intentionally omitted from this public writeup.

### Connect to the Next Level

Use the retrieved password to connect to the `bandit2` account:

```bash
ssh bandit2@bandit.labs.overthewire.org -p 2220
```

---

**Challenge Status:** Completed

**Author:** Z1AD-Z

**Platform:** [OverTheWire - Bandit](https://overthewire.org/wargames/bandit/)
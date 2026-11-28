# Bandit Level 0 → Level 1

## Overview

| Information | Details |
|---|---|
| Platform | OverTheWire |
| Wargame | Bandit |
| Challenge | Level 0 → Level 1 |
| Starting User | `bandit0` |
| Target User | `bandit1` |
| Difficulty | Beginner |
| Status | Completed |

## Objective

The password for the next level is stored in a file named `readme`, located in the home directory of the `bandit0` user.

The objective is to locate this file, read its contents, and retrieve the password required to access the `bandit1` account.

## Environment

- Operating System: Kali Linux
- Connection: SSH
- Remote Host: `bandit.labs.overthewire.org`
- SSH Port: `2220`
- Starting Account: `bandit0`

## Solution

### 1. List the contents of the home directory

First, I used the `ls` command to list the files and directories in the current working directory.

**Command:**

```bash
ls
```

**Output:**

```text
readme
```

**Explanation:**

The output revealed a file named `readme` in the home directory.

### 2. Read the contents of the file

After identifying the file, I used the `cat` command to display its contents.

**Command:**

```bash
cat readme
```

**Output:**

```text
Congratulations on your first steps into the bandit game!!
Please make sure you have read the rules at https://overthewire.org/rules/
If you are following a course, workshop, walkthrough or other educational activity,
please inform the instructor about the rules as well and encourage them to
contribute to the OverTheWire community so we can keep these games free!

The password you are looking for is: [REDACTED]
```

**Explanation:**

The `cat` command displayed the contents of the `readme` file.

The file contained the password required to access the next level, `bandit1`.

The password is intentionally excluded from this documentation to avoid publishing challenge credentials.

## Commands Used

| Command | Description |
|---|---|
| `ls` | Lists files and directories in the current directory. |
| `cat readme` | Displays the contents of the `readme` file. |

## Key Takeaways

- Use `ls` to inspect the contents of a directory.
- Use `cat` to display the contents of a text file.
- Understand how to locate and read files in a Linux environment.
- Passwords should be handled carefully and should not be published in public repositories.

## Evidence

The following screenshot documents the enumeration and password discovery process.

![Bandit Level 0 to Level 1 - Readme Discovery](../screenshots/level_0_to_1_01-readme-discovery.png)

> Note: The password must be redacted in the screenshot before publishing it to GitHub.

## Next Level

After retrieving the password, use it to connect to the next account:

```bash
ssh bandit1@bandit.labs.overthewire.org -p 2220
```

Enter the password obtained from the `readme` file when prompted.

The next challenge is **Bandit Level 1 → Level 2**.

---

**Challenge Status:** Completed

**Author:** Z1AD-Z
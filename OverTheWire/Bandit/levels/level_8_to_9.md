
# Bandit Level 8 → Level 9

## Overview

| Item | Details |
|---|---|
| Platform | OverTheWire Bandit |
| Level | 8 → 9 |
| Category | Linux Text Processing |
| Difficulty | Beginner |
| Main Commands | `ls`, `sort`, `uniq` |
| Concepts | Pipes and command chaining |
| Environment | Kali Linux / SSH |

## Level Goal

The password for the next level is stored in the file `data.txt`.

It is the only line of text that occurs exactly once.

The objective is to identify this unique line among many repeated lines using Linux text-processing commands.

## 1. Exploring the Home Directory

After connecting to Bandit 8, I inspected the home directory:

```bash
ls -la
```

The output showed a file named `data.txt` with a size of 33,033 bytes.

Because the file contains many lines, manually inspecting its contents would be inefficient.

Instead, I used `sort` and `uniq` together to identify the line that appears only once.

## 2. Understanding the `sort` Command

The `sort` command sorts lines of text.

Its basic syntax is:

```bash
sort filename
```

For this challenge:

```bash
sort data.txt
```

This sorts all lines in `data.txt`.

Sorting is important because it places identical lines next to each other, allowing `uniq` to identify repeated lines correctly.

## 3. Understanding the `uniq` Command

The `uniq` command detects repeated adjacent lines in input.

Its basic syntax is:

```bash
uniq filename
```

However, `uniq` only compares consecutive lines.

For example, consider:

```text
apple
banana
apple
```

The two occurrences of `apple` are not adjacent, so `uniq` cannot identify them as duplicates in this unsorted input.

After sorting:

```text
apple
apple
banana
```

The repeated lines become adjacent.

### The `-u` option

The `-u` option displays only lines that occur exactly once.

```bash
uniq -u
```

This is precisely what the challenge requires.

## 4. Understanding Pipes

A pipe (`|`) connects commands by sending the standard output of one command to the standard input of another.

General syntax:

```bash
command1 | command2
```

For this challenge, the pipe allows us to combine sorting and duplicate detection without creating an intermediate file.

## 5. Finding the Unique Line

I combined both commands into one pipeline:

```bash
sort data.txt | uniq -u
```

### Command breakdown

| Component | Explanation |
|---|---|
| `sort data.txt` | Sorts all lines in the file |
| `|` | Sends the sorted output to the next command |
| `uniq -u` | Displays only lines occurring exactly once |

### Result

The command returned a single line, identifying the unique entry in `data.txt`.

This line contained the password required to access Bandit Level 9.

## 6. Evidence

![Bandit Level 8 to Level 9 - Sort and Uniq Pipeline](../screenshots/level_8_to_9_01-sort-uniq-pipeline.png)

*The screenshot shows the directory listing and the successful command pipeline. The password is redacted for publication.*

## 7. Key Takeaways

- `sort` arranges lines of text.
- `uniq` identifies repeated adjacent lines.
- `uniq -u` displays lines occurring exactly once.
- `uniq` works correctly for identifying all duplicates when identical lines are adjacent.
- Sorting before using `uniq` ensures that identical lines are grouped together.
- The pipe (`|`) passes the output of one command as the input of another.
- Multiple Linux commands can be combined into an efficient pipeline.

## 8. Solution

**Target file:** `data.txt`

**Command used to retrieve the password:**

```bash
sort data.txt | uniq -u
```

The password is intentionally not included in this public write-up.

## 9. Connecting to the Next Level

After obtaining the password, connect to Bandit Level 9:

```bash
ssh bandit9@bandit.labs.overthewire.org -p 2220
```

Enter the password obtained from Level 8 when prompted.

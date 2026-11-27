 <div align="center">

<img src="https://raw.githubusercontent.com/gilbarbara/logos/main/logos/linux-tux.svg" width="90" alt="Linux Logo"/>

# OverTheWire — Bandit

**Learning Linux Through Hands-On Security Challenges**

*OverTheWire • Bandit • Linux • Bash • SSH • CLI*

<br>

[![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)](https://www.linux.org/)
[![Bash](https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)](https://www.gnu.org/software/bash/)
[![SSH](https://img.shields.io/badge/OpenSSH-000000?style=for-the-badge&logo=openssh&logoColor=white)](https://www.openssh.com/)
[![OverTheWire](https://img.shields.io/badge/OverTheWire-Bandit-1a1a2e?style=for-the-badge)](https://overthewire.org/wargames/bandit/)
[![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)](https://git-scm.com/)
[![Markdown](https://img.shields.io/badge/Markdown-000000?style=for-the-badge&logo=markdown&logoColor=white)](https://www.markdownguide.org/)

<br>

Part of the [Linux-Writeups](../../../README.md) repository.

</div>

<br>

> **Spoiler Warning**
>
> This section contains solutions and methodologies for OverTheWire Bandit levels. If you're currently playing Bandit, attempt each level yourself before reading the corresponding writeup.
>
> **Passwords are intentionally omitted** to respect the spirit of the challenge and encourage genuine learning.

---

## Table of Contents

- [About the Challenge](#-about-the-challenge)
- [Learning Objectives](#-learning-objectives)
- [What You'll Find](#-what-youll-find)
- [Learning Methodology](#-learning-methodology)
- [Topics Covered](#-topics-covered)
- [Progress](#-progress)
- [Writeups](#-writeups)
- [Repository Structure](#-repository-structure)
- [Command Reference](#-command-reference)
- [Skills Developed](#-skills-developed)
- [Technologies & Tools](#-technologies--tools)
- [Ethical Use](#-ethical-use)
- [Resources](#-resources)
- [Roadmap](#-roadmap)
- [Acknowledgments](#-acknowledgments)
- [Author](#-author)

---

## About the Challenge

[OverTheWire Bandit](https://overthewire.org/wargames/bandit/) is a beginner-friendly wargame designed to introduce Linux command-line fundamentals through practical security challenges.

Each level presents a specific objective that requires investigating the environment, understanding available tools, and applying Linux commands to retrieve the information needed to progress.

This section documents my personal progress through Bandit.

The objectives are to:

- Improve Linux command-line proficiency.
- Understand how Linux commands work in practical scenarios.
- Develop familiarity with SSH and remote environments.
- Learn file analysis, permissions, and data manipulation.
- Document each level with structured explanations and practical examples.
- Understand the reasoning behind each solution rather than simply memorizing commands.

Every writeup reflects hands-on experimentation and an ongoing learning process.

---

## Learning Objectives

### Linux Fundamentals
- Command-line proficiency
- Filesystem navigation
- File and directory manipulation
- Hidden files
- File types
- File permissions

### Shell & Bash
- Bash commands
- Pipes and redirection
- Command chaining
- Text processing
- Command substitution

### Security Foundations
- SSH authentication
- User accounts
- File permissions
- SUID
- Service interaction
- Basic enumeration

### Data Analysis
- File identification
- Text extraction
- Encoding and decoding
- Compression
- Archives
- Hexadecimal representation

### Problem Solving
- Logical thinking
- Investigation
- Troubleshooting
- Research
- Experimentation

This section represents learning and practice, not claims of professional-level expertise.

---

## What You'll Find

Each documented level may include:

- Challenge overview
- Objective
- Initial analysis
- Commands used
- Explanation of each command
- Step-by-step solution
- Reasoning behind the approach
- Linux concepts involved
- Supporting screenshots
- Lessons learned
- Key takeaways

> **The goal is understanding, not command memorization.**

---

## Learning Methodology

Each challenge follows a structured approach:

```text
Challenge
    |
    v
Understand the Objective
    |
    v
Inspect the Environment
    |
    v
Research / Experiment
    |
    v
Test Linux Commands
    |
    v
Analyze the Results
    |
    v
Document the Solution
    |
    v
Record Lessons Learned
```

The focus is on methodology and reasoning, not simply finding a command that works.

---

## Topics Covered

### Linux Fundamentals
- Linux filesystem
- Directories
- Absolute and relative paths
- Hidden files
- File manipulation
- File types
- Standard input/output

### Shell & Bash
- Bash
- Pipes
- Redirection
- Command chaining
- Environment variables
- Shell behavior
- Command substitution

### File Analysis
`file` · `find` · `grep` · `strings` · `head` · `tail` · `sort` · `uniq` · `cut` · `tr` · `wc`

### Permissions & Ownership
- Read / Write / Execute
- Users and groups
- Ownership
- `chmod`
- SUID
- Permission analysis

### Data & Encoding
- Base64
- Hexadecimal
- Hexdumps
- Compression
- Archives
- File formats

### Networking
- SSH
- Ports
- Services
- Localhost
- Network communication
- Netcat

---

## Progress

| Level | Status |
|:---|:---:|
| 0 → 1 | Completed |
| 1 → 2 | Completed |
| 2 → 3 | Completed |
| 3 → 4 | Not documented |
| 4 → 5 | Not documented |
| 5 → 6 | Not documented |
| 6 → 7 | Not documented |
| 7 → 8 | Not documented |
| 8 → 9 | Not documented |
| 9 → 10 | Not documented |
| 10 → 11 | Not documented |
| 11 → 12 | Not documented |

**Legend:** Completed = Writeup available · Not documented = Writeup not yet available.

This table tracks documentation progress rather than claiming completion of the entire wargame.

---

## Writeups

The following levels are currently documented:

| Level | Writeup | Main Focus |
|:---:|---|---|
| 0 → 1 | [Level 0 to 1](levels/level_0_to_1.md) | Initial SSH connection and file reading |
| 1 → 2 | [Level 1 to 2](levels/level_1_to_2.md) | Working with filenames containing special characters |
| 2 → 3 | [Level 2 to 3](levels/level_2_to_3.md) | Handling filenames containing spaces |

Additional writeups will be added as progress continues.

---

## Repository Structure

```text
OverTheWire/
└── Bandit/
    │
    ├── README.md
    │
    ├── levels/
    │   ├── level_0_to_1.md
    │   ├── level_1_to_2.md
    │   └── level_2_to_3.md
    │
    └── screenshots/
        ├── firstlogin.png
        ├── given-credentials.png
        ├── level0_1-ls-cat.png
        ├── level1_2-login.png
        ├── level1_2-ls-cat.png
        ├── level2_3-login-ls-cat-space.png
        ├── level2_3-login.png
        └── theoverthewiredata/
```

---

## Command Reference

The following commands are documented in the main Linux repository:

| Command | Purpose | Documentation |
|---|---|---|
| `ls` | List directory contents | [ls.md](../../../Linux-Fundamentals/commands/ls.md) |
| `cat` | Display file contents | [cat.md](../../../Linux-Fundamentals/commands/cat.md) |
| `file` | Identify file types | [file.md](../../../Linux-Fundamentals/commands/file.md) |
| `find` | Search for files | [find.md](../../../Linux-Fundamentals/commands/find.md) |
| `grep` | Search text patterns | [grep.md](../../../Linux-Fundamentals/commands/grep.md) |
| `sort` | Sort lines of text | [sort.md](../../../Linux-Fundamentals/commands/sort.md) |
| `strings` | Extract readable strings | [strings.md](../../../Linux-Fundamentals/commands/strings.md) |
| `uniq` | Filter repeated lines | [uniq.md](../../../Linux-Fundamentals/commands/uniq.md) |
| `ssh` | Connect to remote systems | [ssh.md](../../../Linux-Fundamentals/commands/ssh.md) |

Additional commands will be documented as they become relevant.

---

## Skills Developed

| Area | Skills |
|---|---|
| Linux | CLI, filesystem, file manipulation |
| Bash | Commands, pipelines, text processing |
| Networking | SSH, ports, remote connections |
| Security | Authentication, enumeration, permissions |
| Problem Solving | Analysis, experimentation, troubleshooting |
| Documentation | Technical writing and reproducible methodology |

These skills are continuously developed through hands-on practice.

---

## Technologies & Tools

<div align="left">

[![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)](https://www.linux.org/)
[![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)](https://www.gnu.org/software/bash/)
[![OpenSSH](https://img.shields.io/badge/OpenSSH-000000?style=flat-square&logo=openssh&logoColor=white)](https://www.openssh.com/)
[![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)](https://git-scm.com/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/)
[![Markdown](https://img.shields.io/badge/Markdown-000000?style=flat-square&logo=markdown&logoColor=white)](https://www.markdownguide.org/)

</div>

---

## Ethical Use

This section is intended for educational purposes only.

All challenges are performed within OverTheWire Bandit, an environment explicitly designed for authorized security learning.

Security techniques and concepts documented here should only be applied to systems for which explicit authorization has been granted.

---

## Resources

- [OverTheWire — Official Website](https://overthewire.org/)
- [OverTheWire — Bandit Wargame](https://overthewire.org/wargames/bandit/)
- [GNU Bash Reference Manual](https://www.gnu.org/software/bash/manual/)
- [Linux man-pages](https://man7.org/linux/man-pages/)
- [OpenSSH Documentation](https://www.openssh.com/manual.html)

For additional Linux learning materials, see the main repository's [Resources](../../../Resources/) and [Linux Fundamentals](../../../Linux-Fundamentals/) sections.

---

## Roadmap

- [x] Start documenting Bandit
- [x] Document initial levels
- [x] Organize Bandit writeups and screenshots
- [ ] Continue progressing through Bandit
- [ ] Expand level documentation
- [ ] Add more practical examples
- [ ] Improve writeup quality
- [ ] Add useful diagrams
- [ ] Document additional lessons learned

---

## Acknowledgments

Thanks to the **OverTheWire** team for creating Bandit and providing an excellent hands-on environment for learning Linux and cybersecurity fundamentals.

---

## Author

**Z1AD-Z**

GitHub: [github.com/Z1AD-Z](https://github.com/Z1AD-Z)

---

<div align="center">

**Learn Linux. Solve Problems. Build Security Skills.**

<br><br>

Part of the Linux-Writeups learning repository.

</div>
 <div align="center">

<img src="https://raw.githubusercontent.com/gilbarbara/logos/main/logos/linux-tux.svg" width="90" alt="Linux Logo"/>

# OverTheWire — Bandit

**Learning Linux Through Hands-On Security Challenges**

*OverTheWire · Bandit · Linux · Bash · SSH · CLI*

[![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)](https://www.linux.org/)
[![Bash](https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)](https://www.gnu.org/software/bash/)
[![SSH](https://img.shields.io/badge/OpenSSH-000000?style=for-the-badge&logo=openssh&logoColor=white)](https://www.openssh.com/)
[![OverTheWire](https://img.shields.io/badge/OverTheWire-Bandit-1a1a2e?style=for-the-badge)](https://overthewire.org/wargames/bandit/)
[![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)](https://git-scm.com/)
[![Markdown](https://img.shields.io/badge/Markdown-000000?style=for-the-badge&logo=markdown&logoColor=white)](https://www.markdownguide.org/)

Part of the [Linux-Writeups](../../Readme.md) repository.

</div>

---

> **Spoiler Warning**
>
> This section contains solutions and methodologies for OverTheWire Bandit levels. Attempt each challenge independently before consulting the corresponding writeup.
>
> **Passwords and authentication secrets are intentionally excluded** from this public repository.

---

## Table of Contents

- [About the Challenge](#about-the-challenge)
- [Learning Objectives](#learning-objectives)
- [Environment and Connection](#environment-and-connection)
- [Documentation Methodology](#documentation-methodology)
- [Topics Covered](#topics-covered)
- [Challenge Progress](#challenge-progress)
- [Writeups](#writeups)
- [Repository Structure](#repository-structure)
- [Command Reference](#command-reference)
- [Skills Developed](#skills-developed)
- [Technologies and Tools](#technologies-and-tools)
- [Security and Credential Handling](#security-and-credential-handling)
- [Resources](#resources)
- [Roadmap](#roadmap)
- [Acknowledgments](#acknowledgments)
- [Author](#author)

---

## About the Challenge

[OverTheWire Bandit](https://overthewire.org/wargames/bandit/) is a beginner-friendly Linux wargame designed to introduce command-line fundamentals through practical security challenges.

Each level presents a specific objective that requires investigating the environment, understanding available tools, and applying Linux commands to obtain the information needed to progress.

This project documents my personal journey through Bandit, starting from **Level 0 and progressing through Level 33**.

The main objectives are to:

- Improve Linux command-line proficiency.
- Understand Linux filesystem navigation and file management.
- Develop familiarity with SSH and remote environments.
- Learn file analysis, permissions, and ownership.
- Practice text processing and data manipulation.
- Understand networking and service interaction.
- Develop systematic enumeration and troubleshooting techniques.
- Document practical solutions with clear technical explanations.

Every writeup is based on hands-on experimentation and focuses on understanding the reasoning behind each solution rather than simply memorizing commands.

---

## Learning Objectives

### Linux Fundamentals

- Command-line proficiency
- Filesystem navigation
- File and directory manipulation
- Hidden files
- File types
- File permissions and ownership

### Shell and Bash

- Bash commands
- Pipes and redirection
- Command chaining
- Text processing
- Environment variables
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

- Logical reasoning
- Investigation
- Troubleshooting
- Research
- Experimentation

This project represents continuous learning and practical development, not a claim of professional-level expertise.

---

## Environment and Connection

### Environment

| Component | Configuration |
|---|---|
| Operating System | Kali Linux |
| Challenge Platform | OverTheWire |
| Game | Bandit |
| Remote Access | SSH |
| SSH Port | `2220` |
| Documentation | Markdown |
| Version Control | Git |
| Hosting Platform | GitHub |

### SSH Connection

The initial connection to Bandit is established using:

```bash
ssh bandit0@bandit.labs.overthewire.org -p 2220
```

Each subsequent level requires authentication using the credentials obtained from the previous challenge.

---

## Documentation Methodology

Every challenge follows a structured approach to ensure that the writeups are technically accurate, understandable, and reproducible.

### Standard Writeup Structure

1. **Objective** — Description of the challenge and its goal.
2. **Initial Access** — Connection to the current Bandit account.
3. **Enumeration** — Inspection of the available environment.
4. **Investigation** — Analysis of relevant files, permissions, services, or other information.
5. **Solution** — Commands and procedures used to solve the challenge.
6. **Technical Explanation** — Explanation of commands and underlying concepts.
7. **Key Takeaways** — Important lessons learned.
8. **Screenshots** — Supporting terminal evidence.
9. **Next Level** — Verification of access to the next account.

### Learning Workflow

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
Research and Experiment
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

The focus is on methodology, practical investigation, and technical understanding.

---

## Topics Covered

The following topics represent the areas explored throughout the challenges.

### Linux Fundamentals

- Linux filesystem
- Directories
- Absolute and relative paths
- Hidden files
- File manipulation
- File types
- Standard input and output

### Shell and Bash

- Bash
- Pipes
- Redirection
- Command chaining
- Environment variables
- Shell behavior
- Command substitution

### File Analysis

`file` · `find` · `grep` · `strings` · `head` · `tail` · `sort` · `uniq` · `cut` · `tr` · `wc`

### Permissions and Ownership

- Read, write, and execute permissions
- Users and groups
- File ownership
- `chmod`
- SUID
- Permission analysis

### Data and Encoding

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

Topics will be expanded as they are encountered and investigated.

---

## Challenge Progress

The following checklist tracks the documentation of each level transition.

### Initial Access

- [ ] Level 0 — Initial SSH connection

### Level Transitions

- [ ] Level 0 → Level 1
- [ ] Level 1 → Level 2
- [ ] Level 2 → Level 3
- [ ] Level 3 → Level 4
- [ ] Level 4 → Level 5
- [ ] Level 5 → Level 6
- [ ] Level 6 → Level 7
- [ ] Level 7 → Level 8
- [ ] Level 8 → Level 9
- [ ] Level 9 → Level 10
- [ ] Level 10 → Level 11
- [ ] Level 11 → Level 12
- [ ] Level 12 → Level 13
- [ ] Level 13 → Level 14
- [ ] Level 14 → Level 15
- [ ] Level 15 → Level 16
- [ ] Level 16 → Level 17
- [ ] Level 17 → Level 18
- [ ] Level 18 → Level 19
- [ ] Level 19 → Level 20
- [ ] Level 20 → Level 21
- [ ] Level 21 → Level 22
- [ ] Level 22 → Level 23
- [ ] Level 23 → Level 24
- [ ] Level 24 → Level 25
- [ ] Level 25 → Level 26
- [ ] Level 26 → Level 27
- [ ] Level 27 → Level 28
- [ ] Level 28 → Level 29
- [ ] Level 29 → Level 30
- [ ] Level 30 → Level 31
- [ ] Level 31 → Level 32
- [ ] Level 32 → Level 33

**Progress tracking:** A transition is marked completed only after its solution has been performed, understood, and documented.

---

## Writeups

Individual challenge writeups will be stored in the `levels/` directory.

Each writeup will follow this naming convention:

| Challenge | Documentation |
|---|---|
| Level 0 → Level 1 | `level_0_to_1.md` |
| Level 1 → Level 2 | `level_1_to_2.md` |
| Level 2 → Level 3 | `level_2_to_3.md` |
| Level 3 → Level 4 | `level_3_to_4.md` |
| ... | ... |
| Level 32 → Level 33 | `level_32_to_33.md` |

Each document will contain its corresponding commands, explanations, technical observations, and screenshot references.

Writeups will be added as the challenges are completed.

---

## Repository Structure

```text
Bandit/
│
├── README.md
│
├── levels/
│   ├── level_0_to_1.md
│   ├── level_1_to_2.md
│   ├── level_2_to_3.md
│   ├── ...
│   └── level_32_to_33.md
│
└── screenshots/
    ├── level_0_to_1_01.png
    ├── level_0_to_1_02.png
    ├── level_1_to_2_01.png
    ├── ...
    └── level_32_to_33_01.png
```

The structure above represents the intended organization as the project develops. Files will be created as their respective challenges are documented.

### Directory Description

| Directory / File | Description |
|---|---|
| `README.md` | Project overview, objectives, and progress |
| `levels/` | Individual Markdown challenge writeups |
| `screenshots/` | Supporting terminal screenshots |

---

## Command Reference

Useful Linux commands encountered throughout Bandit are also documented in the main Linux-Writeups repository.

| Command | Purpose | Documentation |
|---|---|---|
| `ls` | List directory contents | [ls.md](../../Linux-Fundamentals/commands/ls.md) |
| `cat` | Display file contents | [cat.md](../../Linux-Fundamentals/commands/cat.md) |
| `file` | Identify file types | [file.md](../../Linux-Fundamentals/commands/file.md) |
| `find` | Search for files | [find.md](../../Linux-Fundamentals/commands/find.md) |
| `grep` | Search text patterns | [grep.md](../../Linux-Fundamentals/commands/grep.md) |
| `sort` | Sort lines of text | [sort.md](../../Linux-Fundamentals/commands/sort.md) |
| `strings` | Extract readable strings | [strings.md](../../Linux-Fundamentals/commands/strings.md) |
| `uniq` | Filter repeated lines | [uniq.md](../../Linux-Fundamentals/commands/uniq.md) |
| `ssh` | Connect to remote systems | [ssh.md](../../Linux-Fundamentals/commands/ssh.md) |

Additional commands will be referenced or documented as they become relevant.

---

## Skills Developed

| Area | Skills |
|---|---|
| Linux | CLI, filesystem navigation, file manipulation |
| Bash | Commands, pipelines, text processing |
| Networking | SSH, ports, remote connections |
| Security | Authentication, enumeration, permissions |
| Problem Solving | Analysis, experimentation, troubleshooting |
| Documentation | Technical writing and reproducible methodology |
| Version Control | Git, commits, repository organization |

These skills are continuously developed through practical exercises.

---

## Technologies and Tools

<div align="left">

[![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)](https://www.linux.org/)
[![Kali Linux](https://img.shields.io/badge/Kali_Linux-557C94?style=flat-square&logo=kalilinux&logoColor=white)](https://www.kali.org/)
[![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)](https://www.gnu.org/software/bash/)
[![OpenSSH](https://img.shields.io/badge/OpenSSH-000000?style=flat-square&logo=openssh&logoColor=white)](https://www.openssh.com/)
[![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)](https://git-scm.com/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/)
[![Markdown](https://img.shields.io/badge/Markdown-000000?style=flat-square&logo=markdown&logoColor=white)](https://www.markdownguide.org/)

</div>

---

## Security and Credential Handling

This project is intended for educational purposes.

All challenges are performed within the OverTheWire Bandit environment, which is specifically designed for authorized security learning.

The following practices are maintained:

- Discovered passwords are not published in this repository.
- Private keys and authentication secrets are never committed.
- Screenshots containing sensitive credentials must be redacted.
- Passwords are managed locally during practical exercises.
- Technical writeups use placeholders whenever credentials are required.

Security concepts documented here should only be applied to systems for which explicit authorization has been granted.

---

## Resources

- [OverTheWire — Official Website](https://overthewire.org/)
- [OverTheWire — Bandit Wargame](https://overthewire.org/wargames/bandit/)
- [GNU Bash Reference Manual](https://www.gnu.org/software/bash/manual/)
- [Linux man-pages](https://man7.org/linux/man-pages/)
- [OpenSSH Documentation](https://www.openssh.com/manual.html)
- [GNU Coreutils Manual](https://www.gnu.org/software/coreutils/manual/)

For additional Linux learning materials, see the main repository's [Resources](../../Resources/) and [Linux Fundamentals](../../Linux-Fundamentals/) sections.

---

## Roadmap

- [x] Reset the previous Bandit documentation.
- [x] Establish the clean directory structure.
- [x] Create the project README.
- [ ] Establish the initial SSH connection.
- [ ] Complete and document Level 0 → Level 1.
- [ ] Continue through all Bandit challenges.
- [ ] Document relevant Linux commands and concepts.
- [ ] Capture supporting screenshots.
- [ ] Review and verify all writeups.
- [ ] Complete Level 32 → Level 33.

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

Part of the Linux-Writeups learning repository.

</div>
# Bandit Level 0 — Initial SSH Access

## 1. Challenge Overview

**Platform:** OverTheWire  
**Wargame:** Bandit  
**Level:** 0  
**Environment:** Kali Linux  
**Access Protocol:** SSH  
**Objective:** Establish an initial remote connection.

### Level Goal

The objective of Level 0 is to log in to the OverTheWire Bandit game using SSH.

Unlike subsequent challenges, this initial level does not require searching for a password inside the remote filesystem.

Instead, the objective is to establish a successful SSH connection using the initial credentials provided by OverTheWire.

Once connected, the player can proceed to Level 1 to investigate the first actual Linux challenge.

**Official Challenge:** [OverTheWire — Bandit Level 0](https://overthewire.org/wargames/bandit/bandit0.html)

---

## 2. Understanding SSH

### What is SSH?

SSH (Secure Shell) is a network protocol that allows users to securely access and manage remote computers over an unsecured network.

It establishes an encrypted communication channel between an SSH client and an SSH server.

SSH is commonly used to:

- Access remote Linux servers.
- Execute commands on remote systems.
- Manage server infrastructure.
- Transfer files securely.
- Authenticate users using passwords or SSH keys.

In this challenge:

- **SSH Client:** Kali Linux.
- **SSH Server:** OverTheWire Bandit.
- **Connection:** Encrypted remote session.

### How SSH Works

The connection process follows these steps:

1. The SSH client initiates a connection to the remote server.
2. A TCP connection is established on the specified port.
3. The SSH protocol negotiates encryption and establishes a secure session.
4. The server requests user authentication.
5. The user provides the required credentials.
6. The server verifies the authentication information.
7. Upon successful authentication, the user gains access to the remote shell.

### Default SSH Port

SSH normally uses TCP port `22`.

However, the OverTheWire Bandit server uses port `2220`.

Therefore, we must explicitly specify the port when establishing the connection.

---

## 3. Connection Information

The official challenge provides the following connection details:

| Parameter | Value | Description |
|---|---|---|
| Hostname | `bandit.labs.overthewire.org` | Remote server address |
| Port | `2220` | SSH service port |
| Username | `bandit0` | Initial Bandit account |
| Password | Officially provided credential | Authentication |
| Protocol | SSH | Secure remote access |
| Client | Kali Linux | Local operating environment |

**Security Note:** The initial password is used during the practical exercise but is not reproduced in this repository.

---

## 4. Initial SSH Connection

### Step 1 — Open Kali Linux Terminal

Open a terminal on the Kali Linux machine.

The terminal provides a command-line interface (CLI) through which users can interact with the operating system.

### Step 2 — Execute the SSH Command

Execute:

```bash
ssh -p 2220 bandit0@bandit.labs.overthewire.org
```

This command initiates an SSH connection to the Bandit server.

### Step 3 — Authenticate

When prompted, enter the initial password provided by OverTheWire.

**Important:** Linux does not display characters, asterisks, or other symbols while entering an SSH password.

This is normal terminal behavior.

### Step 4 — Verify Successful Access

After successful authentication, the remote shell should become available.

A typical prompt looks like:

```text
bandit0@bandit:~$
```

This indicates that the authenticated account is `bandit0`.

### Screenshot Evidence

The following screenshot documents the successful initial SSH connection.

![Initial SSH Connection](../screenshots/level_0/01-initial-ssh-connection.png)

---

## 5. Understanding the SSH Command

The command used to establish the connection is:

```bash
ssh -p 2220 bandit0@bandit.labs.overthewire.org
```

### Command Breakdown

| Component | Explanation |
|---|---|
| `ssh` | Starts the OpenSSH client |
| `-p` | Specifies the remote SSH port |
| `2220` | Port used by the Bandit SSH service |
| `bandit0` | Username used for authentication |
| `@` | Separates the username from the hostname |
| `bandit.labs.overthewire.org` | Remote server hostname |

### General SSH Syntax

```bash
ssh [options] username@hostname
```

Example:

```bash
ssh -p 2220 username@remote-server
```

The `-p` option allows the SSH client to connect to a service listening on a non-default port.

---

## 6. Understanding the Remote Shell

After successful authentication, SSH provides access to a shell running on the remote server.

For example:

```text
bandit0@bandit:~$
```

The prompt contains several useful elements:

| Component | Meaning |
|---|---|
| `bandit0` | Current username |
| `bandit` | Remote hostname |
| `~` | User's home directory |
| `$` | Regular-user shell prompt |

It is important to distinguish between the local Kali Linux terminal and the remote Bandit shell.

Commands entered after successful SSH authentication are executed on the remote server, not on the local machine.

---

## 7. Key Concepts Learned

### Secure Shell (SSH)
A protocol for encrypted remote access and remote command execution.

### Client-Server Architecture
The SSH client initiates a connection, while the SSH server accepts and manages incoming connections.

### Network Ports
Ports identify communication endpoints associated with network services.

### Authentication
The process of verifying a user's identity before granting access.

### Remote Shell
A command interpreter running on a remote system and accessed through an SSH session.

---

## 8. Key Takeaways

After completing Level 0, we should understand:

- The purpose of SSH.
- How to connect to a remote Linux server.
- How to specify a non-standard SSH port.
- The difference between an SSH client and server.
- How SSH authentication works.
- The distinction between a local terminal and a remote shell.

This initial connection establishes the foundation for the subsequent Bandit challenges.

---

## 9. References and Further Reading

### Official Resources

- [OverTheWire — Bandit](https://overthewire.org/wargames/bandit/)
- [OverTheWire — Level 0](https://overthewire.org/wargames/bandit/bandit0.html)
- [OverTheWire — Level 0 → Level 1](https://overthewire.org/wargames/bandit/bandit1.html)

### Technical Documentation

- [OpenSSH Manual](https://man.openbsd.org/ssh)
- [Secure Shell — Wikipedia](https://en.wikipedia.org/wiki/Secure_Shell)
- [SSH with a Non-Standard Port — It's FOSS](https://itsfoss.com/ssh-to-port/)

---


**Challenge Status:** Completed

**Author:** Z1AD-Z

--- 

## 10. Next Challenge

The initial SSH connection provides access to the `bandit0` account.

The next challenge is **Level 0 → Level 1**, which requires investigating the remote filesystem to locate the password for the next account.

**Next Writeup:** `level_0_to_1.md`

**Documentation Status:** Pending practical verification.
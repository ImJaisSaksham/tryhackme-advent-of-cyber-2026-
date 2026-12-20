# Day 04: /home Alone

![Platform](https://img.shields.io/badge/Platform-TryHackMe-red)
![Event](https://img.shields.io/badge/Event-Advent%20of%20Cyber%202026-green)
![Difficulty](https://img.shields.io/badge/Difficulty-Easy-brightgreen)
![Category](https://img.shields.io/badge/Category-Linux%20Fundamentals%20%7C%20System%20Enumeration-blue)

| | |
|---|---|
| **Room** | /home Alone (Advent of Cyber 2026, Day 4) |
| **Event** | Advent of Cyber 2026 (Day 4 of 24) |
| **Date completed** | 16/12/2026 |
| **Difficulty** | Easy |
| **Time taken** |  35 minutes |
| **Topics** | Linux command line, system enumeration, services, file inspection |
| **Tools used** | Linux CLI (`pwd`, `whoami`, `hostname`, `ls`, `cd`, `cat`, `uptime`, `lsb_release`, `free`, `df`, `systemctl`) |

---

## 1. Overview

While taking inventory in Wareville's Data Centre, McSkidy finds a dusty old test machine that nobody has touched in a long time. She still has the login credentials, but she has no idea what the machine does or what is still running on it.

The room teaches the Linux command line through the eyes of a security analyst. The goal is to understand an unfamiliar system: who you are on it, what it is, what state it is in, what services are running, and what files it holds. The investigation ends by tracing a running service back to a forgotten script that contains something it should not.

## 2. Objective

- Navigate a Linux file system confidently
- Gather basic information about an unfamiliar machine
- Check system resources and the operating system version
- Identify and inspect services running in the background
- Read files and scripts to understand what a system is doing
- See how familiar commands become security tools when used with the right questions

## 3. Key Concepts

### Why the Linux CLI matters for security

Most servers, cloud workloads, security tools, and many attack targets run Linux, and most work on them is done through the command line. Analysts use the same everyday commands for **system inventory**, **incident response**, and **threat hunting**. The commands are not new; the purpose is.

### Commands covered

**Orientation: where am I and who am I?**

| Command | Purpose | Security use |
|---|---|---|
| `pwd` | Print the current working directory | Keeps you oriented while exploring |
| `whoami` | Show the current user | Tells you what privileges you have |
| `hostname` | Show the machine's name | Helps identify the system and its role |

**Navigation and file inspection**

| Command | Purpose | Security use |
|---|---|---|
| `ls` | List directory contents | Shows what files are present |
| `ls -la` | Long listing including hidden files | Reveals permissions, owners, sizes, and dotfiles |
| `cd` | Change directory | Move through the file system |
| `cat` | Print a file's contents | Read scripts, notes, and configuration |

**System state**

| Command | Purpose | Security use |
|---|---|---|
| `uptime` | Time since boot and logged-in users | A very long uptime can mean no patches or reboots |
| `lsb_release` | Operating system and version | Shows whether the OS is outdated |
| `free` | Memory usage | Spots unusual resource consumption |
| `df` | Disk usage | Finds full disks and large or unexpected data |

**Services**

| Command | Purpose | Security use |
|---|---|---|
| `systemctl` | Inspect and manage system services | Shows what is running in the background and what started automatically |

### Hidden files and permissions

Files starting with a dot are hidden from a plain `ls`. They often hold configuration, history, or notes. The `-a` flag reveals them and `-l` adds permissions and ownership, both of which matter when judging how exposed a file is.

### Forgotten systems are a risk

Old test machines and unmaintained services are attractive targets. They are rarely patched, rarely monitored, and often built quickly with shortcuts such as hard-coded values in scripts. Inventory is the first step to dealing with them, since you cannot protect what you do not know exists.

## 4. Methodology

The investigation moves from the general to the specific: identify the machine, check its health, find what is running, then inspect the code behind it.

### Step 1: Connect to the machine

The room provides a split-screen browser terminal that logs in automatically. SSH over the TryHackMe VPN is also possible but was not needed. No AttackBox is required.

![Split-screen terminal](./screenshots/day04-01-terminal-setup.png)

### Step 2: Orient myself

Ran `pwd`, `whoami`, and `hostname` to confirm where I was, which account I was using, and what the machine was called. This takes seconds and avoids mistakes later.

### Step 3: Build a system profile

Used `lsb_release`, `uptime`, `free`, and `df` to learn the operating system version, how long the machine had been running, and how much memory and disk it was using. From a security view, this answers an important question: has this system been looked after?

![System information commands](./screenshots/day04-02-system-info.png)

### Step 4: Explore the file system

Listed the home directory with `ls` and `ls -la` to include hidden files, then moved around with `cd`. Read any notes or documents I found using `cat`. These often explain the purpose of a machine and give hints about what else to check.

![File exploration](./screenshots/day04-03-file-exploration.png)

### Step 5: Find what is running in the background

Used `systemctl` to list services and identified the one that explained the machine's purpose. Knowing which services are active shows the machine's attack surface and where to look next.

![Services with systemctl](./screenshots/day04-04-systemctl.png)

### Step 6: Trace the service to its code

Followed the service to the files that power it and used `cat` to read the script. Reading the code directly is the most reliable way to learn what a service really does, and it is where I found the item the room asks about.

![Script inspection](./screenshots/day04-05-script-inspection.png)

> Flags, secrets, and exact answers are intentionally left out of this write-up, including from screenshots. The focus here is the method.

### Step 7: Wrap up

Completed the room's questions and reviewed the summary.

![Completion](./screenshots/day04-06-completion.png)

## 5. Findings Summary

| Area | Observation | Recommended action |
|---|---|---|
| Asset visibility | A forgotten machine was still running | Maintain an asset inventory and decommission unused systems |
| Patch state | Age indicators such as uptime and OS version suggested little maintenance | Regular patching and scheduled reboots |
| Running services | A service was active with no clear owner | Review and disable unneeded services |
| Code review | A script contained a sensitive value | Never hard-code secrets; use a secrets manager |

## 6. Challenges and Mistakes

- `[Example: I forgot -a at first and missed a hidden file.]`
- `[Example: I wasn't sure where to look after listing services, and had to follow the service back to its files.]`
- `[Add your own, since real mistakes make a write-up credible.]`

## 7. Key Takeaways

- **Basic commands are powerful when asked the right questions.** Who am I, what is this, what is running, what does it do?
- **Always check hidden files.** `ls -la` should be a habit.
- **Uptime and OS version are quick health indicators.** They hint at patching and maintenance.
- **Services show the attack surface.** What runs in the background matters as much as what is on disk.
- **Read the code.** Scripts often reveal what a system really does.
- **Never hard-code secrets.** They end up in places that are forgotten, copied, and exposed.
- **You cannot secure what you have not inventoried.**

## 8. Real-World Relevance

The same sequence of orientation, system profiling, service review, and file inspection is used when triaging a suspected compromised server, auditing an inherited system, or doing a first-pass enumeration during a penetration test. Hard-coded credentials in scripts and configuration files are a common real-world finding, and one of the first things attackers search for once they have access to a host.

**Related MITRE ATT&CK techniques:**

- [T1082: System Information Discovery](https://attack.mitre.org/techniques/T1082/)
- [T1083: File and Directory Discovery](https://attack.mitre.org/techniques/T1083/)
- [T1007: System Service Discovery](https://attack.mitre.org/techniques/T1007/)
- [T1552.001: Unsecured Credentials, Credentials In Files](https://attack.mitre.org/techniques/T1552/001/)

## 9. References

- [TryHackMe Advent of Cyber 2026](https://tryhackme.com/adventofcyber26)
- [Linux man pages](https://man7.org/linux/man-pages/)
- [OWASP Secrets Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html)

---

⬅️ [Day 03](../day-03/README.md) | 🏠 [Back to main README](../README.md) | ➡️ [Day 05](../day-05/README.md)

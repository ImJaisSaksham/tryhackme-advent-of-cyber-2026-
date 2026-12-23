# Day 08: Behind Every Door

![Platform](https://img.shields.io/badge/Platform-TryHackMe-red)
![Event](https://img.shields.io/badge/Event-Advent%20of%20Cyber%202026-green)
![Difficulty](https://img.shields.io/badge/Difficulty-Easy-brightgreen)
![Category](https://img.shields.io/badge/Category-Web%20Enumeration%20%7C%20Directory%20Brute--Forcing-blue)

| | |
|---|---|
| **Room** | Behind Every Door (Advent of Cyber 2026, Day 8) |
| **Event** | Advent of Cyber 2026 (Day 8 of 24) |
| **Date completed** | 20/12/2026] |
| **Difficulty** | Easy |
| **Time taken** | 40 minutes |
| **Topics** | Hidden web content, directory brute-forcing, exposed configuration files, admin panel access |
| **Tools used** | Gobuster, Firefox, AttackBox terminal |

---

## 1. Overview

McSkidy has been watching a pattern. Every target the GET Bandits have hit so far shared one thing: a website. They do not kick down doors; they click around until they find the one door nobody remembered to lock.

Their next target looks like the Wareville Gazette, the town's local newspaper site. Before the bandits get there, McSkidy wants to check the site herself and see what is hiding behind the homepage. This room teaches the technique used to find pages that were never meant to be found, then shows how a single forgotten file can turn a hidden page into full access.

## 2. Objective

- Explain what a "hidden" web page or folder really is
- Understand what directory brute-forcing means
- Use a real tool to discover hidden content on a website
- Recognize how an exposed configuration file can lead to a compromise
- Understand what defenders should do to prevent this

## 3. Key Concepts

### What is a hidden page?

A website is a folder of files on a server. The homepage is just one of them. A page is "hidden" only because **no link points to it**. It still exists, and anyone who requests the right address will receive it. This is why obscurity is not a security control: a hidden page is merely unadvertised, not protected.

This builds on Day 5, where `robots.txt` pointed straight to content its owner hoped to keep quiet. Directory brute-forcing is the next step: finding such content even when nothing points to it.

### Directory brute-forcing

**Directory brute-forcing** is when a tool automatically requests thousands of possible folder and file names from a web server and records which ones exist. The tool does not guess cleverly; it simply tries a long list of common names very quickly.

| Piece | Role |
|---|---|
| **Wordlist** | A file of common names such as `admin`, `backup`, `login`, and `config` |
| **Target URL** | The website being tested |
| **Tool** | Sends one request per word and reports the response |

### How to read the responses

The server's status code tells the tool, and the analyst, what exists:

| Status code | Meaning | What to do |
|---|---|---|
| **2xx** | The resource exists and is accessible | Investigate it |
| **3xx** | Redirect, often to a real page or a login | Follow it and see where it leads |
| **401 / 403** | Exists, but access is restricted | Worth noting; the resource is real |
| **404** | Does not exist | Ignore |

### Gobuster

**Gobuster** is a command-line tool written in Go for brute-forcing web directories and files. In its directory mode, the basic pattern is:

```bash
gobuster dir -u http://<target>/ -w <wordlist>
```

| Option | Purpose |
|---|---|
| `dir` | Directory and file brute-forcing mode |
| `-u` | Target URL |
| `-w` | Wordlist to use |
| `-t` | Number of concurrent threads, which affects speed |
| `-x` | Additional file extensions to try |

### Exposed configuration files

Applications often keep settings, and sometimes credentials, in configuration files. If such a file sits inside the folder the web server publishes, anyone who finds it can read it. This connects to Day 4, where a script contained a secret that should never have been stored there. The pattern is the same: sensitive values placed where they can be read by people who should not see them.

### Why an admin panel matters

An admin panel is a high-value target because it grants control over the site. Finding one is not a compromise by itself, but combined with exposed credentials it becomes one. That is the chain this room demonstrates: **hidden page, then exposed file, then valid login**.

## 4. Methodology

### Step 1: Start the lab

Started the lab machine and the AttackBox, waited for the machine to boot fully, and opened the Wareville Gazette in the AttackBox browser. First I browsed it normally to see what a visitor sees, since a hidden area only means something once you know what is visible.

![Gazette homepage](./screenshots/day08-01-homepage.png)

### Step 2: Prepare the scan

Opened a terminal and built the Gobuster command: directory mode, the target URL, and a common wordlist. Choosing a sensible wordlist matters because the tool can only find what is on the list.

![Gobuster command](./screenshots/day08-02-gobuster-command.png)

### Step 3: Run the scan and read the results

Ran the scan and reviewed the output. Most entries were ordinary, but one stood out as something an ordinary visitor would never be told about: an administrative area that the site did not link anywhere. I paid attention to the status codes to decide which entries were worth visiting.

![Gobuster results](./screenshots/day08-03-gobuster-results.png)

### Step 4: Visit the hidden area

Browsed to the discovered path in Firefox. It presented a login page, confirming that the site had a management interface reachable by anyone who found the address.

![Admin login page](./screenshots/day08-04-admin-login.png)

### Step 5: Look for exposed files

A login page needs credentials, so I returned to the scan and looked for files that should not be public. A configuration file was reachable directly in the web root, and it contained login details in plain text. This is the weak link in the chain: the page was only protected by a password, and the password was available to anyone who looked for it.

![Exposed configuration file](./screenshots/day08-05-config-file.png)

### Step 6: Log in and confirm the impact

Used the details from the file to sign in to the admin panel, which loaded the dashboard. This demonstrates the real-world impact: an attacker would have full control of the site without exploiting any software vulnerability at all.

![Admin dashboard](./screenshots/day08-06-dashboard.png)

> Flags, paths, credentials, and exact answers are intentionally left out of this write-up, including from screenshots. The focus here is the method.

### Step 7: Complete the room

![Completion](./screenshots/day08-07-completion.png)

## 5. Findings Summary

| Area | Observation | Recommended control |
|---|---|---|
| Hidden admin area | Reachable by anyone who found the address | Restrict by IP, VPN, or strong authentication; do not rely on obscurity |
| Exposed configuration file | Credentials stored in a publicly readable location | Keep configuration and secrets outside the web root; use a secrets manager |
| Plain-text credentials | Login details readable in a file | Never store passwords in plain text; rotate any exposed ones |
| Weak monitoring | A brute-force scan sends thousands of requests | Alert on bursts of 404 responses from a single source |

## 6. Challenges and Mistakes

- `[Example: I forgot the trailing slash on the URL and got confusing results.]`
- `[Example: I picked the wrong wordlist path and had to search for the correct location.]`
- `[Add your own, since real mistakes make a write-up credible.]`

## 7. Key Takeaways

- **Hidden is not protected.** A page nobody links to is still reachable.
- **Brute-forcing is simple but effective.** It relies on speed and common names, not cleverness.
- **Status codes tell the story.** Learn what 2xx, 3xx, 403, and 404 mean in scan output.
- **Wordlists limit discovery.** The tool only finds what is on the list.
- **Secrets do not belong in the web root.** One exposed file can undo a login page.
- **Small mistakes chain together.** A hidden page, an exposed file, and a plain-text password add up to full access.
- **Only test what you are authorized to test.** Scanning a site you do not own or have permission to test is illegal.

## 8. Real-World Relevance

Directory enumeration is a standard early step in web application penetration tests and bug bounty work, and attackers use the same approach at scale. For defenders, the scan is also very visible: it produces a burst of requests, mostly returning 404, from one address in a short time. Web server logs, rate limiting, and a web application firewall can all detect or slow it. Misconfigurations like exposed configuration files and reachable admin panels are consistently among the most common real-world findings, which is why they appear in the OWASP Top 10 under Security Misconfiguration.

**Related MITRE ATT&CK techniques:**

- [T1595.003: Active Scanning, Wordlist Scanning](https://attack.mitre.org/techniques/T1595/003/)
- [T1552.001: Unsecured Credentials, Credentials In Files](https://attack.mitre.org/techniques/T1552/001/)
- [T1078: Valid Accounts](https://attack.mitre.org/techniques/T1078/)

## 9. References

- [TryHackMe Advent of Cyber 2026](https://tryhackme.com/adventofcyber26)
- [Gobuster on GitHub](https://github.com/OJ/gobuster)
- [OWASP Top 10: Security Misconfiguration](https://owasp.org/Top10/A05_2021-Security_Misconfiguration/)
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)

---

⬅️ [Day 07](../day-07/README.md) | 🏠 [Back to main README](../README.md) | ➡️ [Day 09](../day-09/README.md)

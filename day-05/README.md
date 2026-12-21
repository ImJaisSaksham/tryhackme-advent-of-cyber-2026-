# Day 05: Open House

![Platform](https://img.shields.io/badge/Platform-TryHackMe-red)
![Event](https://img.shields.io/badge/Event-Advent%20of%20Cyber%202026-green)
![Difficulty](https://img.shields.io/badge/Difficulty-Easy-brightgreen)
![Category](https://img.shields.io/badge/Category-OSINT%20%7C%20Reconnaissance-blue)

| | |
|---|---|
| **Room** | Open House (Advent of Cyber 2026, Day 5) |
| **Event** | Advent of Cyber 2026 (Day 5 of 24) |
| **Date completed** | 18/12/2026] |
| **Difficulty** | Easy |
| **Time taken** | 40 minutes |
| **Topics** | OSINT, web reconnaissance, `robots.txt`, file metadata, username pivoting |
| **Tools used** | Firefox, AttackBox terminal, ExifTool |

---

## 1. Overview

Back in Day 3, every resident of Wareville received a phishing email, and every email was different. They named the baker's shop, the harbourmaster's boat, and other personal details. McSkidy realizes nobody had to hack anything to learn this. The town had published the information itself.

This room answers the question left open by Day 3: **how did the attackers know so much?** The investigation starts the way an attacker would, by studying the town's public newspaper website, following small clues through public pages and files, and linking a stray username back to a real person.

## 2. Objective

- Understand what OSINT (Open-Source Intelligence) is and why attackers begin with it
- Find website pages that were not meant to be browsed
- Extract hidden information stored inside a downloadable file
- Pivot from a discovered username to the real person behind it
- Understand how a few small leaks combine into a convincing phishing attack

## 3. Key Concepts

### What is OSINT?

OSINT is intelligence gathered from **publicly available sources**: websites, staff pages, social media, public documents, and search engines. No exploit and no password cracking is needed. Attackers use it for **reconnaissance**, the first stage of most attacks, and defenders use it to see what an attacker could learn about their organization.

| Approach | Description |
|---|---|
| **Passive** | Collecting information without touching the target's systems directly (search engines, public profiles) |
| **Active** | Interacting with the target's systems, such as browsing its website or requesting its files |

### `robots.txt`

`robots.txt` is a file at the root of a website that tells search engine crawlers which paths to skip. It is a **request, not a security control**. Anyone can read it, and it often lists exactly the paths the owner would prefer to keep quiet. For an investigator, a `Disallow` entry is a lead.

### Unlinked content

A page being absent from the navigation does not make it private. Directories and files that are not linked can still be reached by anyone who knows or guesses the address.

### File metadata

Documents carry hidden information that does not show when you read them. A PDF, for instance, can store:

| Metadata field | Why it matters |
|---|---|
| Author or creator | Can reveal a real name or internal username |
| Software and version | Helps an attacker tailor attacks |
| Creation and modification dates | Builds a timeline |
| Device or organization details | Reveals internal naming conventions |

**ExifTool** is a standard command-line tool for reading this metadata.

### Username pivoting

A username found in one place can be searched for elsewhere. If people reuse the same or a predictable username across work and personal accounts, a single metadata field can connect a document to a specific individual and then to their other online activity. Usernames that follow a pattern (for example, first initial plus surname) are also easy to guess.

### How small leaks add up

No single item here is dangerous on its own. A hidden directory, a username, and a staff list together give an attacker a target, a name, and enough context to write a believable personalized email. This is the link between Day 3 (phishing) and Day 5 (the information that makes it convincing).

## 4. Methodology

The investigation is a chain: each finding points to the next.

### Step 1: Start the lab and study the public website

Started the lab machine and AttackBox, then opened the Wareville Gazette website in Firefox. On the surface it looks like an ordinary local newspaper. I browsed it as any visitor would, noting the staff and team information it publishes openly.

![Gazette homepage](./screenshots/day05-01-gazette-homepage.png)

### Step 2: Check `robots.txt`

Checked the site's `robots.txt` file for paths the owner asked search engines to ignore. Entries in the `Disallow` rules point to content that exists but is not linked anywhere.

![robots.txt](./screenshots/day05-02-robots-txt.png)

### Step 3: Visit the unlinked directory

Browsed to the path listed in `robots.txt`. It held a downloadable document that the site never advertised. Being unlinked had given the owner a false sense that it was private.

![Unlinked directory](./screenshots/day05-03-unlinked-directory.png)

### Step 4: Download the file and read its metadata

Downloaded the document to the AttackBox and examined it with ExifTool from the terminal. The metadata held information that is invisible when simply opening and reading the file, including a username attached to its creation.

![Metadata with ExifTool](./screenshots/day05-04-exiftool-metadata.png)

### Step 5: Pivot from the username to a person

Compared the username against the information on the Gazette's public staff pages. Because several staff members could fit a naming pattern, I followed the chain of evidence rather than matching on shape alone, and confirmed which person the account belonged to.

![Matching the staff member](./screenshots/day05-05-staff-match.png)

### Step 6: Review the picture as an attacker

Putting the findings together shows how little effort was needed: a public website, an overlooked directory, a document's hidden fields, and a staff page. Together, they are enough to craft a believable, personalized message.

> Flags, usernames, names, and exact answers are intentionally left out of this write-up, including from screenshots. The focus here is the method.

### Step 7: Complete the room

![Completion](./screenshots/day05-06-completion.png)

## 5. Findings Summary

| Area | Observation | Recommended control |
|---|---|---|
| `robots.txt` | Listed a path the owner wanted hidden | Never rely on it for secrecy; protect sensitive content with authentication |
| Unlinked directory | A document was publicly reachable | Audit what is served publicly; remove or restrict unneeded files |
| Document metadata | Hidden fields exposed an internal username | Strip metadata before publishing files |
| Username convention | A predictable username tied a file to a person | Avoid exposing internal usernames; avoid reusing them elsewhere |
| Public staff information | Names and roles enabled targeting | Limit published detail and train staff on phishing risks |

## 6. Challenges and Mistakes

- `[Example: I matched the username to the wrong staff member at first because the naming pattern fit more than one person.]`
- `[Example: I forgot that ExifTool needed the file to be in the current directory.]`
- `[Add your own, since real mistakes make a write-up credible.]`

## 7. Key Takeaways

- **Attacks often start with research, not exploits.** Public information does most of the work.
- **`robots.txt` is not security.** It can point attackers straight at what you hoped to hide.
- **Unlinked does not mean private.**
- **Files carry hidden data.** Metadata should be removed before documents are published.
- **Follow the evidence chain.** Pattern-matching alone can point to the wrong person.
- **OSINT exposure cannot be patched.** Defense means auditing what you publish and limiting what you share.
- **Think like the attacker.** Looking at your own organization the way an outsider would is a core defensive practice.

## 8. Real-World Relevance

Security teams and penetration testers routinely perform OSINT assessments to measure what an attacker could learn about an organization before any technical attack begins. The findings directly feed defenses such as publishing reviews, metadata-scrubbing in document workflows, naming conventions for accounts, and staff awareness training. It also explains why spear-phishing is so effective: personalization comes from information that was publicly available all along.

**Related MITRE ATT&CK techniques:**

- [T1593: Search Open Websites/Domains](https://attack.mitre.org/techniques/T1593/)
- [T1594: Search Victim-Owned Websites](https://attack.mitre.org/techniques/T1594/)
- [T1589: Gather Victim Identity Information](https://attack.mitre.org/techniques/T1589/)
- [T1591: Gather Victim Org Information](https://attack.mitre.org/techniques/T1591/)
- [T1566: Phishing](https://attack.mitre.org/techniques/T1566/)

## 9. References

- [TryHackMe Advent of Cyber 2026](https://tryhackme.com/adventofcyber26)
- [MITRE ATT&CK: Reconnaissance (TA0043)](https://attack.mitre.org/tactics/TA0043/)
- [RFC 9309: Robots Exclusion Protocol](https://www.rfc-editor.org/rfc/rfc9309)
- [ExifTool by Phil Harvey](https://exiftool.org/)
- [OSINT Framework](https://osintframework.com/)

---

⬅️ [Day 04](../day-04/README.md) | 🏠 [Back to main README](../README.md) | ➡️ [Day 06](../day-06/README.md)

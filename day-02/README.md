# Day 02: Key Under the Mat

![Platform](https://img.shields.io/badge/Platform-TryHackMe-red)
![Event](https://img.shields.io/badge/Event-Advent%20of%20Cyber%202026-green)
![Difficulty](https://img.shields.io/badge/Difficulty-Easy-brightgreen)
![Category](https://img.shields.io/badge/Category-Password%20Security%20%7C%20Authentication-blue)

| | |
|---|---|
| **Room** | Key Under the Mat (Advent of Cyber 2026, Day 2) |
| **Event** | Advent of Cyber 2026 (Day 2 of 24) |
| **Date completed** | `[DD Month 2026]` |
| **Difficulty** | Easy |
| **Time taken** | `[e.g. 40 minutes]` |
| **Topics** | Weak vs strong passwords, attacker techniques, password managers, multi-factor authentication |
| **Tools used** | PassSec (in-browser challenge app), PassVault (password manager simulation) |

---

## 1. Overview

Following Day 1's discovery of a rogue account, the story moves to a second incident: attackers gained access to **SleighTrack**, Wareville's gift-tracking system, through several elf accounts and altered shipment routes. The root cause was simple. The compromised accounts all used passwords that were easy to guess.

The room explains why weak passwords fail, how attackers actually obtain credentials, and which defenses stop them. It then puts these ideas into practice through three short hands-on challenges.

## 2. Objective

- Recognize what makes a password weak or strong
- Understand the main techniques attackers use to obtain or guess passwords
- Build strong passwords using accepted best practices
- Understand how password managers and multi-factor authentication (MFA) reduce risk
- Apply these ideas to realistic scenarios

## 3. Key Concepts

### What makes a password weak

A password is weak when an attacker can guess or find it with little effort. Common patterns include:

| Pattern | Why it fails |
|---|---|
| Common words or sequences (`123456`, `password`) | Appear at the top of every attacker wordlist |
| Keyboard walks (adjacent keys in a row) | Predictable, and included in cracking dictionaries |
| Name plus birth year | Personal details are easy to find or guess |
| Pet or hobby name plus a number | Often visible on social media, and the number add-on is a well-known habit |
| Short length | Fewer possible combinations to try |

### How attackers get passwords

| Technique | How it works |
|---|---|
| **Brute force** | Systematically tries every possible combination of characters |
| **Dictionary attack** | Tries common words, leaked passwords, and predictable variations |
| **OSINT-based guessing** | Uses public information (social media, profiles) to guess personal passwords |
| **Credential stuffing** | Reuses credentials leaked from one service to log in to others |
| **Phishing** | Tricks the user into handing over their password |

### What makes a password strong

- **Length matters most.** Each added character multiplies the number of possibilities, so a long passphrase beats a short complex password.
- **Unpredictability.** Avoid personal details, common patterns, and predictable substitutions.
- **Uniqueness.** One password per account, so a leak in one place does not open every door.

### Password managers

A password manager generates and stores strong, unique passwords so the user only has to remember one: the **master password**. That master password must itself be long and unique, since it protects everything else.

### Multi-factor authentication (MFA)

MFA combines different kinds of proof so that a stolen password alone is not enough:

- **Something you know:** a password or PIN
- **Something you have:** a phone or hardware security key
- **Something you are:** a fingerprint or face scan

## 4. Methodology

The practical part of the room is a small browser app with three challenges. Each one demonstrates a different failure or defense.

### Challenge 1: The Break-In (attack prioritization)

**Concept:** Attackers rarely try everything at once. They rank targets and guesses by how likely each is to succeed and work through the easiest first.

**Approach:**
1. Reviewed the set of candidate passwords and accounts presented in the challenge.
2. Judged each one against the weakness patterns above (length, predictability, common words).
3. Ordered my attempts from most likely to least likely to succeed.

![The Break-In challenge](./screenshots/day02-01-break-in.png)

**Lesson:** The most predictable passwords fall first, which is why removing the obvious weaknesses has such a large effect on overall security.

### Challenge 2: The Stalker's Notebook (OSINT-based guessing)

**Concept:** Personal passwords are often built from information people publish themselves.

**Approach:**
1. Read through the target's public social media posts provided in the challenge.
2. Noted personal details that people commonly use in passwords, such as names, places, dates, and interests.
3. Combined those details into likely password guesses and tested them.

![The Stalker's Notebook challenge](./screenshots/day02-02-stalkers-notebook.png)

**Lesson:** What you post publicly can become an attacker's wordlist. A password built from personal details is only as private as your social media.

### Challenge 3: The Spare Key (credential stuffing and defense)

**Concept:** When the same password is reused across services, one breach exposes all of them.

**Approach:**
1. Identified which accounts shared a reused password.
2. Used the password manager to **generate a new, unique, high-entropy password** for each affected account and applied it.
3. Enabled MFA so that a leaked password on its own would no longer grant access.

![The Spare Key challenge](./screenshots/day02-03-spare-key.png)

**Lesson:** Defense works in layers. Unique passwords limit the blast radius of a breach, and MFA covers the case where a password is stolen anyway.

> Flags and exact answers are intentionally left out of this write-up. The focus here is the method.

## 5. Findings Summary

| Area | Observation | Recommended control |
|---|---|---|
| Weak passwords | Short, predictable, and common | Enforce length and block common passwords |
| Personal details in passwords | Guessable from public posts | Avoid personal information; use random passphrases |
| Password reuse | One leak exposes multiple accounts | Unique password per account via a password manager |
| Single-factor login | Password theft equals account takeover | Require MFA |

## 6. Challenges and Mistakes

- `[Example: I assumed adding symbols made a short password strong, but the room showed length matters more.]`
- `[Example: I overlooked how much I could learn from the target's posts until I reread them carefully.]`
- `[Add your own, since real mistakes make a write-up credible.]`

## 7. Key Takeaways

- **Length beats complexity.** A long passphrase is stronger and easier to remember than a short string of symbols.
- **Never reuse passwords.** Credential stuffing works because people recycle them.
- **Your public footprint is part of your password's attack surface.**
- **A password manager is the practical way to have unique passwords everywhere.** Protect it with a strong master password.
- **MFA turns a stolen password from a breach into an inconvenience.**
- **Security controls work best layered**, not alone.

## 8. Real-World Relevance

Compromised credentials are one of the most common starting points for real breaches. In a SOC or security role, this topic connects directly to enforcing password policies, monitoring for repeated failed logins, detecting credential stuffing patterns, and rolling out MFA across an organization.

**Related MITRE ATT&CK techniques:**

- [T1110: Brute Force](https://attack.mitre.org/techniques/T1110/)
- [T1110.004: Credential Stuffing](https://attack.mitre.org/techniques/T1110/004/)
- [T1078: Valid Accounts](https://attack.mitre.org/techniques/T1078/)
- [T1593.001: Search Open Websites/Domains, Social Media](https://attack.mitre.org/techniques/T1593/001/)

## 9. References

- [TryHackMe Advent of Cyber 2026](https://tryhackme.com/adventofcyber26)
- [NIST SP 800-63B: Digital Identity Guidelines (Authentication)](https://pages.nist.gov/800-63-3/sp800-63b.html)
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
- [Have I Been Pwned](https://haveibeenpwned.com/)

---

⬅️ [Day 01](../day-01/README.md) | 🏠 [Back to main README](../README.md) | ➡️ [Day 03](../day-03/README.md)

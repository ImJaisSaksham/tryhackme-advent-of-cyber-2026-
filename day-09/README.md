# Day 09: Next Door Neighbour

![Platform](https://img.shields.io/badge/Platform-TryHackMe-red)
![Event](https://img.shields.io/badge/Event-Advent%20of%20Cyber%202026-green)
![Difficulty](https://img.shields.io/badge/Difficulty-Easy-brightgreen)
![Category](https://img.shields.io/badge/Category-IDOR%20%7C%20Broken%20Access%20Control-blue)

| | |
|---|---|
| **Room** | Next Door Neighbour (Advent of Cyber 2026, Day 9) |
| **Event** | Advent of Cyber 2026 (Day 9 of 24) |
| **Date completed** | 22/12/2026|
| **Difficulty** | Easy |
| **Time taken** | 30 minutes |
| **Topics** | IDOR, broken access control, authentication vs authorization, account enumeration |
| **Tools used** | Firefox on the AttackBox (no extra tools needed) |

---

## 1. Overview

The GET Bandits have been moving through Wareville's websites, and the Gazette's subscriber portal is the place McSkidy worries about most. Thousands of residents have accounts there, with names, addresses, and payment details stored inside.

Rather than wait to learn what the bandits managed to take, McSkidy logs in with her own subscriber account and tries the first thing an attacker would try. The result shows how a site can have a working login and still leak everyone's data.

## 2. Objective

- Understand what an Insecure Direct Object Reference (IDOR) is and why it happens
- Spot an identifier in a web address that a user can change
- See how changing it can expose another user's private data
- Understand why hiding or disguising the identifier does not fix the problem
- Learn what a correct fix looks like

## 3. Key Concepts

### Authentication versus authorization

| Term | Question it answers | Example |
|---|---|---|
| **Authentication** | Who are you? | Logging in with a username and password |
| **Authorization** | What are you allowed to do or see? | Viewing only your own account |

IDOR is a failure of **authorization**. The site correctly confirms who you are, then fails to check whether you should access the specific thing you asked for.

### What is an IDOR?

A web application often refers to data using an identifier: an account number, an order number, a file name. When the application accepts that identifier from the user and returns the matching record **without checking that the record belongs to that user**, it has an IDOR.

The room explains this with a coat-check analogy. If the attendant hands over whichever coat matches the number you call out, without checking that the ticket is really yours, anyone can ask for a coat that is not theirs. You did not pick a lock or sneak past anyone. You simply asked, and nobody checked.

### Where identifiers hide

- In the **address bar** as part of the URL or a query parameter
- In **form fields**, including hidden ones
- In **cookies** and request headers
- In **API requests and responses**

### Why predictable identifiers make it worse

If identifiers are sequential numbers, an attacker can step through them one by one to enumerate every account. This is called **account enumeration**. Earlier accounts often belong to staff or administrators, so low numbers can be especially valuable.

### Why hiding the number is not a fix

Making the identifier look complicated, by encoding or scrambling it, only hides the problem. If the server still does not verify ownership, anyone who works out the pattern can reach other people's data. Long random identifiers make guessing harder, which is a useful extra layer, but they are **not a substitute** for a proper check.

### The real fix

On every request, the server must confirm that the logged-in user is permitted to access the requested record. That check belongs on the **server side**, tied to the session, and must never depend on what the browser sends.

## 4. Methodology

### Step 1: Start the lab

Started the lab machine and AttackBox, waited for the machine to boot, and opened the subscriber portal in the AttackBox browser.

### Step 2: Log in as myself

Signed in with the account details the room provides for McSkidy and landed on her account page, which showed her subscription details, address, and notes. Everything on it was legitimately hers.

![Portal login](./screenshots/day09-01-portal-login.png)

### Step 3: Study the address bar

Looked closely at the URL after logging in. It contained a numeric identifier that decided which account the page displayed. The page was not showing McSkidy's data because she was logged in as McSkidy, but because the number in the address pointed to her record. That made the number the thing to test.

![Identifier in the URL](./screenshots/day09-02-identifier-in-url.png)

### Step 4: Change the identifier

Edited the number in the address bar and pressed Enter. Another subscriber's account loaded, including their personal details and private notes. No tool, payload, or special skill was needed. This is the whole vulnerability: one changed number and no ownership check.

![Another account displayed](./screenshots/day09-03-other-account.png)

### Step 5: Look for the most valuable account

Reasoning that earlier accounts often belong to staff or administrators, I worked through lower numbers and found an account belonging to a member of the Gazette's own security team, whose notes held the information the room asks for. This shows how enumeration turns a small flaw into targeted access.

![Privileged account notes](./screenshots/day09-04-privileged-account.png)

> Flags, parameter names, personal data, and exact answers are intentionally left out of this write-up, including from screenshots. The focus here is the method.

### Step 6: Complete the room

![Completion](./screenshots/day09-05-completion.png)

## 5. Findings Summary

| Area | Observation | Recommended control |
|---|---|---|
| Access control | The server returned any account without checking ownership | Enforce an authorization check on every request, server side |
| Identifiers | Sequential numbers allowed enumeration | Use long random identifiers as an additional layer |
| Sensitive data | Names, addresses, and notes were exposed to any logged-in user | Apply least privilege and protect private fields |
| Detection | Stepping through IDs creates a clear pattern in logs | Alert on one session requesting many different account IDs |

## 6. Challenges and Mistakes

- `[Example: I first assumed the page needed a tool and overlooked that editing the URL was enough.]`
- `[Example: I changed the number but forgot to press Enter and thought nothing had happened.]`
- `[Add your own, since real mistakes make a write-up credible.]`

## 7. Key Takeaways

- **A login is not authorization.** Knowing who you are is different from knowing what you may see.
- **Never trust identifiers sent by the browser.** The server must verify ownership each time.
- **Predictable IDs invite enumeration.** Random identifiers help but do not replace a check.
- **Obscuring the number is not a fix.** The missing check is the problem.
- **No special tools needed.** The most common web flaws can be found by reading the address bar.
- **Test with your own account.** It is a safe, effective way to find access control bugs.
- **Only test where you have permission.** Viewing other people's data on a real system without authorization is illegal, even if the flaw is trivial.

## 8. Real-World Relevance

IDOR is one of the most commonly reported vulnerability types in bug bounty programs and a frequent cause of real data exposures, because it requires no sophistication to exploit and is easy to miss in development. It falls under **Broken Access Control**, ranked first in the OWASP Top 10. Defenders can catch it through code review, automated and manual access-control testing, and monitoring for a single session requesting many different record IDs in sequence. Because the exposed data is personal, such flaws can also carry legal and regulatory consequences.

**Related references and mappings:**

- OWASP Top 10: A01 Broken Access Control
- [CWE-639: Authorization Bypass Through User-Controlled Key](https://cwe.mitre.org/data/definitions/639.html)
- [MITRE ATT&CK T1190: Exploit Public-Facing Application](https://attack.mitre.org/techniques/T1190/)

## 9. References

- [TryHackMe Advent of Cyber 2026](https://tryhackme.com/adventofcyber26)
- [OWASP Top 10: A01 Broken Access Control](https://owasp.org/Top10/A01_2021-Broken_Access_Control/)
- [OWASP IDOR Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Insecure_Direct_Object_Reference_Prevention_Cheat_Sheet.html)
- [CWE-639](https://cwe.mitre.org/data/definitions/639.html)

---

⬅️ [Day 08](../day-08/README.md) | 🏠 [Back to main README](../README.md) | ➡️ [Day 10](../day-10/README.md)

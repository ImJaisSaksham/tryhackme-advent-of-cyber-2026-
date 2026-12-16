# Day 03: Gone Phishing

![Platform](https://img.shields.io/badge/Platform-TryHackMe-red)
![Event](https://img.shields.io/badge/Event-Advent%20of%20Cyber%202026-green)
![Difficulty](https://img.shields.io/badge/Difficulty-Easy-brightgreen)
![Category](https://img.shields.io/badge/Category-Phishing%20%7C%20Social%20Engineering-blue)

| | |
|---|---|
| **Room** | Gone Phishing (Advent of Cyber 2026, Day 3) |
| **Event** | Advent of Cyber 2026 (Day 3 of 24) |
| **Date completed** | 14/12/2026 |
| **Difficulty** | Easy |
| **Time taken** | 30 minutes] |
| **Topics** | Phishing, social engineering, email analysis, link inspection |
| **Tools used** | Browser-based inbox simulation (no VM or VPN required) |

---

## 1. Overview

McSkidy wakes up to find Wareville completely deserted. The cause turns out to be a single, personalized email that offered every resident a fully paid December off. Everyone believed it, packed up, and left town. Everyone except McSkidy.

This room explains why phishing works so well, teaches a set of warning signs to look for, and then puts the analyst in McSkidy's seat to triage an inbox full of messages and decide which ones are genuine and which are attacks.

## 2. Objective

- Understand what phishing is and why it succeeds against so many people
- Learn the psychological levers attackers use to make emails convincing
- Identify the red flags that give a malicious email away
- Apply a repeatable checking process to a realistic inbox
- Make accurate decisions under pressure without trusting first impressions

## 3. Key Concepts

### Phishing is social engineering

Most attacks target software. Phishing targets **people**. Instead of breaking through a firewall, the attacker persuades someone to hand over access voluntarily by clicking a link, opening an attachment, entering a password, or approving a payment. This makes it a form of **social engineering**, and it works because it bypasses technical defenses entirely.

### Why it works

Attackers rely on psychological levers that push people to act before they think:

| Lever | How it is used |
|---|---|
| **Urgency** | A deadline or threat ("act within 24 hours") discourages careful checking |
| **Authority** | The message appears to come from a boss, HR, IT, or a well-known brand |
| **Reward** | A prize, bonus, or perk that feels too good to ignore |
| **Fear** | Warnings of suspension, blocked accounts, or penalties |
| **Familiarity** | Personalization and normal-looking branding lower suspicion |

Personalization is also why modern phishing is harder to spot than the old, badly written spam emails. Attackers can now generate convincing, tailored messages at scale.

### The five warning signs

The room organizes detection around five things to check on every suspicious message:

| Check | What to look for |
|---|---|
| **1. Sender** | The display name can say anything. Expand it and read the real email address. |
| **2. Domain** | Lookalike domains swap, add, or remove a character, or use a capital "I" in place of a lowercase "l". |
| **3. Links** | The visible text can differ from the real destination. Preview the target before clicking. |
| **4. Greeting and tone** | Generic greetings and unusual wording for the supposed sender are suspicious. |
| **5. Pressure and offer** | Unexpected rewards, deadlines, or threats are classic manipulation. |

### Business Email Compromise (BEC)

A related technique is **CEO or executive fraud**, where an attacker impersonates a senior person to request something urgent like a payment, gift cards, or a "quick favor". Because the request appears to come from authority, employees may comply without verifying.

### Previewing links safely

- **On a desktop:** hover the mouse over the link and read the real destination in the browser's status bar
- **On a phone:** press and hold the link to see the address in a preview

### Verify through a second channel

When a request is unexpected and urgent, do not reply to the message or use the contact details inside it. Confirm it through a **separate, trusted route**, such as calling a number you already have or messaging the person on an internal platform.

## 4. Methodology

The room has two parts: learning tasks that build the checklist, then a practical task where the checklist is applied to a full inbox.

### Step 1: Learn the lures

Worked through the early tasks covering why phishing succeeds and how persuasion levers combine. The key point is that a convincing email rarely uses just one trick. It stacks several.

![Why phishing works](./screenshots/day03-01-why-phishing-works.png)

### Step 2: Build the checklist

Reviewed the five warning signs and turned them into a fixed order of checks so I never rely on gut feeling alone: **sender, domain, link, greeting, pressure**.

![Red flags checklist](./screenshots/day03-02-red-flags.png)

### Step 3: Practice on a sample email

Before the main task, the room walks through a sample message and asks whether it looks legitimate. I used this to test the checklist: expand the sender, inspect the domain character by character, preview the link, then weigh the tone and the offer.

![Sample email analysis](./screenshots/day03-03-sample-email.png)

### Step 4: Triage the Wareville inbox

In the final task, I worked through the full inbox and classified each email as legitimate or phishing. For every message I followed the same routine:

1. Expand the sender and read the actual address, not the display name
2. Compare the domain against the real organization, one character at a time
3. Hover over any link or button to see where it truly leads
4. Check the greeting, the wording, and whether it fits the supposed sender
5. Ask what the email wants me to do, and whether there is pressure to do it quickly

An important detail is that the inbox is not guaranteed to be uniformly malicious. A good analyst treats each message on its own evidence and does not assume every email is an attack, because wrongly blocking a genuine message has a cost too. The task also penalizes wrong decisions, which mirrors the real-world trade-off between missing an attack and creating false alarms.

![Inbox triage](./screenshots/day03-04-inbox-triage.png)

### Step 5: Review the feedback

After each decision, the room explains what the evidence was. I used this to learn which signals I had missed, especially subtle lookalike domains that are easy to read past.

![Completion screen](./screenshots/day03-05-completion.png)

> Flags and exact answers are intentionally left out of this write-up. The focus here is the method.

## 5. Findings Summary

| Area | Observation | Recommended control |
|---|---|---|
| Display names | Easily faked, so not trustworthy on their own | Train users to inspect the real address |
| Lookalike domains | Single-character differences are hard to spot visually | Email filtering, domain monitoring, and careful reading |
| Disguised links | Visible text can hide the real destination | Hover or long-press to preview before clicking |
| Urgency and rewards | Designed to bypass careful thinking | Awareness training and a "pause and verify" habit |
| Executive impersonation | Authority discourages questioning | Out-of-band verification for sensitive requests |

## 6. Challenges and Mistakes

-  I nearly missed a lookalike domain because I read the address quickly instead of character by character.]
- I assumed every email was phishing and lost a life on one that was genuine.]

## 7. Key Takeaways

- **Phishing attacks people, not machines.** The best technical defenses can be bypassed by one convincing message.
- **Pressure is a warning sign.** Urgency, rewards, and threats exist to stop you from checking.
- **Never trust the display name.** Always read the real sender address and domain.
- **Preview links before clicking.** Visible text and destination can be completely different.
- **Use a second channel.** Confirm unexpected requests through a trusted, independent route.
- **Judge each email on its evidence.** Both missed attacks and false alarms carry a cost.

## 8. Real-World Relevance

Phishing remains one of the most common ways attackers get their first foothold in a network, often leading directly to the stolen-credential problems covered on Day 2. In a SOC, the same skills apply to **phishing triage**: reviewing user-reported emails, examining sender infrastructure and headers, extracting and checking links and attachments, and deciding whether to block, quarantine, or escalate. Defenses that complement human judgment include email authentication (SPF, DKIM, DMARC), link and attachment scanning, MFA, and a simple, well-known way for staff to report suspicious messages.

**Related MITRE ATT&CK techniques:**

- [T1566: Phishing](https://attack.mitre.org/techniques/T1566/)
- [T1598: Phishing for Information](https://attack.mitre.org/techniques/T1598/)
- [T1656: Impersonation](https://attack.mitre.org/techniques/T1656/)
- [T1583.001: Acquire Infrastructure, Domains](https://attack.mitre.org/techniques/T1583/001/)

## 9. References

- [TryHackMe Advent of Cyber 2026](https://tryhackme.com/adventofcyber26)
- [CISA: Recognize and Report Phishing](https://www.cisa.gov/secure-our-world/recognize-and-report-phishing)
- [MITRE ATT&CK: Phishing (T1566)](https://attack.mitre.org/techniques/T1566/)

---

⬅️ [Day 02](../day-02/README.md) | 🏠 [Back to main README](../README.md) | ➡️ [Day 04](../day-04/README.md)



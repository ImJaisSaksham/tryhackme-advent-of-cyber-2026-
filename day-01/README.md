# Day 01: Who's Home?

![Platform](https://img.shields.io/badge/Platform-TryHackMe-red)
![Event](https://img.shields.io/badge/Event-Advent%20of%20Cyber%202026-green)
![Difficulty](https://img.shields.io/badge/Difficulty-Easy-brightgreen)
![Category](https://img.shields.io/badge/Category-Blue%20Team%20%7C%20Windows%20Forensics-blue)

| | |
|---|---|
| **Room** | [Who's Home?](https://tryhackme.com/room/useraccounts-aoc2026-cynuneio91) |
| **Event** | Advent of Cyber 2026 (Day 1 of 24) |
| **Date completed** | `[DD Month 2026]` |
| **Difficulty** | Easy |
| **Time taken** | `[e.g. 35 minutes]` |
| **Topics** | Operating systems, user accounts, privilege levels, Windows event logs |
| **Tools used** | Local Users and Groups, Event Viewer |

---

## 1. Overview

Wareville has emptied out for the holidays, yet McSkidy's workstation is showing signs of activity overnight. The workstation runs **ElfOS**, a fictional operating system that behaves like Windows and uses standard Windows event IDs.

The task is to act as the SOC analyst: review the accounts on the machine, work out who has elevated privileges, check who logged in while the town was empty, and disable the account that should not be there.

## 2. Objective

- Understand how operating systems manage user accounts and privilege levels
- Audit local accounts and group memberships
- Use Windows Security logs to build a timeline of logins
- Separate legitimate activity from suspicious activity using context
- Contain the threat by disabling the unauthorized account

## 3. Key Concepts

### Account types and privilege levels

| Account type | What it can do | Security relevance |
|---|---|---|
| **Standard user** | Run applications and manage its own files | Limited damage if compromised |
| **Administrator** | Full control: install software, change settings, create or disable accounts | High-value target for attackers |
| **Built-in accounts** (Administrator, Guest) | Created by the OS | Usually disabled or unused, so unexpected activity on them is a red flag |

### Why accounts matter to attackers

Attackers often do not need to "break in" if they can create a new account, reuse a forgotten one, or quietly add themselves to the Administrators group. These actions give persistent access that looks like normal user activity at a glance. Auditing who has access, what they can do, and when they used it is a core part of incident response and threat hunting.

### Event IDs used in this room

| Event ID | Meaning | Why it is useful |
|---|---|---|
| **4624** | Successful logon | Shows who logged in and when |
| **4720** | A user account was created | Helps spot accounts created outside normal change windows |

### Logon types

The *logon type* inside a 4624 event explains **how** the user logged in. A remote interactive logon (**Type 10**) means someone connected over a remote desktop session, which is unusual on a workstation in an empty office and worth investigating.

## 4. Methodology

> The investigation worked from the broadest view (who has accounts) down to the narrowest (what happened at a specific time).

### Step 1: Establish the timeline

The room gives two anchor points: the town emptied at **18:00 on 30 November**, and McSkidy logged in at **08:00 on 1 December**. Any login between those two times happened while nobody should have been using the workstation. Note that dates in the logs are formatted **DD/MM/YYYY**, which is easy to misread.

### Step 2: Audit local accounts

Opened **Local Users and Groups** and listed every account on the workstation. For each one I checked:

- Whether the account is enabled or disabled
- Which groups it belongs to (the **Member Of** tab)
- Whether the name matches a known resident or staff member

![Local users list](./screenshots/01-local-users.png)

### Step 3: Identify privileged accounts

Checked the **Administrators** group to see who holds elevated rights. Privileged accounts deserve extra scrutiny because compromising one gives an attacker control of the whole machine.

![Administrators group](./screenshots/02-administrators-group.png)

### Step 4: Review overnight logins in Event Viewer

Opened **Event Viewer → Windows Logs → Security** and filtered on **Event ID 4624** (successful logon). I then narrowed the results to the window between 18:00 on 30 November and 08:00 on 1 December.

For each event in that window I recorded:

- The account name
- The time of the logon
- The logon type

![Filtered 4624 events](./screenshots/03-event-4624-filter.png)

### Step 5: Validate against business context

Technical data alone does not prove malicious intent, so I cross-checked it against the context the room provides about each resident (who was away, who is on the IT team, and what each person's role would justify). An account that logs in at an odd hour, remotely, and has no legitimate reason to be active does not fit the picture.

### Step 6: Trace the account's origin

Using the account-creation event and the Administrators group membership, I confirmed how the suspicious account came to exist and that it held more privileges than it should. This step connects the login to the root cause rather than treating it as an isolated event.

![Account creation evidence](./screenshots/04-account-creation.png)

### Step 7: Contain the threat

Disabled the unauthorized account from **Local Users and Groups** by ticking **Account is disabled** in its properties. Disabling is preferred over deleting during an investigation because it stops access while preserving the account as evidence.

![Account disabled](./screenshots/05-account-disabled.png)

## 5. Findings Summary

| Question | Finding |
|---|---|
| Was there unexpected activity while the town was empty? | Yes, a remote logon during the overnight window |
| Did the account belong to a legitimate resident? | No, it did not match the expected context |
| Was it privileged? | Yes, it had administrative rights it should not have had |
| Was the account created recently? | Yes, shortly before the incident, outside normal activity |
| Action taken | Account disabled |

> Flags and exact answers are intentionally left out of this write-up. The focus here is the method.

## 6. Challenges and Mistakes

- `[Example: I first read the date format as MM/DD/YYYY and filtered the wrong time window.]`
- `[Example: I tried to review every event instead of filtering by Event ID, which wasted time.]`
- `[Add your own, since real mistakes make a write-up credible.]`

## 7. Key Takeaways

- **Accounts are an attack surface.** New, unexpected, or over-privileged accounts are a common persistence technique.
- **Context matters as much as data.** A login is only suspicious when compared to what is expected for that person and time.
- **Filtering saves time.** Narrowing logs by event ID and time window turns thousands of entries into a handful.
- **Contain first, delete later.** Disabling an account stops access while keeping evidence intact.
- **Logon type tells a story.** The same event ID can mean very different things depending on how the logon happened.

## 8. Real-World Relevance

The same workflow applies to genuine SOC work: reviewing privileged group membership, monitoring account creation (4720), and investigating off-hours remote logons are standard detections in most enterprise environments.

**MITRE ATT&CK techniques related to this scenario:**

- [T1136: Create Account](https://attack.mitre.org/techniques/T1136/)
- [T1078: Valid Accounts](https://attack.mitre.org/techniques/T1078/)
- [T1021.001: Remote Services, Remote Desktop Protocol](https://attack.mitre.org/techniques/T1021/001/)

## 9. References

- [TryHackMe: Who's Home?](https://tryhackme.com/room/useraccounts-aoc2026-cynuneio91)
- [Microsoft: Event 4624, An account was successfully logged on](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/auditing/event-4624)
- [Microsoft: Event 4720, A user account was created](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/auditing/event-4720)

---

⬅️ [Back to main README](../README.md) | ➡️ [Day 02](../day-02/README.md)

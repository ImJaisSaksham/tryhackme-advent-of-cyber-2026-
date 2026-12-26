# Day 10: Let Myself In

![Platform](https://img.shields.io/badge/Platform-TryHackMe-red)
![Event](https://img.shields.io/badge/Event-Advent%20of%20Cyber%202026-green)
![Difficulty](https://img.shields.io/badge/Difficulty-Easy-brightgreen)
![Category](https://img.shields.io/badge/Category-SQL%20Injection%20%7C%20Authentication%20Bypass-blue)

| | |
|---|---|
| **Room** | Let Myself In (Advent of Cyber 2026, Day 10) |
| **Event** | Advent of Cyber 2026 (Day 10 of 24) |
| **Date completed** | 22/12/2026 |
| **Difficulty** | Easy |
| **Time taken** |  30 minutes |
| **Topics** | SQL injection, authentication bypass, parameterised queries |
| **Tools used** | Browser-based lab app (no VM or VPN required) |

---

## 1. Overview

The GET Bandits' signature has turned up on the **Bank of Wareville** admin portal. McSkidy, leading the SOC, uses the same technique the bandits favour to slip past a login form without knowing any password, so she can see exactly what they did and how to stop it.

The room explains how a login form talks to a database, shows how a small flaw in that conversation lets an attacker rewrite the question being asked, and finishes with the correct fix.

## 2. Objective

- Understand how a login form checks credentials against a database
- Understand what SQL injection is and why it happens
- Explain what an authentication bypass is
- Perform a login bypass in a safe lab environment
- Understand how parameterised queries prevent the attack

## 3. Key Concepts

### How a login works behind the scenes

A website stores users in a database. When someone logs in, the application builds a **SQL query** that asks the database whether a matching user exists. A vulnerable application builds that query by pasting the typed text directly into the command:

```sql
SELECT * FROM users WHERE username = '<typed username>' AND password = '<typed password>';
```

If a row comes back, the application decides the login is valid.

### What is SQL injection?

SQL injection (SQLi) happens when user input is treated as **part of the SQL command** instead of as plain data. Because the input is pasted straight into the query, a user can type characters that change what the command means. The database cannot tell which parts the developer wrote and which parts the user supplied.

### The three ideas behind a login bypass

| Idea | What it does |
|---|---|
| **Breaking out of the string** | A single quote closes the text value early, so what follows is read as SQL rather than as a name |
| **Always-true condition (tautology)** | Adding a condition that is always true makes the whole check pass, regardless of the real username or password |
| **SQL comments** | Comment characters make the database ignore the rest of the query, which removes the password check entirely |

Combined, these let an attacker turn "find the user with this exact name and password" into "find any user at all". The application sees a row returned and treats the visitor as authenticated.

### What is an authentication bypass?

An **authentication bypass** is any technique that gets a user past a login without valid credentials. SQL injection is one of the most famous ways to do it, but it is far from the only one.

### The fix: parameterised queries

Instead of building the command out of user text, a **parameterised query** (also called a prepared statement) sends the SQL structure and the user's values **separately**:

```python
# Vulnerable: input becomes part of the command
query = "SELECT * FROM users WHERE username = '" + username + "'"

# Safer: input is passed as data, never as SQL
query = "SELECT * FROM users WHERE username = %s"
cursor.execute(query, (username,))
```

The database treats the value strictly as data, so quotes and SQL keywords typed by a user lose their special meaning. Simply "escaping" quotes is considered a weaker and error-prone approach.

### Defence in depth

| Layer | Purpose |
|---|---|
| Parameterised queries | Remove the vulnerability at its source |
| Input validation | Reject clearly invalid input as a secondary measure |
| Least-privilege database account | Limit damage if something goes wrong |
| Hashed passwords | Never compare or store plain-text passwords |
| Generic error messages | Avoid leaking database details |
| Web application firewall and monitoring | Detect and block attempts |

## 4. Methodology

### Step 1: Understand the target

Read the room's introduction on how the GET Bandits operate and how the portal handles logins. Before touching the form, the important step was picturing the query running behind it and finding where my input would end up.

![Login form](./screenshots/day10-01-login-form.png)

### Step 2: Identify the injection point

The login form has two fields, and both feed the query. I chose the username field because it sits at the start of the check, which makes it the easiest place to break out and neutralize the rest of the query.

### Step 3: Craft the input

Built an input that did three things in order: closed the text value, added a condition that is always true, and commented out the remainder of the query so the password comparison was never evaluated. For the password field, any dummy value was enough because that part of the check no longer mattered.

![Submitting the input](./screenshots/day10-02-submit-input.png)

### Step 4: Confirm the bypass

Submitted the form and landed on the admin dashboard without having a valid password. The application received rows from the database, assumed the credentials were correct, and let me in. The dashboard also displayed a log of the bandits' earlier activity against other Wareville systems, which shows how a single technique had been reused across several targets.

![Admin dashboard](./screenshots/day10-03-dashboard.png)

### Step 5: Study the fix

Finished the room by reviewing how a parameterised query changes the outcome: the same input is now treated as a harmless piece of text and the login simply fails.

![Parameterised query fix](./screenshots/day10-04-parameterised-fix.png)

> Flags, exact payloads, and exact answers are intentionally left out of this write-up, including from screenshots. The focus here is the method.

### Step 6: Complete the room

![Completion](./screenshots/day10-05-completion.png)

## 5. Findings Summary

| Area | Observation | Recommended control |
|---|---|---|
| Login form | User input was inserted directly into a SQL query | Use parameterised queries everywhere |
| Authentication logic | A returned row was treated as proof of a valid login | Verify the specific credentials and compare password hashes |
| Visibility | The attack is a single request, but leaves distinct traces | Log and alert on SQL syntax characters in login fields |
| Reuse across targets | The same technique worked on multiple portals | Fix the pattern across the codebase, not just one page |

## 6. Challenges and Mistakes

- `[Example: I forgot that the comment characters need a space after them in some databases, so my first attempt returned an error.]`
- `[Example: I tried the password field first and did not understand why it had no effect.]`
- `[Add your own, since real mistakes make a write-up credible.]`

## 7. Key Takeaways

- **Input must never become code.** SQL injection exists because data and commands get mixed.
- **A returned row is not proof of identity.** The application's logic must verify the actual credentials.
- **Parameterised queries are the correct fix.** Escaping is fragile.
- **A single flaw can be reused.** Attackers repeat what works across many sites.
- **Errors can leak information.** Generic messages are safer.
- **Think like both sides.** Understanding the attack is what makes the defence make sense.
- **Only test where you have permission.** Attempting this on a real system without authorization is illegal.

## 8. Real-World Relevance

SQL injection has been a leading cause of major data breaches for over two decades, and it remains in the OWASP Top 10 under **Injection**. For defenders, it shows up in web server and WAF logs as unusual quotes, SQL keywords, and comment sequences in form fields and URL parameters. Detection rules for these patterns, together with code reviews, static analysis, and automated testing, are standard in SOC and application security work. The real remedy is fixing the code, and that is why developers and analysts both need to understand the pattern.

**Related references and mappings:**

- OWASP Top 10: A03 Injection
- [CWE-89: SQL Injection](https://cwe.mitre.org/data/definitions/89.html)
- [MITRE ATT&CK T1190: Exploit Public-Facing Application](https://attack.mitre.org/techniques/T1190/)

## 9. References

- [TryHackMe Advent of Cyber 2026](https://tryhackme.com/adventofcyber26)
- [OWASP Top 10: A03 Injection](https://owasp.org/Top10/A03_2021-Injection/)
- [OWASP SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html)
- [OWASP Query Parameterization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Query_Parameterization_Cheat_Sheet.html)

---

⬅️ [Day 09](../day-09/README.md) | 🏠 [Back to main README](../README.md) | ➡️ [Day 11](../day-11/README.md)

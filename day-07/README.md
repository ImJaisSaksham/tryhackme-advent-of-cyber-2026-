# Day 07: Home (Page) Alone

![Platform](https://img.shields.io/badge/Platform-TryHackMe-red)
![Event](https://img.shields.io/badge/Event-Advent%20of%20Cyber%202026-green)
![Difficulty](https://img.shields.io/badge/Difficulty-Easy-brightgreen)
![Category](https://img.shields.io/badge/Category-Web%20Fundamentals%20%7C%20Phishing%20Analysis-blue)

| | |
|---|---|
| **Room** | Home (Page) Alone (Advent of Cyber 2026, Day 7) |
| **Event** | Advent of Cyber 2026 (Day 7 of 24) |
| **Date completed** | 20/122026 |
| **Difficulty** | Easy |
| **Time taken** |  37 minutes|
| **Topics** | HTML, CSS, JavaScript, DNS, HTTP requests and responses, phishing page analysis |
| **Tools used** | Browser-based training site with three views: the page, its code, and its request (no VM or VPN required) |

---

## 1. Overview

Over the past few days, the investigation has moved along a chain: the phishing email (Day 3), the public information that made it convincing (Day 5), and the AI that wrote it (Day 6). Today McSkidy follows the link inside that email to see where it actually leads.

The link opens a festive "holiday gift portal" that asks residents for personal details and, in a prominent box, their **system password**. To understand how such a page works and how it reaches a victim's screen, this room teaches the fundamentals of the web: how a page is built, how a browser finds a server, and what a browser and server say to each other.

## 2. Objective

- Understand the three building blocks of a web page
- See the difference between what a visitor sees and what the code contains
- Understand how a domain name becomes a connection to a server
- Read the key parts of an HTTP request and response
- Use that knowledge to judge whether a web page is trustworthy

## 3. Key Concepts

### The three building blocks of a web page

| Language | Role | Analogy |
|---|---|---|
| **HTML** | Defines the **structure** and content using tags | The skeleton |
| **CSS** | Controls the **appearance**: colours, fonts, layout | The clothing and decoration |
| **JavaScript** | Adds **behaviour and interactivity**, such as animations and updating content without reloading | The muscles |

The same content can look completely different with different CSS. This is why attackers can copy a real organization's look and feel so easily: styling is just a file that can be reused.

### What a visitor sees versus what the browser receives

The visible page is only the end result. Behind it is source code that anyone can read in the browser. For an analyst, the code often says more than the page: where a form sends its data, what fields it collects, and which external resources it loads.

### From domain name to server: DNS

Computers connect to **IP addresses**, not names. The **Domain Name System (DNS)** translates a name like `example.com` into an address:

1. The browser asks a **DNS resolver** for the IP address of the domain.
2. The resolver replies with the address.
3. The browser connects to that address.
4. The browser sends an HTTP request.

For defenders, DNS is valuable. Looking up a suspicious domain shows where it points, and blocking or monitoring that domain can stop users from reaching it.

### HTTP: the conversation between browser and server

**A request** from the browser includes:

| Part | Meaning |
|---|---|
| **Method** | The action requested. `GET` retrieves a page; `POST` submits data, such as a filled-in form |
| **Path** | The specific page or resource being asked for |
| **Host header** | The domain the browser wants, which allows one server to host many sites |
| **User-Agent header** | Identifies the browser and operating system making the request |

**A response** from the server includes:

| Part | Meaning |
|---|---|
| **Status code** | The outcome. Codes beginning with 2 mean success, 3 redirection, 4 a client-side error, and 5 a server-side error |
| **Content-Type header** | Tells the browser what kind of data follows, such as an HTML page |
| **Body** | The content itself |

### Reading a page critically

A page can look polished and still be malicious. Questions to ask:

- Does the domain match the organization it claims to be?
- Is the page asking for information it has no reason to need?
- Would a legitimate service ever ask for a **password** in a form like this?

## 4. Methodology

The room is an interactive training site. A single phishing page is shown from three angles, using tabs.

### Step 1: View the page as a victim would

Opened the site and viewed the rendered page first. It looked friendly and professional: a seasonal portal collecting name, team, tools used, and, in a highlighted box, a current system password. The design was built to lower suspicion.

![The page a victim sees](./screenshots/day07-01-phishing-page.png)

### Step 2: View the page as a developer would

Switched to the code view to see how the same page is built. Matching each part of the source to the three building blocks made it clear which language handles structure, which handles looks, and which handles behaviour. The room also includes a small demo page to practice reading the code and spotting the values it sets.

![Page source code](./screenshots/day07-02-source-code.png)

### Step 3: Follow the DNS lookup

Opened the request view and followed what happens before any page content arrives. The browser resolves the domain name to an IP address, which is the first thing a defender would look up when investigating a suspicious domain.

![DNS lookup](./screenshots/day07-03-dns-lookup.png)

### Step 4: Read the HTTP request and response

Examined the request the browser sent and the response the server returned, noting the method, the Host header, the User-Agent, and the status code. These details are what appear in web server and proxy logs when an analyst reconstructs who visited a malicious page.

![HTTP request and response](./screenshots/day07-04-http-request.png)

### Step 5: Put it together

Combining the views: the page looks legitimate, its code reveals what it collects, DNS reveals where it is hosted, and the HTTP traffic shows how a victim's browser communicates with it. Each view answers a different investigative question.

> Flags, IP addresses, header values, and exact answers are intentionally left out of this write-up, including from screenshots. The focus here is the method.

### Step 6: Complete the room

![Completion](./screenshots/day07-05-completion.png)

## 5. Findings Summary

| Area | Observation | Recommended control |
|---|---|---|
| Page design | Convincing branding and festive styling | Do not judge a page by appearance; check the domain |
| Form content | A system password requested in a "gift" form | No legitimate service collects passwords this way; train users to refuse |
| DNS | The domain resolved to an attacker-controlled address | Block and sinkhole malicious domains; monitor DNS logs |
| HTTP logs | Request details record who visited and when | Search proxy and web logs to find every affected user |

## 6. Challenges and Mistakes

- `[Example: I mixed up which language controls appearance and which controls behaviour until I matched each part of the code to the page.]`
- `[Example: I overlooked a detail in the request view and had to go back and read it again.]`
- `[Add your own, since real mistakes make a write-up credible.]`

## 7. Key Takeaways

- **HTML builds the structure, CSS the appearance, JavaScript the behaviour.**
- **Appearance is easy to copy.** A convincing look proves nothing about trustworthiness.
- **View the source.** The code shows what a page really does with your data.
- **DNS is an investigative starting point.** Resolving a domain leads to the server behind it.
- **HTTP logs tell the story.** Method, host, user agent, and status code let an analyst rebuild a visit.
- **Ask what the page is asking for.** A request for a password out of the blue is a red flag on its own.
- **Web fundamentals underpin almost everything in web security.** Later topics build directly on this.

## 8. Real-World Relevance

When a phishing link is reported, analysts examine the page's source, look up the domain and its hosting, and search web proxy and DNS logs for anyone who connected. That is how they scope an incident, block the infrastructure, and reset credentials for victims. Understanding HTTP and DNS is also the foundation for web application testing, where tools such as Burp Suite intercept and modify exactly these requests and responses.

**Related MITRE ATT&CK techniques:**

- [T1566.002: Phishing, Spearphishing Link](https://attack.mitre.org/techniques/T1566/002/)
- [T1598.003: Phishing for Information, Spearphishing Link](https://attack.mitre.org/techniques/T1598/003/)
- [T1204.001: User Execution, Malicious Link](https://attack.mitre.org/techniques/T1204/001/)
- [T1583.001: Acquire Infrastructure, Domains](https://attack.mitre.org/techniques/T1583/001/)

## 9. References

- [TryHackMe Advent of Cyber 2026](https://tryhackme.com/adventofcyber26)
- [MDN: An overview of HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP/Overview)
- [MDN: HTTP response status codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status)
- [Cloudflare: What is DNS?](https://www.cloudflare.com/learning/dns/what-is-dns/)

---

⬅️ [Day 06](../day-06/README.md) | 🏠 [Back to main README](../README.md) | ➡️ [Day 08](../day-08/README.md)

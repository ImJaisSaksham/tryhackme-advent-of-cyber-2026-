# Day 06: hLLM Alone

![Platform](https://img.shields.io/badge/Platform-TryHackMe-red)
![Event](https://img.shields.io/badge/Event-Advent%20of%20Cyber%202026-green)
![Difficulty](https://img.shields.io/badge/Difficulty-Easy-brightgreen)
![Category](https://img.shields.io/badge/Category-AI%20Security%20%7C%20LLM%20Fundamentals-blue)

| | |
|---|---|
| **Room** | hLLM Alone (Advent of Cyber 2026, Day 6) |
| **Event** | Advent of Cyber 2026 (Day 6 of 24) |
| **Date completed** | 19/122026 |
| **Difficulty** | Easy |
| **Time taken** | 30 minutes] |
| **Topics** | Large language models, next-token prediction, hallucination, AI-assisted email analysis, AI for security research |
| **Tools used** | ELF and AIDE (in-browser AI agents; no VM or VPN required) |

---

## 1. Overview

Across Days 3 and 5, Wareville was emptied by a phishing campaign in which every email was personalized by name, role, and manager. McSkidy is convinced no human wrote them. The volume was too high and the personalization too precise.

This room steps back from the email itself and asks what produced it. It explains how large language models (LLMs) generate text, then shows how the same technology can help defenders analyze suspicious emails and research security topics, along with the important limitations to keep in mind.

## 2. Objective

- Explain in simple terms how an LLM generates text
- Understand next-token prediction
- Recognize why LLMs sometimes produce confident but wrong answers
- Use an AI assistant to help analyze a suspicious email
- Use an AI assistant for security research
- Understand why AI output must be verified by a human

## 3. Key Concepts

### How an LLM generates text

An LLM does not "understand" a request the way a person does. It generates text through **next-token prediction**:

1. It reads everything written so far.
2. It predicts the most probable next **token** (roughly a word or part of a word).
3. It appends that token and reads the whole text again.
4. It repeats this until the response is complete.

This explains how an attacker could generate hundreds of convincing, personalized emails. Feed in a name, role, and manager, and the model produces text that matches the pattern of thousands of real professional messages.

### Why LLMs make mistakes

Because the model is predicting plausible text rather than checking facts, it can produce output that **sounds correct but is wrong**. This is called a **hallucination**. The confident tone gives no indication of accuracy.

### LLMs on both sides of security

| Side | Use |
|---|---|
| **Attackers** | Generate polished, personalized phishing at scale; remove the spelling and grammar mistakes that used to give scams away |
| **Defenders** | Summarize alerts, analyze emails and scripts, speed up research, and explain unfamiliar technology |

### Limits to remember

| Limitation | Implication |
|---|---|
| Can state wrong information confidently | Verify claims against the original source |
| Works only with what it is given | Poor or incomplete input gives poor output |
| Cannot take responsibility for decisions | A human analyst must make the final call |
| May process sensitive data externally | Be careful about what you paste into AI tools |

## 4. Methodology

This room uses two AI agents inside the browser instead of a lab VM: **ELF** (Everyday Language Friend) for learning how LLMs work, and **AIDE** (AI Investigation and Detection Engine) for investigation tasks.

### Step 1: Open the agent panel

Opened the agent panel from the task and confirmed which agent was active for each part of the room.

![Agent panel](./screenshots/day06-01-agent-panel.png)

### Step 2: Learn how LLMs work with ELF

Asked ELF to explain how next-token prediction works and read the full explanation, not just the headline. The explanation connects directly to the earlier story: it shows how an attacker could produce a convincing, personalized email for every resident without writing any of them.

![ELF explanation](./screenshots/day06-02-elf-explanation.png)

### Step 3: Analyze the phishing email with AIDE

Provided the campaign email to AIDE and asked for an assessment. It flagged several suspicious elements, including the link destination and the sender address. I noted the specific indicators it reported so I could check them myself.

![AIDE email analysis](./screenshots/day06-03-aide-analysis.png)

### Step 4: Verify the AI's verdict

Rather than accepting the result at face value, I compared each claim against the email itself: the real sender domain character by character, and the actual link destination. This applies the Day 3 checklist to the AI's conclusions and keeps a human in control of the decision.

![Verification against the email](./screenshots/day06-04-verification.png)

### Step 5: Use AI for security research

In the final part, I used the AI assistant to research how to secure a network-connected sensor. I asked follow-up questions to go deeper and worked through the recommended configuration steps. This shows the value of AI as a fast research partner, provided each recommendation is checked and applied deliberately.

![Security research](./screenshots/day06-05-security-research.png)

> Flags, URLs, and exact answers are intentionally left out of this write-up, including from screenshots. The focus here is the method.

### Step 6: Complete the room

![Completion](./screenshots/day06-06-completion.png)

## 5. Findings Summary

| Area | Observation | Recommended control |
|---|---|---|
| AI-generated phishing | Personalization at scale removes the old warning signs | Rely on technical checks (sender, domain, link) rather than writing quality |
| LLM accuracy | Output can be fluent but wrong | Verify AI conclusions against the source |
| AI-assisted analysis | Useful for quick triage and pointing to indicators | Keep a human analyst responsible for the verdict |
| AI-assisted research | Speeds up learning and configuration guidance | Cross-check with official documentation |

## 6. Challenges and Mistakes

- `[Example: I accepted the first AI answer without checking it and had to go back to verify the details.]`
- `[Example: My first question to the agent was too vague, and a more specific follow-up gave a far better answer.]`
- `[Add your own, since real mistakes make a write-up credible.]`

## 7. Key Takeaways

- **LLMs predict, they do not understand.** Each response is built one token at a time.
- **Fluent does not mean correct.** Hallucinations are written in the same confident tone as facts.
- **AI lowers the cost of convincing phishing.** Bad grammar is no longer a reliable warning sign.
- **AI is a strong assistant for defenders.** It speeds up triage and research.
- **Always verify.** Check the AI's claims against the original evidence.
- **Humans make the final decision.** AI supports the analyst and does not replace them.
- **Mind your data.** Do not paste sensitive or confidential information into AI tools without approval.

## 8. Real-World Relevance

SOC teams are increasingly using AI to summarize alerts, explain suspicious scripts, and triage reported phishing, while attackers use the same tools to scale social engineering. The skill that matters is working with the tool well: asking precise questions, checking its output, and keeping accountability with the analyst. Organizations also need policies on what data may be shared with AI services and on how AI-assisted findings are validated before action is taken.

**Related MITRE ATT&CK techniques:**

- [T1566: Phishing](https://attack.mitre.org/techniques/T1566/)
- [T1656: Impersonation](https://attack.mitre.org/techniques/T1656/)
- [T1583.001: Acquire Infrastructure, Domains](https://attack.mitre.org/techniques/T1583/001/)

## 9. References

- [TryHackMe Advent of Cyber 2026](https://tryhackme.com/adventofcyber26)
- [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/)
- [MITRE ATLAS: Adversarial Threat Landscape for AI Systems](https://atlas.mitre.org/)
- [CISA: Recognize and Report Phishing](https://www.cisa.gov/secure-our-world/recognize-and-report-phishing)

---

⬅️ [Day 05](../day-05/README.md) | 🏠 [Back to main README](../README.md) | ➡️ [Day 07](../day-07/README.md)

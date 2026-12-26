# Hacking Methodology

My personal pentest process — authorized labs (HTB) only.

**The one question, at every phase:**
> What here is weaker than it should be, and what does that weakness give me access to?

## Phases
| # | Phase | Core question |
|---|-------|---------------|
| 1 | [Recon](01-reconnaissance.md) | What's exposed, and what's unusual? |
| 2 | [Enumeration](02-enumeration.md) | What is each service, and which version? |
| 3 | [Exploitation](03-exploitation.md) | How do I go from "I can see it" to "I can run something"? |
| 4 | [Privilege escalation](04-privilege-escalation.md) | What runs with more power than me, and what's the *bridge*? |
| 5 | [Post-exploitation](05-post-exploitation.md) | What did this access unlock? |

Every target gets a copy of [`templates/target-notes.md`](templates/target-notes.md).

## How to read this repo
Each phase splits into two lists:

- **✓ Can do** — I've used it on a real lab box and can explain it cold.
- **→ Learn next** — on my radar, not yet earned. No notes here on purpose; I fill them in *after* I've used it and can explain it in my own words.

A technique moves from *Learn next* to *Can do* only when I've done it myself, not when I've read about it.

## Current focus order
1. **Applying exploits** — finding CVEs is fine; knowing *where/how* to fire them is the gap.
2. **Privesc as a repeatable skill** — my #1 weak spot. Misconfigs first, exploits last.
3. **Burp / sqlmap / hydra** — fluency, so mechanics cost zero thought.
4. **Active Directory** — once the home lab is up.
5. **Networking fundamentals** — CCNA in progress; understand every layer.

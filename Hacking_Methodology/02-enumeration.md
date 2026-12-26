# 2 — Enumeration

**Core question:** what is each service, exactly, and what does it let me talk to?

## ✓ Can do
- **Web fingerprinting** — Wappalyzer / whatweb to get the stack, then look up the named product + version.
- **Directory & content discovery** — gobuster for hidden paths and files.
- **SMB** — list shares, test null/anonymous sessions (owned a box via `smbclient` as Administrator with a blank password).
- **MSSQL** — log in with impacket's `mssqlclient.py`, enable `xp_cmdshell` for command execution (Archetype).
- **App-specific enum** — harvest usernames, pull the product version, map it to a known CVE (ZoneMinder, Magento, Jenkins).

## → Learn next
- **Burp Suite workflow** — proxy → site map → Repeater (manual tampering) → Intruder (fuzzing). Biggest single tooling gap.
- **Active Directory enumeration** — BloodHound collection + reading attack paths; enumerating users/groups. *Blocked on getting my AD home lab running.*
- **WinRM / RPC / Redis / other service enum** — know the one or two things to check on each before moving on.

## The skill to drill
Reading enum output *decisively* — which highlighted line is a real lead vs. noise — instead of waiting for something to jump out.

**Rating (1–5):** ___

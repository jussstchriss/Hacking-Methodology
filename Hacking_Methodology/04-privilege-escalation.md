# 4 — Privilege Escalation

**Core question:** what runs with *more power than me*, and what is the **BRIDGE** that makes it run *my* code / as that account?

**My rule (earned the hard way):** check misconfigurations first, exploits last. For every finding, say the bridge out loud before moving on. **No bridge = not a path yet.**

## First moves (both OSes)
- Identity first: `whoami /priv` + `/groups` (Windows) or `id` (Linux).
- Run the enum script (winPEAS / linPEAS) and actually *read* it. (usually won't run these scripts irl because of IDS)
- Hunt config, source, and script files for secrets — including web dirs: `grep -rni password www 2>/dev/null`.

## ✓ Can do — Linux
- **linPEAS triage** — run it and act on flagged items.
- **SUID + PATH hijack** — SUID binary that calls another command by name → hijack `PATH` (Oopsie bugtracker).
- **Capabilities** — spotted `CAP_NET_RAW`, used tcpdump to sniff the Docker bridge and caught cleartext creds (CCTV).
- **Creds in config/source → lateral `su`** — reuse found passwords to become another user.
- **GTFOBins** — cross-reference any SUID binary / sudo entry for an escalation primitive.

## ✓ Can do — Windows
- **winPEAS triage.**
- **MySQL UDF chain** — hardcoded DB root creds in source → local MySQL as root → `lib_mysqludf_sys` `sys_eval` → commands as `NT AUTHORITY\SYSTEM` (Airways).
- **Credential-store signposts** — tell a real cred store from Edge's weak-password dictionary; UEV `RoamingCredentialSettings.xml` points to the DPAPI folders.

## → Learn next
- **Token-privilege abuse** — `SeImpersonate` → potato-family. Know *why* it works, not just the binary to run.
- **Service misconfigs** — unquoted service paths, weak service permissions (accesschk), autoruns, `AlwaysInstallElevated`.
- **Scheduled tasks / cron** — writable script run by a higher-priv account; the classic bridge.
- **Kernel exploits** — when to reach for one and how to confirm the target is vulnerable first.
- **Turn each of these into a `vector → bridge` pair** in my own words as I learn it. That list *is* the skill.

## The core drill
Most privesc struggle isn't *spotting* the vector — it's *weaponizing* it. Build the personal vector→bridge list and the gap closes.

**Rating (1–5):** ___

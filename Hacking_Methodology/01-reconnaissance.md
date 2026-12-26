# 1 — Reconnaissance

**Core question:** what's exposed, and what's *unusual*? Chase the odd service, not the obvious one.

## ✓ Can do
- **Full TCP port scan with nmap**, then targeted service/version + default-script scan on the open ports.
- **Service/version identification** — read the version, then ask "known issues? default creds? exposed panel?"
- **Virtual-host routing** — when HTTP doesn't redirect, add the hostname to `/etc/hosts` and retry (caught this on CCTV/ZoneMinder).

## → Learn next
- **UDP scanning** — top ports; which services live on UDP and why they get skipped.
- **Subdomain / vhost brute-forcing** — ffuf/gobuster against `FUZZ.<domain>` and the `Host:` header.
- **Passive recon / OSINT** — crt.sh certificate transparency, WHOIS/DNS, Wayback for old endpoints. (Barely touch this; HTB rarely needs it, real engagements do.)

## Watch for (my failure modes)
- Stopping at the first open port.
- Skipping the version/default-cred check on a service I recognize.
- Ignoring a weird high port because it looks unfamiliar — that's usually the way in.

**Rating (1–5):** ___

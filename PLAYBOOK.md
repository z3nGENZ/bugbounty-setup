# Bug Bounty Playbook — k3rex

## Golden rules
1. **Scope only.** If it is not listed in the program brief, it is off limits —
   including unlisted subdomains.
2. Check the brief for **scanner bans / rate limits** before running anything automated.
3. Default rate limit: **50 req/s max**, gentler when the brief asks.
4. Prove impact with **my own accounts only** (e.g. IDOR = my object IDs vs my second
   test account). Stop at proof — no data destruction, no other users' data.
5. Every program gets the mandatory headers it asks for (see target notes).

## Workflow
1. Read the brief twice; write the scope into `targets/<program>.md`.
2. Recon (in-scope hosts only): subfinder -> httpx -> nuclei (safe templates) -> ffuf
   with SecLists wordlists.
3. Manual testing on the focus areas from the brief.
4. Report with the template below; one vulnerability per report.

## Report template
- **Title:** [Component] — [Bug class] — [Impact in one line]
- **Severity:** (program's scale) + CVSS estimate
- **Steps to reproduce:** numbered, with exact requests
- **Evidence:** screenshots / redacted responses
- **Impact:** what an attacker gains, honestly bounded
- **Fix suggestion:** one or two lines

## Toolkit
nuclei, ffuf, subfinder, httpx, nmap + SecLists. Keep versions noted per engagement.

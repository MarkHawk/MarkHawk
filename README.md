# Mark Hawkings

I solve production problems: failing logins and SSO, integrations that misbehave, systems that need understanding quickly under pressure. My background is enterprise infrastructure across financial services, broadcasting and the public sector. My current work is identity and access management (SAML, OIDC, MFA, RADIUS, LDAP).

Most of that work is with customers. I get a quick picture of how their environment fits together, explain what is going wrong in terms that make sense to them, and stay with it until it is fixed.

Alongside support I've delivered project work. At BBC News I rolled out the OpenMedia newsroom platform to over 50 sites worldwide, and my PowerShell automation cut each site's build from a month to six hours. Through Computacenter I worked on migrations and upgrades for clients in finance, insurance and the public sector.

I build tools to reproduce problems, automate the repetitive parts of support, and put AI to practical use. During a certificate expiry that affected tens of thousands of customers, I wrote a prompt that turned each customer's setup and errors into remediation steps they could follow themselves. I use AI-assisted tooling (Claude Code) and experiment with local LLMs.

**Featured**

**Start here:** [Walkthrough: from ticket to fix, with every tool](https://github.com/MarkHawk/identity-lab/blob/main/docs/walkthrough.md#start-here-chapters-1-and-2), a support ticket followed from the first message to the fix in about 10 minutes, then seven more chapters through the lab and the tools below.

- [On Call](https://markhawk.github.io/on-call/) ([repo](https://github.com/MarkHawk/on-call)): a browser game that turns my identity-lab into help desk shifts: 56 tickets across 28 real login faults, with evidence captured from the running lab. Investigate with logs and browser traces, choose a safe fix or escalate, and explain the root cause

  [![Play On Call](https://img.shields.io/badge/▶_Play_On_Call-no_setup-2ea44f?style=for-the-badge)](https://markhawk.github.io/on-call/)

- [identity-lab](https://github.com/MarkHawk/identity-lab): a Docker identity lab that reproduces SAML, OIDC, LDAP, RADIUS and MFA failures on demand, each with a support runbook and automated tests, and runs in GitHub Codespaces with no local setup; it is the lab behind [On Call](https://markhawk.github.io/on-call/)
- [triage-assistant](https://github.com/MarkHawk/triage-assistant): reads a support ticket, finds the matching identity-lab runbook, and either names the likely cause with evidence checked against the ticket and logs or asks the questions that would confirm it, then drafts the customer reply. Runs on a local 14B model through Ollama, with every safety and wording rule enforced in code
- [token-inspector](https://github.com/MarkHawk/token-inspector): an offline SAML and OIDC troubleshooting tool that explains in plain English what is wrong with a token or response, gives the likely cause and the next step, and is tested on real captures from identity-lab
- [auth-capture-explainer](https://github.com/MarkHawk/auth-capture-explainer): explains RADIUS and LDAP login failures from a packet capture, including MFA challenges, offline, with a likely cause, the evidence and a first step
- [rate-limit-probe](https://github.com/MarkHawk/rate-limit-probe): diagnoses "429 Too Many Requests" tickets: finds the real limit, checks Retry-After and rate-limit headers, and says whether the fix belongs to the client or the API
- [identity-support-splunk](https://github.com/MarkHawk/identity-support-splunk): a Splunk app that answers "when did it start, who is affected, and what is the likely cause?" for identity failures, with runbook links, tested on real identity-lab data
- [psirt-watch](https://github.com/MarkHawk/psirt-watch): a dashboard that tracks Cisco security advisories through the public openVuln API

### Hardware and graphics

- [hemisphere](https://github.com/MarkHawk/hemisphere): drives a Gakken WorldEye spherical display from a Raspberry Pi 3, with a calibrated lens model and a framework for new visuals. [▶ Watch the demo](https://youtu.be/typ2D58KuD4)

  <a href="https://youtu.be/typ2D58KuD4"><img src="https://raw.githubusercontent.com/MarkHawk/hemisphere/main/docs/screenshots/deathstar.gif" width="400" alt="Hemisphere demo: the Death Star forming on a Gakken WorldEye spherical display"></a>


### Reverse engineering

**[arcade-bootleg-traps](https://github.com/MarkHawk/arcade-bootleg-traps)**: hidden anti-piracy traps and ownership marks in 1979–86 arcade games from Taito, Atari, Williams, Konami, Sega, Nintendo and others, traced by disassembling the original ROMs (8080, 6502, 6809, Z80) and proven in MAME, including real bootlegs that tripped them. 21 games, plus two bootleg families.

<a href="https://github.com/MarkHawk/arcade-bootleg-traps"><img src="https://raw.githubusercontent.com/MarkHawk/arcade-bootleg-traps/main/docs/img/mrdu-special-pair.gif" width="480" alt="Mr. Do! genuine against the bootleg Mr. Du!: the diamond gives 1 credit, or 41"></a>

**[arcade-hidden-eggs](https://github.com/MarkHawk/arcade-hidden-eggs)**: Easter eggs and hidden screens in 1979–86 arcade games that a player can trigger, found by reading the original ROMs and proven in MAME with recordings of real inputs. Includes staff credits hidden for over 40 years in Return of the Invaders and Super Speed Race Junior, and the exact trigger for Kramer's court-case ownership notice.

<a href="https://github.com/MarkHawk/arcade-hidden-eggs"><img src="https://raw.githubusercontent.com/MarkHawk/arcade-hidden-eggs/main/docs/img/retofinv-credits.gif" width="480" alt="Return of the Invaders in MAME: the hidden staff credits, triggered with real inputs"></a>

- [battlezone-score-bug](https://github.com/MarkHawk/battlezone-score-bug): an investigation of the 45-year-old million-point score bug in Atari's *Battlezone* (1980), which Atari never managed to reproduce. Every write to the score traced in MAME over hundreds of emulated hours, the folklore ruled out, and two candidate causes reproduced in emulation; the leading one is a race between the game-start interrupt and the attract-mode code that depends on how the POKEY chip (Atari's sound and input chip, which also supplies the game's random numbers) behaves after a reset. Real-hardware confirmation is still open

-   <a href="https://github.com/MarkHawk/battlezone-score-bug"><img src="https://raw.githubusercontent.com/MarkHawk/battlezone-score-bug/main/media/start-race-d3-full-game.gif" width="400" alt="Battlezone in MAME with a modelled POKEY chip: Start is pressed and the new game begins at 9,600,000, ending as ZIG on the high-score table"></a>

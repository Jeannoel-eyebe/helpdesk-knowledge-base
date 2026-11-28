# IT Helpdesk Knowledge Base

Personal reference for IT helpdesk and desktop support. The articles follow a service-desk shape: symptom, likely cause, resolution steps, how to confirm the fix, and when to escalate.

This is study and field notes. It is not an official runbook for any employer, and it does not publish internal hostnames, real tickets, or performance numbers.

[![CI](https://github.com/Jeannoel-eyebe/helpdesk-knowledge-base/actions/workflows/ci.yml/badge.svg)](https://github.com/Jeannoel-eyebe/helpdesk-knowledge-base/actions/workflows/ci.yml)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

## About

Jean Noel Eyebe maintains this repository while preparing for entry-level IT helpdesk and cybersecurity work. The material draws on an MS in Cybersecurity, the (ISC)2 Certified in Cybersecurity (CC), a Cisco PC Technician certification, and about two years of IT support practice: ticketing (including ServiceNow), desktop support, softphone setup, and customer calls.

Commands and product behavior are written to match public vendor documentation (Microsoft Learn, Apple, and the relevant protocol or certification objectives). Where a real service desk would follow a local policy, the article says so instead of inventing a quota, a lockout threshold, or a timer.

## How to use it

1. Search the symptom in the folder that matches the call: account, Windows, network, mail, hardware, phone, security, or Mac.
2. Fill in the [ticket notes template](docs/desk-templates/ticket-notes.md) while you work, not after you have forgotten the path.
3. Prove identity before any password, MFA, or device action. Use the verification method your service desk already requires.
4. Change one thing at a time, then retest the same symptom the caller reported.
5. Stop and use the [escalation template](docs/desk-templates/escalation.md) when the article's escalation criteria match, or when you would be guessing.
6. Close with a plain-language update. Samples are in [customer communication](docs/desk-templates/customer-communication.md).

Priority language for triage is in the [sample SLA matrix](docs/desk-templates/sla-priority-matrix.md). The minutes in that matrix are labeled examples. Use the targets in the agreement you actually work under.

The troubleshooting order used throughout is the CompTIA A+ methodology, written as seven desk actions so "make a plan" is not skipped. See [troubleshooting methodology](docs/desk-templates/troubleshooting-methodology.md).

## Article index

### Accounts and access

| ID | Article | Use it when |
| --- | --- | --- |
| HD-ACC-001 | [Password reset](docs/accounts-access/password-reset.md) | The person forgot the password or cannot complete self-service reset |
| HD-ACC-002 | [MFA enrollment](docs/accounts-access/mfa-enrollment.md) | A new phone, a new authenticator app, or a lost second factor |
| HD-ACC-003 | [Account lockout](docs/accounts-access/account-lockout.md) | The directory reports the account locked, or it locks again after unlock |
| HD-ACC-004 | [Expired or rejected password](docs/accounts-access/expired-password.md) | Sign-in fails and the account is not locked |

### Windows

| ID | Article | Use it when |
| --- | --- | --- |
| HD-WIN-001 | [Slow PC](docs/windows/slow-pc.md) | The computer signs in but is too slow to work |
| HD-WIN-002 | [BSOD triage](docs/windows/bsod-triage.md) | A stop code, an unexpected restart, or a dump file |
| HD-WIN-003 | [Windows Update failures](docs/windows/windows-update-failures.md) | Updates fail, loop, or never offer |
| HD-WIN-004 | [Printers](docs/windows/printers.md) | Jobs stuck, nothing prints, or the queue is offline |
| HD-WIN-005 | [Mapped drives](docs/windows/mapped-drives.md) | A drive letter is missing, disconnected, or access denied |
| HD-WIN-006 | [Low disk space](docs/windows/low-disk-space.md) | Storage warnings, failed updates, or a huge profile |

### Networking

| ID | Article | Use it when |
| --- | --- | --- |
| HD-NET-001 | [No internet](docs/networking/no-internet.md) | One PC cannot reach the network or the web |
| HD-NET-002 | [Wi-Fi](docs/networking/wifi.md) | Wireless association, authentication, or a bad profile |
| HD-NET-003 | [VPN](docs/networking/vpn.md) | The tunnel will not connect, or internal names fail only on VPN |
| HD-NET-004 | [DNS flush and name resolution](docs/networking/dns-flush.md) | Addresses work and names do not, or a stale record |
| HD-NET-005 | [Captive portal](docs/networking/captive-portal.md) | Guest Wi-Fi asks for a browser sign-in before normal access |

### Email and Microsoft 365

| ID | Article | Use it when |
| --- | --- | --- |
| HD-EXC-001 | [Outlook profile rebuild](docs/email-office365/outlook-profile-rebuild.md) | Outlook will not open, or the profile is damaged |
| HD-EXC-002 | [Mailbox full](docs/email-office365/mailbox-full.md) | Send is blocked or the quota warning is showing |
| HD-EXC-003 | [Teams audio](docs/email-office365/teams-audio.md) | No mic, no speaker, or the wrong device in a meeting |
| HD-EXC-004 | [Cached mode and OST files](docs/email-office365/outlook-cached-mode.md) | Search, sync, or a huge local mailbox file |

### Hardware

| ID | Article | Use it when |
| --- | --- | --- |
| HD-HW-001 | [Imaging checklist](docs/hardware/imaging-checklist.md) | A rebuilt or newly assigned PC is ready to hand off |
| HD-HW-002 | [Peripherals](docs/hardware/peripherals.md) | Keyboard, mouse, headset, webcam, or USB device |
| HD-HW-003 | [Docking stations and displays](docs/hardware/docking-and-displays.md) | No external monitor, flicker, or a dock that only half-works |

### VoIP and softphones

| ID | Article | Use it when |
| --- | --- | --- |
| HD-VOIP-001 | [Softphone setup](docs/voip-softphones/softphone-setup.md) | First-time install, headset, and a test call |
| HD-VOIP-002 | [Softphone audio](docs/voip-softphones/softphone-audio.md) | One-way audio, echo, or the headset not selected |
| HD-VOIP-003 | [Registration and call failures](docs/voip-softphones/softphone-registration.md) | The client is not Registered, or calls fail immediately |

### Security

| ID | Article | Use it when |
| --- | --- | --- |
| HD-SEC-001 | [Phishing report handling](docs/security/phishing-report-handling.md) | A suspicious message, or the user may have clicked or signed in |
| HD-SEC-002 | [Suspected malware first response](docs/security/suspected-malware-first-response.md) | Ransom note, unexpected remote-control software, or Defender quarantine plus odd behavior |
| HD-SEC-003 | [Lost or stolen device](docs/security/lost-device.md) | A laptop or phone is missing and sessions need to be cut off |

### Mac basics

| ID | Article | Use it when |
| --- | --- | --- |
| HD-MAC-001 | [Mac basics](docs/mac/mac-basics.md) | Version, user account, force quit, updates, and where settings live |
| HD-MAC-002 | [Mac network](docs/mac/mac-network.md) | Wi-Fi, DNS, or a Mac that is the only device failing |
| HD-MAC-003 | [Keychain and saved passwords](docs/mac/mac-keychain.md) | Repeated password prompts or a keychain that will not unlock |

### Templates

| ID | Template | Use it when |
| --- | --- | --- |
| HD-TPL-001 | [Ticket notes](docs/desk-templates/ticket-notes.md) | Every incident and request |
| HD-TPL-002 | [Escalation](docs/desk-templates/escalation.md) | Handing work to another tier or team |
| HD-TPL-003 | [Customer communication](docs/desk-templates/customer-communication.md) | What to say on the call and in the close |
| HD-TPL-004 | [New-hire IT checklist](docs/desk-templates/new-hire-it-checklist.md) | First-day access and device readiness |
| HD-TPL-005 | [Troubleshooting methodology](docs/desk-templates/troubleshooting-methodology.md) | Training the CompTIA order of work |
| HD-TPL-006 | [SLA and priority matrix](docs/desk-templates/sla-priority-matrix.md) | Choosing priority from impact and urgency |

## Run the site locally

The Markdown under `docs/` is the source. [MkDocs](https://www.mkdocs.org/) with the [Material theme](https://squidfunk.github.io/mkdocs-material/) renders it.

```bash
python -m pip install -r requirements.txt
mkdocs serve
```

Open the local URL MkDocs prints, usually `http://127.0.0.1:8000`.

To build the static site the same way CI does:

```bash
mkdocs build --strict --site-dir site
```

`--strict` fails the build on warnings, including a page that is missing from `mkdocs.yml` or a broken relative link. The `site/` directory is gitignored.

CI does not publish GitHub Pages. `site_url` in `mkdocs.yml` is the project-pages address you would use if you later turn Pages on. The workflow's job is to prove the site builds.

## Contribution guide

Add or change articles with a pull request. Keep the repository safe to show a recruiter and safe to reuse.

### Rules

- Write from public documentation and general support practice. Do not paste employer procedures, internal server names, tenant IDs, real user names, ticket exports, or screenshots of a production console.
- Do not invent metrics, SLA contracts, ticket volumes, or "we always resolve this in N minutes."
- Check every command against current vendor documentation before you add it. Say which product and version the step applies to.
- Prefer the built-in tool (Settings, a Microsoft or Apple admin center, or a signed vendor package). Do not document "optimizer," registry-cleaner, or unofficial BIOS tools.
- Security articles stay on report, contain, and escalate. Do not add steps that disable security controls, hide evidence, or test malware.
- Identity first. Password, MFA, session revoke, and remote wipe steps must say how the analyst confirms the caller and the device.

### Incident article shape

Use this order so the site stays consistent:

1. Title as a single H1.
2. Metadata table with article ID, product, tier, and last-reviewed date.
3. `## Summary`
4. `## Symptoms`
5. `## Likely causes`
6. `## Gather first`
7. `## Resolution`
8. `## Verify the fix`
9. `## Escalation criteria`
10. `## What to tell the customer`
11. `## Related articles`
12. `## References`

Templates can use a structure that fits the template. Say who the template is for in the first paragraph.

### Files

- Put the page in the matching folder under `docs/`. Desk templates go in `docs/desk-templates/`. MkDocs ignores a directory named `templates`.
- Use lowercase kebab-case file names.
- Add the page to `nav` in `mkdocs.yml` and to the index table in this README and in `docs/index.md`.
- Link other articles with relative Markdown links, for example `../windows/slow-pc.md`.
- Give every fenced code block a language tag (`powershell`, `cmd`, `bash`, or `text`).

### Checks before you open the PR

```bash
python -m pip install -r requirements.txt
mkdocs build --strict --site-dir site
npx --yes markdownlint-cli2@0.24.2 "**/*.md"
```

GitHub Actions runs the same lint (markdownlint-cli2 0.24.2 via the v25.1.0 action) and `mkdocs build --strict` on every pull request.

## License

This work is licensed under the [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/). Credit Jean Noel Eyebe and link the license if you reuse it. Product names belong to their owners. See [LICENSE](LICENSE).

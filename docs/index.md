# IT Helpdesk Knowledge Base

Personal reference for IT helpdesk and desktop support. Each incident article separates what the caller sees, what usually causes it, the steps to try, how to prove the fix, and when to stop and escalate.

This is study and field notes by Jean Noel Eyebe. It is not an official procedure for any employer. It does not include internal systems, real tickets, or measured service levels. Where a quota, lockout policy, or timer depends on the organization, the article tells you to read the live setting instead of guessing.

Background behind the notes: an MS in Cybersecurity, the (ISC)2 Certified in Cybersecurity (CC), a Cisco PC Technician certification, and about two years of IT support (ticketing, desktop support, softphones, and customer calls).

## How to use a page on a call

1. Match the symptom to one article. Do not stack three fixes before you retest.
2. Write the [ticket notes](desk-templates/ticket-notes.md) as you go.
3. Prove identity before a password, MFA, wipe, or mailbox change.
4. Escalate with the [escalation template](desk-templates/escalation.md) when the criteria on the page match.
5. Close in plain language. Use [customer communication](desk-templates/customer-communication.md).

Priority words (critical, high, medium, low) are defined in the [sample SLA matrix](desk-templates/sla-priority-matrix.md). The clock times there are examples, not a contract. The order of work is the [troubleshooting methodology](desk-templates/troubleshooting-methodology.md).

## Catalog

### Accounts and access

- [Password reset](accounts-access/password-reset.md) (HD-ACC-001)
- [MFA enrollment](accounts-access/mfa-enrollment.md) (HD-ACC-002)
- [Account lockout](accounts-access/account-lockout.md) (HD-ACC-003)
- [Expired or rejected password](accounts-access/expired-password.md) (HD-ACC-004)

### Windows

- [Slow PC](windows/slow-pc.md) (HD-WIN-001)
- [BSOD triage](windows/bsod-triage.md) (HD-WIN-002)
- [Windows Update failures](windows/windows-update-failures.md) (HD-WIN-003)
- [Printers](windows/printers.md) (HD-WIN-004)
- [Mapped drives](windows/mapped-drives.md) (HD-WIN-005)
- [Low disk space](windows/low-disk-space.md) (HD-WIN-006)

### Networking

- [No internet](networking/no-internet.md) (HD-NET-001)
- [Wi-Fi](networking/wifi.md) (HD-NET-002)
- [VPN](networking/vpn.md) (HD-NET-003)
- [DNS flush and name resolution](networking/dns-flush.md) (HD-NET-004)
- [Captive portal](networking/captive-portal.md) (HD-NET-005)

### Email and Microsoft 365

- [Outlook profile rebuild](email-office365/outlook-profile-rebuild.md) (HD-EXC-001)
- [Mailbox full](email-office365/mailbox-full.md) (HD-EXC-002)
- [Teams audio](email-office365/teams-audio.md) (HD-EXC-003)
- [Outlook cached mode and OST files](email-office365/outlook-cached-mode.md) (HD-EXC-004)

### Hardware

- [Imaging checklist](hardware/imaging-checklist.md) (HD-HW-001)
- [Peripherals](hardware/peripherals.md) (HD-HW-002)
- [Docking stations and displays](hardware/docking-and-displays.md) (HD-HW-003)

### VoIP and softphones

- [Softphone setup](voip-softphones/softphone-setup.md) (HD-VOIP-001)
- [Softphone audio](voip-softphones/softphone-audio.md) (HD-VOIP-002)
- [Registration and call failures](voip-softphones/softphone-registration.md) (HD-VOIP-003)

### Security

- [Phishing report handling](security/phishing-report-handling.md) (HD-SEC-001)
- [Suspected malware first response](security/suspected-malware-first-response.md) (HD-SEC-002)
- [Lost or stolen device](security/lost-device.md) (HD-SEC-003)

### Mac basics

- [Mac basics](mac/mac-basics.md) (HD-MAC-001)
- [Mac network](mac/mac-network.md) (HD-MAC-002)
- [Keychain and saved passwords](mac/mac-keychain.md) (HD-MAC-003)

### Templates

- [Ticket notes](desk-templates/ticket-notes.md) (HD-TPL-001)
- [Escalation](desk-templates/escalation.md) (HD-TPL-002)
- [Customer communication](desk-templates/customer-communication.md) (HD-TPL-003)
- [New-hire IT checklist](desk-templates/new-hire-it-checklist.md) (HD-TPL-004)
- [Troubleshooting methodology](desk-templates/troubleshooting-methodology.md) (HD-TPL-005)
- [SLA and priority matrix](desk-templates/sla-priority-matrix.md) (HD-TPL-006)

## Contribute

Read [Contributing](contributing.md) before you add a page. The short version: no confidential content, no invented metrics, and every command checked.

## License

[Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/). Credit Jean Noel Eyebe if you reuse the material.

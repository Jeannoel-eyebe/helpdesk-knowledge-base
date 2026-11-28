# Ticket notes

| Field | Detail |
| --- | --- |
| Article ID | HD-TPL-001 |
| Product | Any service desk ticket |
| Tier | Whoever touches the ticket |
| Last reviewed | 2026-11-28 |

## Summary

Write notes so the next person can continue without calling the user to repeat the story. Notes are a timeline of facts, not a diary and not a place for jokes about the caller. Assume the caller can read them.

## What to capture

Use these headings in the work notes. Skip a heading only when it truly does not apply, and write "not applicable" if a later reader would wonder whether you forgot.

```text
Caller and callback:
Location and time zone:
Asset (hostname, serial, or phone):
User or mailbox affected:
Symptom, in the caller's words:
Scope (only this user, this site, or a named group):
Impact (what work is stopped) and urgency (how long it can wait):
What you already tried, and what changed:
Current state (working, degraded, or still failed):
Next action and who owns it:
Security flag (credentials typed, device missing, unexpected MFA): none
```

Priority words should match the [SLA and priority matrix](sla-priority-matrix.md) your desk actually adopted. If your contract uses different names, use those names.

## Rules that keep notes usable

- Record the error text and any code. "Didn't work" is not a note.
- Record the time of a reset, a wipe request, or a session revoke.
- Do not store passwords, Temporary Access Passes, MFA codes, or full BitLocker or FileVault recovery keys.
- Do not paste a live phishing URL. Record the report time, the sender address, and whether the user clicked. Follow [phishing report handling](../security/phishing-report-handling.md).
- Separate what the user reported from what you observed. "User states the drive disappeared after the password change. `net use` shows Z: disconnected from `\\files\finance`."
- One action at a time, with the result, matches the [troubleshooting methodology](troubleshooting-methodology.md). A list of ten changes with one "seems better" is how the next lockout gets blamed on the wrong step.

## Fictional example

This example is invented. It is not a real ticket and not a real person.

```text
Caller and callback: Alex Rivera, desk callback, 09:40 local
Location and time zone: Building A, US Eastern
Asset: laptop SN ABC123, hostname LAP-1042
User or mailbox affected: alex.rivera@contoso.com
Symptom, in the caller's words: "Outlook says disconnected since I changed
my password at home last night."
Scope: one user. Coworker next to them is in Outlook.
Impact and urgency: cannot send mail, can still use the web. Single user,
workaround is Outlook on the web. Priority 3 under the sample matrix.
What you already tried, and what changed: Outlook on the web sends a test
message, so the mailbox is not full and the password works there. Classic
Outlook had a saved credential. Removed only the MicrosoftOffice entry
that cmdkey listed for this account. Restarted Outlook. It connected.
Current state: working. User sent a message to the desk and it arrived.
Next action and who owns it: none. Asked the user to update the phone
mail app if it still has the old password.
Security flag: none
```

## What to tell the customer

"I am writing the symptom and what we changed into the ticket so you do not have to repeat it if this drops. I will not put your password in the note."

## Related articles

- [Escalation](escalation.md)
- [Customer communication](customer-communication.md)
- [Troubleshooting methodology](troubleshooting-methodology.md)

## References

- This template follows ordinary ITIL incident fields: caller, impact, urgency, timeline, and resolution. It is not a copy of a specific employer's form.

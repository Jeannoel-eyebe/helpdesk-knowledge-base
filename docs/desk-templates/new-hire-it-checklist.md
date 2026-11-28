# New-hire IT checklist

| Field | Detail |
| --- | --- |
| Article ID | HD-TPL-004 |
| Product | Account, device, and first-day access |
| Tier | Whoever fulfills the joiner request |
| Last reviewed | 2026-11-28 |

## Summary

Confirm the person can sign in, reach the tools their manager named, and knows how to call the desk. Licenses, groups, and device images are decisions already made in the request. Do not invent a standard build in the ticket. This list is the hand-off, paired with the [imaging checklist](../hardware/imaging-checklist.md) when you are also building the PC.

## Before you start

The request should name:

- Legal name and the username or UPN that identity created.
- Manager, start date, location, and whether day one is remote.
- The mailbox and apps they need. "Same as my other new hire" is not a list. Ask the manager to name the shared mailboxes, groups, and apps.
- Whether a phone extension is required.

If identity has not created the account, you cannot enroll MFA or test mail. Send it back with what is missing instead of building a local account on the laptop as a workaround.

## Checklist

Mark each line pass, fail, or not applicable.

### Account

- The account exists and is enabled. You signed in once, or you watched the user sign in.
- A temporary password was delivered by the approved channel, not by email to a mailbox they cannot open, and change-at-next-sign-in is set. See [password reset](../accounts-access/password-reset.md).
- They completed [MFA enrollment](../accounts-access/mfa-enrollment.md) on a phone they will have tomorrow. You saw one successful prompt.
- The license that mail and the desktop apps need is assigned. Outlook on the web opens. If it says no license, stop and return the request. Rebuilding the PC will not add a license.
- Shared mailboxes and groups from the request are present. You confirmed by opening one of them, not by assuming the group name matched.

### Device

- Serial and hostname are in the asset record under this user.
- Enrollment or domain join completed. You did not skip it.
- Encryption is on and the recovery key is escrowed. You did not copy the key into the ticket. See the encryption section of the [imaging checklist](../hardware/imaging-checklist.md).
- Windows Update or the macOS update level matches what your process expects.
- The user can lock the screen (**Windows+L**, or **Control-Command-Q** on a Mac) and knows to do it.

### Work the manager said they do on day one

- Mail sends and receives. A test to the desk is enough.
- The VPN connects, if they are remote or about to leave the building. One internal site opens over that VPN.
- The softphone registers and a test call works, if the request includes a phone. See [softphone setup](../voip-softphones/softphone-setup.md).
- A required line-of-business app opens far enough to show it is licensed.
- Printing works only if the request names a printer. Do not map every queue in the building.

### Close with the person

- They know how to reach the service desk.
- They know to report a suspicious email without clicking it. Point them at the report button if one is installed. See [phishing report handling](../security/phishing-report-handling.md).
- They know you will never ask for their password in email or chat.
- The manager knows about any line that failed and is still open. Do not tell the manager the temporary password.

## Verify the fix

Day-one setup is verified when the user has signed in, MFA is on a device they hold, mail has sent one message, and every failed line has an owner. "Laptop imaged" with no sign-in test is not a completed joiner.

## Escalation criteria

- No account, no license, or no device in stock. Those go back to identity, the license owner, or asset management the same day, not on the morning they start.
- MFA cannot be registered and you cannot issue a Temporary Access Pass. Escalate before the start date if you have one.
- The device will not enroll.
- The request asks for local administrator rights or for access to a sensitive share. That needs the approver your process names. Do not add it because the manager asked in the chat.

## What to tell the customer

"We will sign you in, turn on MFA, and test mail before you leave. If a request is still waiting on a license or a phone extension, I will say so now and name who owns it, instead of pretending the laptop is fully done."

## Related articles

- [Imaging checklist](../hardware/imaging-checklist.md)
- [MFA enrollment](../accounts-access/mfa-enrollment.md)
- [Password reset](../accounts-access/password-reset.md)
- [Softphone setup](../voip-softphones/softphone-setup.md)
- [Ticket notes](ticket-notes.md)

## References

- Joiner work is an ITIL request, fulfilled from an approved list of access, not an incident. Keep missing access on the request so the manager can see what is still open.

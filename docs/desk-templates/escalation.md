# Escalation

| Field | Detail |
| --- | --- |
| Article ID | HD-TPL-002 |
| Product | Any handoff to another tier or team |
| Tier | The person escalating |
| Last reviewed | 2026-11-28 |

## Summary

Escalate when the article you are using says to, when the scope is bigger than one user, or when the next action needs a right you do not have. Do not escalate an empty ticket, and do not keep the user waiting while you try a fifth guess so you can avoid the handoff.

## When to escalate

- Identity, wipe, quarantine release, or firewall changes are outside your role.
- The same break is hitting many people, or a shared service (file share, print queue, VPN concentrator, phone system) failed the "is it only me" test.
- You measured the layer that fails and the fix belongs to another team. Send the measurement.
- A security symptom is in play: credential typed into a lure, unexpected MFA, ransom note, missing device. Use the security articles first for the containment step, then escalate with those facts.

## What the next owner needs

Fill this in before you reassign. Delete lines that do not apply.

```text
Escalating to:
Why this team: 
User impact and scope:
Priority requested, and why (impact x urgency):
Hostname or service:
User UPN:
Started at:
What tier 1 already did, with results:
Error text or code:
Security actions already taken (password reset, sessions revoked, NIC unplugged):
What you did not do, on purpose:
Callback number and whether the user is waiting now:
```

"What you did not do" prevents the next person from repeating a destructive step. Example: "Did not wipe. Two devices are named Surface for this user."

## How to hand off

- Tell the user you are handing it on, who will own the next update, and how they will hear back. Use [customer communication](customer-communication.md). Do not promise a fix time you do not control.
- Stay the owner until the queue you sent it to has the note. A spoken hallway handoff without a ticket is how work disappears.
- If your desk uses a three-strike or a time-box rule, follow that rule. This repository does not invent one.
- Attach only what the next team asked for. A minidump, a phishing header, or a screenshot of a user's mailbox may be too sensitive for a wide group. When in doubt, point at the path and let security pull it.

## Fictional example

```text
Escalating to: identity tier 2
Why this team: cloud password reset succeeds, on-premises sign-in still
fails after the normal sync window. Suspect writeback.
User impact and scope: one user, cannot sign in to a domain PC. Web mail
works with the new password.
Priority requested, and why: 3, single user, workaround is web mail.
Hostname or service: LAP-1042, Active Directory synced user
User UPN: alex.rivera@contoso.com
Started at: 09:40 US Eastern
What tier 1 already did, with results: Reset in Entra at 09:50 with
change-at-next-sign-in. User signed in to outlook.office.com. Domain PC
still says incorrect password at 10:20. Account is not locked.
Error text or code: "The user name or password is incorrect."
Security actions already taken: none beyond the password reset. Identity
verified by callback to the number on the account.
What you did not do, on purpose: did not reset the on-premises password a
second time and did not disable password expiry.
Callback number and whether the user is waiting now: user is working in
web mail and can test a domain sign-in after 11:00.
```

## What to tell the customer

"I have taken this as far as my access allows. The next team has the error and what we already tried, so you will not have to start over. I am still your contact until they accept the ticket, and I will tell you if that ownership changes."

## Related articles

- [Ticket notes](ticket-notes.md)
- [Customer communication](customer-communication.md)
- [SLA and priority matrix](sla-priority-matrix.md)
- [Phishing report handling](../security/phishing-report-handling.md)

## References

- Pair this template with the escalation criteria on the incident article you were following. Those criteria are the technical reason. This page is the handoff format.

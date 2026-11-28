# SLA and priority matrix

| Field | Detail |
| --- | --- |
| Article ID | HD-TPL-006 |
| Product | ITIL-style impact and urgency |
| Tier | Anyone setting or challenging a priority |
| Last reviewed | 2026-11-28 |

## Summary

Priority is how soon the desk works the ticket. ITIL derives it from impact (how much of the business is hurt) and urgency (how fast the harm grows if you wait). This page is a teaching matrix with example clocks. It is not a contract, it is not a number from a real service desk, and it is not a claim about how fast any employer answers. If you are on a desk that has a catalog, use that catalog and ignore the example minutes below.

## Set impact and urgency first

Impact is scope and damage.

| Impact | Meaning |
| --- | --- |
| High | A site, a critical service, or a large group cannot do the work. No reasonable workaround |
| Medium | A team or an important function is degraded. A workaround exists and is painful |
| Low | One person, or a request that does not stop today's work |

Urgency is the clock on the harm, not how upset the caller sounds. A single executive with no mail is still one mailbox unless their role truly stops an operation. Write the business reason if you raise urgency. "They asked for P1" is not a reason. A security incident can raise urgency because the harm grows every minute the session stays valid, even when only one account is involved.

| Urgency | Meaning |
| --- | --- |
| High | Harm is spreading or work is stopped now. A credential compromise, a down site, or an operation that cannot pause |
| Medium | The user can wait a short time, or a workaround holds for today |
| Low | A how-to, a request, or a cosmetic fault. Schedule it |

Do not copy a dramatic label into a ticket unless it is literally true.

## Example matrix

Example only. Replace every clock with the targets in the agreement you operate under.

| Impact \ Urgency | High urgency | Medium urgency | Low urgency |
| --- | --- | --- | --- |
| High impact | P1 | P2 | P3 |
| Medium impact | P2 | P3 | P4 |
| Low impact | P3 | P4 | P4 |

Example targets, not a real SLA:

| Priority | Example response | Example restore or fulfill | What it usually is |
| --- | --- | --- | --- |
| P1 | 15 minutes | Work on it continuously until a workaround or a handoff to the owning team | Site or critical service down, active security spread |
| P2 | 1 hour | Same business day | A department is down, or one critical user with no workaround and a real deadline today |
| P3 | 4 business hours | Next business day | One user, painful workaround, or a normal break-fix |
| P4 | Next business day | Plan the work | Request, how-to, or cosmetic |

Response means a person owns the ticket and has started the identify step, not that the printer is already fixed. Restore means the user can work, even if the pretty long-term fix is still open. Do not stop the clock by changing the priority without a note.

## Examples of judgment

These are illustrations of the matrix above. They are not metrics.

- Nobody in one office can reach the file server. High impact, high urgency, P1. You still spend two minutes confirming it is not one PC, then you escalate. You do not image laptops during a P1 server outage.
- One person cannot print and the person next to them can. Low impact. If their whole job is printing and a deadline is today, urgency may be medium, so P3. If they can print to the device beside them, urgency is low, P4.
- A user entered their password into a phishing page. Scope is one account, so impact might look low, and urgency is high because a live session can be used right now. That is P3 on the grid and it is still the next thing you do. Security urgency is why the [phishing](../security/phishing-report-handling.md) article tells you not to wait for a pretty write-up. If the same lure is spreading or a shared mailbox is sending mail, raise impact and call it P1 or P2.
- A new-hire request for Friday. Low impact, low urgency, P4, unless they start tomorrow and have no account. Then urgency rises because the start date is a real clock. The priority system has to be able to say that. Write the start date in the ticket.

## What priority does not do

- It does not let a caller jump a P1 by asking.
- It does not authorize a wipe, a firewall change, or a password-policy change.
- It does not replace major-incident communication. If you have many P1 tickets for the same outage, link them to one incident and stop emailing a separate novel for each user.
- It is not a personal scoreboard. This repository deliberately has no "average handle time," because no such number was measured here.

## What to tell the customer

"I am setting this as a single-user issue with a workaround, which is a lower priority than a site outage. I have written the error down and I am starting the checks now. If we find that everyone is affected, I will raise it."

## Related articles

- [Ticket notes](ticket-notes.md)
- [Escalation](escalation.md)
- [Troubleshooting methodology](troubleshooting-methodology.md)
- [Phishing report handling](../security/phishing-report-handling.md)

## References

- ITIL 4 uses impact and urgency to decide priority. The publication is sold by PeopleCert and AXELOS. This page restates that idea in desk language and labels the clocks as examples so they are not mistaken for a live agreement.

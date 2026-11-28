# Troubleshooting methodology

| Field | Detail |
| --- | --- |
| Article ID | HD-TPL-005 |
| Product | CompTIA A+ troubleshooting methodology, used as desk steps |
| Tier | Training and daily practice |
| Last reviewed | 2026-11-28 |

## Summary

CompTIA's published A+ methodology is six steps. The fourth published step is "establish a plan of action to resolve the problem and implement the solution." This page splits that step into a plan and an implementation so a new analyst does not skip the plan and start clicking. The result is seven desk actions. The extra split is a teaching choice in this knowledge base, not a claim that the exam blueprint numbers a seventh step.

Use the order on every incident article in this repository. The articles are the theory and the test. This page is the habit.

## The seven desk actions

### 1. Identify the problem

Ask the caller what changed, when it started, and who else is affected. Write the symptom in their words. Ask what they have already tried so you do not repeat a destructive step.

Question the obvious while you are still in this step: power, caps lock, the selected printer, the selected speaker, the cable, airplane mode, and whether they are on the corporate VPN. CompTIA lists "question the obvious" inside the theory step. On a desk it belongs as soon as you hear the symptom, because a muted microphone does not need a theory of bad drivers.

Decide the scope. One user, one floor, or every site is the difference between a workstation article and an escalation.

### 2. Establish a theory of probable cause

Pick the most likely cause that fits the scope. A password change last night plus a disconnected drive letter is a stale credential until proven otherwise. A site-wide outage is not a stale credential on one PC.

Use the matching article's "Likely causes" as the menu. Do not invent a cause from a forum.

### 3. Test the theory

Change nothing yet if a read-only test will do. `Test-Path` on a share, Outlook on the web, a Windows test page, or `Test-NetConnection` are tests. If the theory is wrong, say so and return to step 2. Do not leave the failed theory's half-finished "fix" in place.

If you cannot test without a change, the next two steps are where that change is allowed.

### 4. Establish a plan of action

Say, out loud or in the ticket, the one change you will make and how you will know it worked. Include the backout. "Rename the OST to `.old`, start Outlook, and if the mailbox does not rebuild, rename it back" is a plan. "Repair Office, reset the network stack, and delete the profile" is three plans pretending to be one.

Check the cost. A restart, a password reset, a keychain reset, and a remote wipe are not the same cost. The plan names who is affected and whether you need a role you do not have. If you need that role, this is an [escalation](escalation.md), not a clever workaround.

### 5. Implement the solution

Do the one change in the plan. Follow the product's documented command, not a copied script from a random site. Stop if the result is not what the plan expected. Stacking a second change on top of a surprise result is how you lose the trail.

### 6. Verify full system functionality, and prevent a repeat

Test the symptom the caller brought, not a proxy you find easier. If they could not print from the billing app, print from the billing app after the test page succeeds.

Prevent a repeat when you actually know the cause. Update the phone that still has the old password so it does not lock the account. Empty Deleted Items so the mailbox does not fill again tomorrow. Do not "prevent" a repeat by disabling a security control or by turning off password expiry.

If it is not fixed, go back to step 2 with the new fact. Do not skip to a reimage because the first theory failed.

### 7. Document findings, actions, and outcomes

Use [ticket notes](ticket-notes.md). The note includes the cause you actually found, the change, the test, and whether you escalated. Documentation is a step, not a courtesy. The next analyst, and often the caller, will read it.

CompTIA's sixth published step is this documentation step, together with the verification work that this page lists as action 6. Splitting them is the whole reason this page counts seven actions.

## A short walk-through

Symptom: one user, mapped drive missing after a password change. Coworkers can open the same share.

1. Identify. Only this user, started after the password change, VPN is up, letter Z.
2. Theory. Credential Manager still has the old password.
3. Test. UNC path prompts or fails, `cmdkey /list` shows that server, a coworker can open the UNC.
4. Plan. Delete only that credential, open the UNC, let them type the new password once, then map Z: again. Backout is to call identity if the account locks.
5. Implement. Delete that one credential and map the letter.
6. Verify. The user opens the file they needed. Ask them to update the phone so the account does not lock tonight.
7. Document. UNC, the credential target you removed, and the successful file open.

## What this methodology is not

- It is not permission to keep testing until something changes. Two failed theories and a wider scope means escalate with the facts.
- It is not a script you read to the caller.
- It does not replace the escalation criteria on each article.

## Related articles

- [Ticket notes](ticket-notes.md)
- [Escalation](escalation.md)
- [Customer communication](customer-communication.md)
- [No internet](../networking/no-internet.md)

## References

- CompTIA A+ Core 1 troubleshooting methodology: identify the problem, establish a theory, test the theory, establish a plan and implement it, verify full system functionality and implement preventive measures, document findings. Public exam objectives are on [CompTIA's A+ certification page](https://www.comptia.org/certifications/a). Wording of the objectives changes when the exam series changes. Check the series you are studying.
- The seven-action split of "plan" and "implement" is local to this knowledge base so the plan is visible in the ticket.

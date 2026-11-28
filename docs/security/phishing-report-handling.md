# Phishing report handling

| Field | Detail |
| --- | --- |
| Article ID | HD-SEC-001 |
| Product | Email, Microsoft 365 report-message tools |
| Tier | 1 for intake and account protection. Security for the campaign |
| Last reviewed | 2026-11-28 |

## Summary

Take the report, find out whether anyone clicked or signed in, protect the account if they did, and forward the message by the path your security team already gave you. Do not click the link to "see if it is real." Do not reply to the sender. Do not paste a live phishing URL into a ticket that other people will open.

## Symptoms

- A user forwards a message that asked them to sign in, pay, buy gift cards, or open an unexpected attachment.
- Microsoft 365 already put the message in Junk or Quarantine and the user wants it released.
- The user approved an MFA prompt or entered a password on a page after clicking.
- Several people received the same lure.

## Likely causes

You are not hunting the original sender's infrastructure. For the desk, the useful causes are:

- The message is a lure and nobody interacted. The work is reporting and user coaching.
- The user entered credentials or approved MFA. The account is now the incident.
- The message is legitimate and was quarantined. Releasing mail is a security decision, not a courtesy. Follow the release process you were given. If you do not have one, escalate the release request. Do not pull a message out of quarantine because a manager is in a hurry, unless your process says the desk may do that.

## Gather first

Ask, and write the answers:

- Did you click a link?
- Did you enter your password or a code, or approve a prompt?
- Did you open or enable an attachment?
- Did you forward or reply?
- About what time, and from which device?

Also take the sender address as the user sees it, the subject, and the received time. In current Microsoft 365 Outlook the control is the built-in **Report** button, then **Report phishing** or **Report junk**. Older tenants may still show a Report message or Report phishing add-in. Microsoft has those add-ins in maintenance mode. Use the control that is actually on the ribbon. That is the one the tenant configured to send the report to a security mailbox, to Microsoft, or to both. If neither control is there, use the forwarding address your security team published. Do not invent `security@` or `phishing@` for an organization. If you do not know the address, escalate the report to the security contact you do have and say the button is missing.

## Resolution

### Nobody clicked and nobody signed in

1. Use the report button or the published security mailbox.
2. Tell the user to delete the copy in their inbox if security does not auto-remove reported mail. Do not tell them to drag it back from Junk "to keep a copy."
3. If they were unsure, that was the right call. Say so. People stop reporting when the desk scolds them.

Do not open the attachment in your own mailbox to classify it. Do not upload it to a public multi-scanner from a work PC unless your security team told you that exact workflow. Public upload can leak a file that was meant for one employee.

### The user entered credentials or approved MFA

Treat the account as exposed. Do this in order, and do not wait for a perfect write-up:

1. If they can still sign in, have them disconnect from any site they just used. If they cannot, you will reset from the admin side.
2. Reset the password using [password reset](../accounts-access/password-reset.md). Verify identity by a method that does not use the mailbox you are worried about. A callback to a known phone number is better than emailing the same inbox.
3. Revoke existing sessions so a stolen cookie dies. In the Entra admin center, open the user and choose **Revoke sessions**. In Graph PowerShell, with a role that can revoke sign-in sessions:

    ```powershell
    Connect-MgGraph -Scopes "User.RevokeSessions.All"
    Revoke-MgUserSignInSession -UserId "user@contoso.com"
    ```

4. Look at **Authentication methods**. If a new phone or email method appeared that the user does not recognize, do not delete evidence blindly if security wants to see it, and do not leave it in place either. Call security, tell them what you see, and remove the method when they say so. Add a [Temporary Access Pass](../accounts-access/mfa-enrollment.md) only so the real user can register their own device.
5. Ask security to review the sign-in log. Tier 1 can note the time of the click and whether a sign-in log entry exists that the user does not recognize. Do not start a private investigation or email the attacker.

### Headers, if security asks for them

Classic Outlook: open the message in its own window, **File > Properties**, and copy the internet headers. New Outlook: open the message, choose the overflow menu, **View > View message details**. Those headers go to security, not into a public chat. A header block can contain internal routing. Treat the ticket permission as need-to-know.

### Many reports of the same lure

Open one incident, attach the count and the subject, and stop resetting unrelated people who only received it and did not click. Ask your messaging or security team whether they are already purging the campaign. Duplicate tickets hide the scope.

## Verify the fix

- For a report with no click: the message was reported by the official path, and the user knows not to open it.
- For a credential compromise: the password was reset, sessions were revoked, the user signed in with MFA on a device they hold, and security has the time of the click.
- You did not put the password, the one-time code, or the raw phishing URL in the ticket. Describe the URL by the domain you saw, or attach the report ID the button returned.

## Escalation criteria

Escalate to security immediately when:

- Credentials were entered, a prompt was approved, or an attachment was opened.
- The user sent money, gift cards, or personal data.
- A new MFA method appeared.
- The message pretends to be internal IT, payroll, or a password-reset notice and more than one person has it.
- You are being asked to release quarantine and you do not have written authority.

A single reported message with no interaction still goes to the security mailbox. It does not all need a phone call. Your process decides. If you have no process, send it to security anyway.

## What to tell the customer

"Thank you for reporting it. Please do not click the link or reply. I need to know if you typed your password or approved a phone prompt. If you did, I will reset the password and sign out other sessions. If you did not, we will report the message and delete it. You did the right thing by asking."

## Related articles

- [Password reset](../accounts-access/password-reset.md)
- [MFA enrollment](../accounts-access/mfa-enrollment.md)
- [Suspected malware first response](suspected-malware-first-response.md)
- [Account lockout](../accounts-access/account-lockout.md)
- [Escalation](../desk-templates/escalation.md)

## References

- [Report phishing in Outlook](https://learn.microsoft.com/en-us/defender-office-365/submissions-outlook-report-messages)
- [Revoke-MgUserSignInSession](https://learn.microsoft.com/en-us/powershell/module/microsoft.graph.users.actions/revoke-mgusersigninsession)

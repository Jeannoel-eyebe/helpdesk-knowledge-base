# Reset a forgotten password

| Field | Detail |
| --- | --- |
| Article ID | HD-ACC-001 |
| Product | Microsoft Entra ID, on-premises Active Directory, hybrid identity |
| Tier | 1 for a verified reset. 2 if writeback or sync is failing |
| Last reviewed | 2026-11-28 |

## Summary

Reset a password only after you have confirmed the caller is allowed to receive it. A cloud account, a synced account, and a purely on-premises account are not reset in the same place. Unlocking an account is a different action. See [account lockout](account-lockout.md) if the directory reports the account locked.

## Symptoms

- The caller says they forgot the password, or a temporary password they were given no longer works.
- Self-service password reset (SSPR) fails because no authentication methods are registered.
- The error is "incorrect password," not "account locked" or "password expired."
- A new hire cannot sign in with the temporary password from the request.

## Likely causes

- The password was forgotten, or it was never successfully changed after the last reset.
- SSPR is not enabled for that user, or the registered methods are on a phone they no longer have.
- The account is hybrid: a reset in Entra ID did not write back to Active Directory, or a reset in Active Directory has not synced yet.
- The caller is at the wrong portal (personal Microsoft account versus work or school account).

## Gather first

- Username in UPN form (`user@contoso.com`) and the display name.
- Whether they can reach the network and a browser. A password reset does not fix a PC that cannot get online.
- The exact error text, and whether other people in the same office can sign in.
- Which identity system the organization uses for this user. Read the account in the admin center you are allowed to use. Do not guess from the email domain alone.
- How your desk verifies identity (callback to a number already on the account, in-person photo ID, manager confirmation on a separate ticket). A caller who knows the username has not proved identity.

## Resolution

### Try self-service first when it is available

If the organization has SSPR and the user still has a registered method, send them to the sign-in page and choose **Forgot my password**, or to `https://passwordreset.microsoftonline.com`. Stay on the line while they complete it. Do not ask them to read a one-time code aloud in a public area if it can be avoided. You do not need to reset the password yourself when SSPR succeeds.

If they have no registered method, resetting the password alone will leave them stuck at MFA. Continue with [MFA enrollment](mfa-enrollment.md) in the same contact.

### Confirm you are allowed to reset this account

Helpdesk roles are often scoped. Password Administrator, User Administrator, or a custom helpdesk role can reset ordinary users in Entra ID. Those roles cannot reset a Global Administrator, and they should not try. Privileged accounts go to the identity team.

On-premises, you need a delegated reset right in Active Directory. If `Set-ADAccountPassword` returns access denied, stop and escalate. Do not ask the user to try a shared admin password.

### Reset a cloud-only account in Microsoft Entra ID

In the Microsoft Entra admin center, open **Identity > Users > All users**, select the user, and choose **Reset password**. Require a change at next sign-in. Generate a unique temporary password or type one that meets the tenant policy. Do not reuse a temporary password across tickets.

The Microsoft 365 admin center path is **Users > Active users >** the user **> Reset password**. It resets the same cloud password.

Microsoft Graph PowerShell does the same reset. Sign in with an admin account that is allowed to reset passwords. The Graph password profile needs the password as text, so convert a secure prompt in the session instead of pasting a password into a file:

```powershell
Connect-MgGraph -Scopes "User.ReadWrite.All"
$secure = Read-Host "Unique temporary password" -AsSecureString
$plain = [System.Net.NetworkCredential]::new("", $secure).Password
$profile = @{
    Password = $plain
    ForceChangePasswordNextSignIn = $true
}
Update-MgUser -UserId "user@contoso.com" -PasswordProfile $profile
```

Replace `user@contoso.com`. Close the window when you are done so the temporary password is not left on screen. Do not write the password into the ticket. Record that a reset was completed and how it was delivered.

### Reset an on-premises Active Directory account

Run this from a workstation that has the Active Directory module and your delegated rights. Replace `username` with the sAMAccountName.

```powershell
Import-Module ActiveDirectory
Set-ADAccountPassword -Identity "username" -Reset -NewPassword (Read-Host "Unique temporary password" -AsSecureString)
Set-ADUser -Identity "username" -ChangePasswordAtLogon $true
Get-ADUser -Identity "username" -Properties LockedOut, PasswordExpired, PasswordLastSet |
    Format-List SamAccountName, LockedOut, PasswordExpired, PasswordLastSet
```

If `LockedOut` is `True`, unlock as well. A password reset does not always clear a lockout by itself on every configuration. See [account lockout](account-lockout.md).

```powershell
Unlock-ADAccount -Identity "username"
```

### Hybrid accounts

Many work accounts are synced. Check whether the user is on-premises synced before you pick a console.

- If password writeback is enabled, an Entra ID reset can update Active Directory. The portal states when writeback applies. If the cloud reset succeeds but the on-premises password still fails, treat that as a sync or writeback problem and escalate. Do not keep issuing new temporary passwords.
- If writeback is not enabled, reset the password in Active Directory and wait for the normal sync cycle, or ask identity to run a delta sync. Cloud sign-in can keep using the old password until that sync lands. Tell the user that, and do not describe it as "the reset failed" while sync is still pending.
- Password hash sync and pass-through authentication feel the same to the caller. You do not need to reconfigure either one to finish a single reset.

### Deliver the temporary password

Use the channel your desk already approved: in person, a callback to a number stored on the account, or a manager who has already been verified. Do not email a password to the mailbox that the user cannot open. Do not send it to a personal address unless that is the documented process for that request type.

Ask the user to change it immediately and to update any phone, VPN client, or mapped drive that stored the old password. Those saved secrets are the usual reason a fresh password "locks me right back out."

## Verify the fix

- The user signs in to a work resource they actually need (Microsoft 365 portal, the PC, or web mail) and sets a new password.
- You saw the sign-in succeed, or the user read back a detail only a successful sign-in would show, such as a recent message subject they were expecting. Do not ask them to reveal the new password.
- If MFA is required and not registered, verification is not complete until [MFA enrollment](mfa-enrollment.md) is done.
- For a hybrid reset done in Active Directory, confirm cloud sign-in after sync, not only the domain-joined PC, if the user also works in the browser.

## Escalation criteria

Escalate to identity or tier 2 when:

- The account is privileged, disabled, or you cannot tell which directory is authoritative.
- Graph or the portal returns access denied, or `Set-ADAccountPassword` returns access denied.
- A cloud reset and an on-premises reset disagree, or the password still fails after a confirmed sync.
- The user completed a reset and immediately receives MFA prompts they did not start. Stop resetting and follow [phishing report handling](../security/phishing-report-handling.md).
- SSPR is failing for many users. That is a service issue, not a string of individual resets.

Include the UPN, the directory you updated, the time of the reset, whether change-at-next-sign-in was set, and the exact error. Do not include the temporary password.

## What to tell the customer

"I verified your identity and set a temporary password. It works once, and then you will be asked to choose your own. I will not put the password in the ticket or in email. After you change it, update the password on your phone and VPN if they still have the old one, or the account can lock. I will stay while you sign in."

## Related articles

- [MFA enrollment](mfa-enrollment.md)
- [Account lockout](account-lockout.md)
- [Expired or rejected password](expired-password.md)
- [Mapped drives](../windows/mapped-drives.md)
- [Ticket notes](../desk-templates/ticket-notes.md)

## References

- [Microsoft Entra self-service password reset](https://learn.microsoft.com/en-us/entra/identity/authentication/concept-sspr-howitworks)
- [Update-MgUser](https://learn.microsoft.com/en-us/powershell/module/microsoft.graph.users/update-mguser)
- [Set-ADAccountPassword](https://learn.microsoft.com/en-us/powershell/module/activedirectory/set-adaccountpassword)
- [Unlock-ADAccount](https://learn.microsoft.com/en-us/powershell/module/activedirectory/unlock-adaccount)

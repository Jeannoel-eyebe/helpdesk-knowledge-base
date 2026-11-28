# Expired or rejected password

| Field | Detail |
| --- | --- |
| Article ID | HD-ACC-004 |
| Product | Active Directory password expiry, Microsoft Entra ID, Windows sign-in |
| Tier | 1 |
| Last reviewed | 2026-11-28 |

## Summary

Separate "password expired," "password incorrect," and "account locked" before you reset anything. An expired password is fixed by a change, which the user can often do themselves. A reset is for when they cannot complete that change. Maximum password age is a policy value. Read it. Do not assume 90 days.

## Symptoms

- Windows says the password has expired and must be changed.
- The user changed the password on a PC, and the phone or VPN still rejects it.
- The error is "username or password is incorrect" and the account is not locked.
- A remote user never sees the expiry prompt because the VPN requires the current password before Windows can show the change dialog.

## Likely causes

- Maximum password age was reached. Fine-grained password settings can expire one group sooner than the domain default.
- The user is typing the old password, has Caps Lock on, or has the wrong keyboard layout.
- The password was changed, but a second device is still using the previous one. That often becomes a [lockout](account-lockout.md).
- The account is cloud-only and the password is not set to expire, so "expired" is the wrong theory. Confirm in the directory.
- "Incorrect password" after a hybrid change is sync delay. See [password reset](password-reset.md).

## Gather first

- The exact sentence on the screen. "Expired," "incorrect," and "locked" are different articles.
- Whether they know the current password.
- Whether they can reach a domain-joined PC on the internal network, or only a browser and a VPN.
- UPN and, for Active Directory, whether you can read `PasswordExpired` and `PasswordLastSet`.

## Resolution

### User knows the current password and Windows offers a change

Let them change it on the expiry prompt. The new password must meet the policy (length, complexity, and history are all policy). If Windows rejects the new password, read the rejection. It usually means the password was used before or does not meet complexity. Do not turn history off.

On a domain-joined PC that is already signed in, they can press **Ctrl+Alt+Delete** and choose **Change a password**.

### User knows the password but is remote

A VPN that requires the old password can block the Windows expiry dialog. Options that stay inside normal tools:

- If web mail or another browser app still accepts the current password, change it in the security info or account page your tenant provides, then connect the VPN with the new password.
- If nothing will accept the password because it is already expired and there is no browser change page, do a helpdesk reset with change-at-next-sign-in, using [password reset](password-reset.md). That is a reset, so verify identity first.

### Confirm expiry in Active Directory

```powershell
Import-Module ActiveDirectory
Get-ADUser -Identity "username" -Properties PasswordExpired, PasswordLastSet, PasswordNeverExpires, LockedOut |
    Format-List SamAccountName, PasswordExpired, PasswordLastSet, PasswordNeverExpires, LockedOut
```

`PasswordNeverExpires` should be rare and is not something tier 1 flips to close a ticket. If a user account is set that way by mistake, escalate. Service accounts are an identity decision.

To see when it expires, including fine-grained policy, query the computed attribute and convert it:

```powershell
Get-ADUser -Identity "username" -Properties "msDS-UserPasswordExpiryTimeComputed" |
    Select-Object SamAccountName,
        @{
            Name = "PasswordExpires"
            Expression = {
                [datetime]::FromFileTime($_."msDS-UserPasswordExpiryTimeComputed")
            }
        }
```

A value of `0` or a far-future file time can mean the password does not expire. If the conversion throws, report the raw attribute and escalate rather than guessing.

### Incorrect password, not expired

Do not reset immediately if the user thinks they know it.

- Watch them type it once. Check Caps Lock and that the username is the work UPN, not a personal email address.
- Ask when they last changed it and which device they used.
- Check lockout before the fifth retry. You can cause the lockout you are trying to avoid.
- If they no longer know it, switch to [password reset](password-reset.md).

### After a successful change

Remind them to update the phone, softphone, VPN, and any mapped-drive credential. Have them sign in once to the PC and once to a cloud app if they use both, so you are not leaving a half-updated hybrid password.

## Verify the fix

- The directory no longer shows `PasswordExpired` as `True`, or the user completed the change prompt and reached the desktop or portal.
- A second device they rely on was either updated or signed out so it cannot keep guessing.
- You did not clear "password never expires" or weaken the policy to make the prompt go away.

## Escalation criteria

- The computed expiry does not match what the user experiences (expired in the cloud, valid on the PC, or the reverse) after sync has had time to run.
- `PasswordNeverExpires` is set on a normal user account and you need a policy decision.
- The change prompt accepts the new password and sign-in still returns incorrect. Capture `PasswordLastSet` and escalate as a sync or writeback issue.
- The user is a privileged or service account.

## What to tell the customer

"Your password reached its age limit, so Windows is asking you to pick a new one. That is different from a lock. Choose a new password you have not used here before. Then update your phone and VPN so they stop trying the old one."

## Related articles

- [Password reset](password-reset.md)
- [Account lockout](account-lockout.md)
- [VPN](../networking/vpn.md)
- [Mapped drives](../windows/mapped-drives.md)

## References

- [Get-ADUser](https://learn.microsoft.com/en-us/powershell/module/activedirectory/get-aduser)
- [Microsoft Entra password policies](https://learn.microsoft.com/en-us/entra/identity/authentication/concept-sspr-policy)

# Clear an account lockout

| Field | Detail |
| --- | --- |
| Article ID | HD-ACC-003 |
| Product | Active Directory account lockout, Microsoft Entra ID smart lockout |
| Tier | 1 for one unlock after a known cause. 2 when it repeats or the caller computer is unknown |
| Last reviewed | 2026-11-28 |

## Summary

Unlock the account after you identify why it locked. An unlock that is not followed by a cause check will lock again within minutes if a phone, a mapped drive, or a scheduled task is still offering the old password. Do not raise the lockout threshold and do not disable lockout to stop the calls.

## Symptoms

- The sign-in error says the account is locked.
- The user was just unlocked and locks again without typing a password.
- Several failed attempts happened after a password change.
- Entra ID shows a smart lockout, which can look like a bad password even when the on-premises account is not locked.

## Likely causes

- The user mistyped the password, often with Caps Lock on, or is using the previous password.
- A mobile mail app, VPN client, or mapped drive stored the old password and is retrying.
- A stale credential in Windows Credential Manager.
- A service or scheduled task running as that user.
- Someone else is guessing the password. Repeated lockouts from an unknown computer name are a reason to escalate, not a reason to unlock faster.

Lockout duration and the bad-password threshold are set by domain policy or by a fine-grained password policy. Read the policy if you have access. Do not quote a number from memory. Entra smart lockout is separate from the on-premises counter and uses its own thresholds, which Microsoft can change. Treat the portal message as the source of truth.

## Gather first

- UPN or sAMAccountName, the exact error, and the time of the last successful sign-in if the user knows it.
- Whether they changed the password today.
- Devices that store the password: phone mail, home PC, VPN, softphone, mapped drives.
- Whether one person is affected or many. Many accounts locking together is an incident, not a password-coaching call.

## Resolution

### See the lock before you clear it

On-premises, from a session with the Active Directory module:

```powershell
Import-Module ActiveDirectory
Search-ADAccount -LockedOut -UsersOnly |
    Where-Object { $_.SamAccountName -eq "username" } |
    Format-List SamAccountName, LockedOut
Get-ADUser -Identity "username" -Properties LockedOut, lockoutTime, badPwdCount, LastBadPasswordAttempt, PasswordLastSet |
    Format-List SamAccountName, LockedOut, lockoutTime, badPwdCount, LastBadPasswordAttempt, PasswordLastSet
```

`badPwdCount` is not a reliable domain-wide total. Each domain controller keeps its own count. `LastBadPasswordAttempt` is more useful as a timestamp than as a full history.

The event that names the source computer is **4740** ("A user account was locked out") on the domain controller that locked the account, which is often the PDC emulator:

```powershell
Get-ADDomain | Select-Object PDCEmulator
```

Tier 1 often cannot read that Security log. If you cannot, say so in the ticket and still ask the user about phones and saved passwords. Do not skip the question just because you cannot see event 4740.

In Entra ID, review the user's sign-in log if your role can. Note the application, the IP location only as the log displays it, and the failure reason. Do not copy a long token or a password from a log into the ticket. Sign-in logs do not contain the password.

### Unlock once, then stop the retry

```powershell
Unlock-ADAccount -Identity "username"
```

`Unlock-ADAccount` does not change the password. If the user has forgotten it, reset it using [password reset](password-reset.md) and then unlock if `LockedOut` is still true.

Ask the user to update or sign out of clients that might retry:

- Phone mail profile (remove and re-add, or update the password in the mail app).
- VPN client. Disconnect it before the next sign-in test.
- Mapped drives and Credential Manager. See [mapped drives](../windows/mapped-drives.md). On the PC, `cmdkey /list` shows saved credentials. Delete only the entry for the server that is failing, not every credential on the machine.
- A second PC at home that was signed in with the old password.

Have the user wait and sign in once, slowly, with Caps Lock checked. If it locks again immediately, something is still retrying. Unlocking a second and third time without finding that client hides a guessing attempt. Escalate instead.

### Entra smart lockout

If the on-premises account is not locked but cloud sign-in says the account is locked, you are looking at smart lockout or a cloud-only failure. Waiting for the lockout window can clear a mistake. You can also reset the password through a path that clears the cloud lock, which an administrator password reset does for Entra accounts. Do not disable smart lockout. If the sign-in log shows unfamiliar locations and the user did not travel, escalate to security rather than coaching them to retry.

### Kerberos tickets after a password change

A domain PC can keep using an old ticket and look like a lockout or an access-denied loop. After the user has the new password and stored credentials are cleared, signing out of Windows or rebooting is the safe way to flush tickets. `klist purge` drops Kerberos tickets for that logon session. Use it only when you understand that the user may need to lock and unlock Windows (or sign in again) to get new tickets. Do not run it on a server session you do not own.

## Verify the fix

- `Get-ADUser` shows `LockedOut` as `False`, or the Entra sign-in log shows a success after the failure.
- The user completes one sign-in to the resource they called about.
- You waited long enough to see that it did not lock again, or you confirmed the old-password client was updated.
- The ticket states the likely source (mistype, phone, mapped drive, or unknown) in the user's words plus what you checked.

## Escalation criteria

- The account locks again within minutes and the user is not typing a password.
- Event 4740, if you can see it, names a computer the user does not recognize.
- Many users lock at once, or lockouts continue outside business hours with no matching caller.
- The account is privileged or is a service account. Do not unlock a service account and walk away. The service will lock it again, and the service is now down.
- You do not have rights to unlock, or the unlock cmdlet returns access denied.

Send identity or security the username, timestamps, whether a password was changed today, devices the user updated, and any source computer name you actually saw. Do not send a password.

## What to tell the customer

"Your account locked because something tried the wrong password too many times. I unlocked it. Before you try again, we need to update the phone, VPN, or drive that might still have the old password. If it locks again by itself, I will escalate instead of unlocking it over and over."

## Related articles

- [Password reset](password-reset.md)
- [Expired or rejected password](expired-password.md)
- [Mapped drives](../windows/mapped-drives.md)
- [VPN](../networking/vpn.md)
- [Phishing report handling](../security/phishing-report-handling.md)

## References

- [Unlock-ADAccount](https://learn.microsoft.com/en-us/powershell/module/activedirectory/unlock-adaccount)
- [Search-ADAccount](https://learn.microsoft.com/en-us/powershell/module/activedirectory/search-adaccount)
- [Audit event 4740, account locked out](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/auditing/event-4740)
- [Microsoft Entra smart lockout](https://learn.microsoft.com/en-us/entra/identity/authentication/howto-password-smart-lockout)

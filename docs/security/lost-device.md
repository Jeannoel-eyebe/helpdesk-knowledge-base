# Lost or stolen device

| Field | Detail |
| --- | --- |
| Article ID | HD-SEC-003 |
| Product | Entra ID, Intune, and user accounts tied to a missing device |
| Tier | 1 for intake, session revoke, and password. The device owner for wipe |
| Last reviewed | 2026-11-28 |

## Summary

Cut off sign-in from the missing device, then confirm you have the right hardware before anyone sends a wipe. A wipe on the wrong serial number destroys someone else's data. A full wipe can also destroy personal data on a phone that was enrolled as personal. Slow down on the wipe. Do not slow down on the password and the sessions.

## Symptoms

- The user lost a laptop or phone, or it was stolen.
- A device is missing from a bag and the user hopes it is at home. You still start identity protection if the device has mail on it and they cannot put hands on it during the call.
- A "found" device turns up later and they want it trusted again.

## Likely causes

This is not a troubleshooting puzzle. The risks are an open session, saved passwords, and data on the disk. BitLocker or FileVault reduces the data risk only when encryption was actually on and the key is not with the thief. You often will not know that on the call. Assume the session is the urgent part.

## Gather first

- Who is calling, verified the same way you would verify a password reset. A thief who has the laptop should not be able to call in and redirect the wipe or the password.
- User UPN, device type, serial or phone number, and when they last saw it.
- Whether the disk was encrypted, if you can see that in Intune or Entra without guessing.
- Whether the device is corporate-owned or a personal phone with work mail only.

Look up the device in Intune or Entra by serial, not by a friendly name like "Surface," if you have that access. If you do not, escalate the device action and still do the account actions you are allowed to do.

## Resolution

### Account first

From a PC that is not the missing one:

1. Reset the password. See [password reset](../accounts-access/password-reset.md).
2. Revoke sessions so refresh tokens die.

    ```powershell
    Connect-MgGraph -Scopes "User.RevokeSessions.All"
    Revoke-MgUserSignInSession -UserId "user@contoso.com"
    ```

3. If MFA might have been approved on the missing phone, replace that method using [MFA enrollment](../accounts-access/mfa-enrollment.md). Remove the lost phone's method after the user has a working method on a phone they hold.
4. Ask about other clients that stored the password: home PC, softphone, tablet. Those will lock the new password out if you ignore them. See [account lockout](../accounts-access/account-lockout.md).

### Device second

A remote wipe or retire in Intune is destructive.

In the Intune admin center the current path is **Devices > All devices**, open the device, then **Remove data > Wipe**. Help Desk Operator is one role Microsoft documents as allowed to run Wipe. Menu names move. Read the confirmation. Wipe restores factory settings and removes data. Retire is a different action and is the one that can remove only the work profile. Do not tap the first destructive button you see.

- Match serial, user, and last check-in time out loud with a second person if your process requires it. At minimum, match them yourself against the ticket and wait if two devices have similar names.
- If your role cannot wipe, send the serial, the Intune device name, and the user's confirmation to the team that can. Do not borrow a Global Admin session to do it yourself.

If the device was not enrolled, you cannot remote-wipe it. Say that plainly. The password revoke is then the control you actually have. Advise the user to change passwords that were saved in the browser only after the work account is reset, and to watch their personal accounts if the browser synced them. You cannot sign them out of a personal Google or Apple account they will not let you see. Tell them to do it from another device.

Apple Activation Lock and Find My are the user's or the company's Apple ID, depending on who supervised the device. Do not ask the user to share an Apple ID password with you. The team that supervised the device uses their own console. A personal Find My location is the user's to check, not something you log into.

### If the device is found

Do not silently mark it compliant. Security or the device owner decides whether to trust it. Until then it stays untrusted: no "just sign back in on the train." If it was wiped, the user goes through the normal enrollment and [imaging checklist](../hardware/imaging-checklist.md) as a new hand-off.

## Verify the fix

- The user signed in on a remaining device with the new password and MFA.
- Sessions were revoked, and you recorded the time.
- Either a wipe or retire was submitted against a serial you read back, or you documented that the device is not enrolled and no remote wipe was possible.
- The ticket does not contain a BitLocker recovery key or the new password.

## Escalation criteria

- The device holds data your process treats as sensitive, or it is a shared finance or executive machine. Use the data classification your employer actually has, and say that scope in the escalation.
- Encryption status is unknown and the device is corporate.
- Two devices match the description. Stop the wipe.
- The user also typed work passwords into sites from that device earlier in the day. Combine this with [phishing report handling](phishing-report-handling.md).
- You cannot verify the caller.

## What to tell the customer

"I am going to change your password and sign out sessions everywhere first, so the missing device cannot keep mail open. I will look up the serial before anyone wipes a device, because a wipe erases it. If we cannot reach the device through management, I will say so. The password change is still worth doing."

## Related articles

- [Password reset](../accounts-access/password-reset.md)
- [MFA enrollment](../accounts-access/mfa-enrollment.md)
- [Phishing report handling](phishing-report-handling.md)
- [Imaging checklist](../hardware/imaging-checklist.md)
- [New-hire IT checklist](../desk-templates/new-hire-it-checklist.md)

## References

- [Wipe devices with Microsoft Intune](https://learn.microsoft.com/en-us/intune/device-management/actions/wipe)
- [Revoke user sessions](https://learn.microsoft.com/en-us/entra/identity/users/users-revoke-access)
- [Revoke-MgUserSignInSession](https://learn.microsoft.com/en-us/powershell/module/microsoft.graph.users.actions/revoke-mgusersigninsession)

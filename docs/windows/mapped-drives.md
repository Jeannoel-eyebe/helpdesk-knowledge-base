# Mapped drives

| Field | Detail |
| --- | --- |
| Article ID | HD-WIN-005 |
| Product | Windows SMB client, Group Policy drive maps |
| Tier | 1 for one user. The file-server owner when the share is down for many users |
| Last reviewed | 2026-11-28 |

## Summary

A red X on a drive letter is a symptom. Find out whether the path is unreachable, the password is stale, or Group Policy has not applied since sign-in. Do not enable SMB1 to make an old device appear. That protocol is unsafe, and turning it on is a security exception, not a helpdesk shortcut.

## Symptoms

- A drive letter is missing, or File Explorer shows it as Disconnected.
- The error is "access denied," "the network path was not found," or "the local device name is already in use."
- The drive works on site and fails at home, or the reverse.
- It disappeared after a password change.

## Likely causes

- The VPN is not connected, and the share is internal. See [VPN](../networking/vpn.md).
- Credential Manager still has the old password. Windows will try it, fail, and can lock the account. See [account lockout](../accounts-access/account-lockout.md).
- The map comes from Group Policy and applies at sign-in. A `gpupdate` while the session is open does not always recreate the letter until the next sign-in.
- The share or the server is offline. If nobody can open it, stop editing the workstation.
- The letter is already used by another device, including a card reader or a leftover mapping.

## Gather first

- The letter and the UNC path (`\\server\share`), from the ticket or from `net use`.
- The exact error.
- Whether the user changed a password today.
- Whether a coworker on the same share can open it.
- Whether the user is on the internal network or only on VPN.

## Resolution

### See what Windows already has

In Command Prompt:

```cmd
net use
```

Or in PowerShell:

```powershell
Get-SmbMapping | Select-Object LocalPath, RemotePath, Status
Test-Path "\\server\share"
```

Replace the UNC with the path from the ticket. `Test-Path` returning `False` means this session cannot see that share. It does not by itself say why.

If `net use` shows `Unavailable` or `Disconnected`, try to open the UNC directly in File Explorer. If the UNC opens and the letter does not, the mapping is stale and can be recreated. If the UNC also fails, fix the path, the password, or the network before you assign a letter.

### Stale password

List saved credentials and delete only the one for this server:

```cmd
cmdkey /list
cmdkey /delete:Domain:target=server
```

The target string must match a line from `cmdkey /list`. Deleting every credential signs the user out of unrelated apps. After you delete the stale entry, open the UNC again and let Windows prompt for the new password. Do not check "remember" until that prompt succeeds once.

If the account is already locked, unlock it only after this credential is cleared, or the phone or the drive will lock it again.

### Recreate one mapping

After the UNC opens:

```cmd
net use Z: /delete
net use Z: \\server\share /persistent:yes
```

Use the letter the user actually needs. `/persistent:yes` restores it at the next sign-in. Do not persist a mapping that only works on VPN without telling the user it will show a red X when the tunnel is down. That red X is expected in that case, not a new incident.

PowerShell form:

```powershell
New-SmbMapping -LocalPath "Z:" -RemotePath "\\server\share" -Persistent $true
```

### Group Policy maps

If the drive is supposed to appear from policy and `net use` does not list it:

```cmd
gpresult /r
gpupdate /force
```

Read `gpresult` for a failure to contact a domain controller. Then sign the user out and back in. User drive-map policies apply at sign-in. Tell the user their applications will close.

Do not add a manual persistent map on top of a Group Policy map for the same letter. The two will fight at the next logon.

### Access denied while the path exists

The share is reachable and the password works, but NTFS or share permissions refuse the user. Confirm you are testing with their account, not an admin account. An admin test that succeeds does not prove the user has access. Escalate to the data owner with the UNC, the username, and the time. Do not add the user to an admin group so they can open a department share.

### SMB1

If an old copier or appliance only speaks SMB1, leave the workstation's SMB1 feature off and escalate. Document the device name and the exact error (`You can't connect to the file share because it's not secure`). The security team decides whether that device is replaced or isolated. Enabling SMB1 on a fleet of PCs is not the close of this ticket.

## Verify the fix

- The user opens a file they need from that letter, not only the root of the share.
- `Get-SmbMapping` shows the status you expect.
- If the fix was a password update, the account is not locked five minutes later.
- You recorded the UNC. "Mapped the drive" without the path is not a useful note.

## Escalation criteria

- The UNC fails for every user you can ask, or the server does not answer on the network.
- `gpresult` cannot find a domain controller while other internal PCs can.
- Access is denied for a share the ticket says the user should have.
- The only workaround anyone knows is SMB1.
- The path uses DFS and the name resolves to a server in the wrong site. Capture `dfsutil` or the referral only if those tools are already on the PC. Otherwise escalate with the DFS path and the site. Do not install extra toolkits on the user's PC to satisfy curiosity.

## What to tell the customer

"The drive letter is a shortcut to a folder on a server. I am going to open that folder directly, clear a saved password if Windows is still using the old one, and put the letter back only after the folder opens. If the server is down for everyone, I will escalate that instead of rebuilding your PC."

## Related articles

- [Account lockout](../accounts-access/account-lockout.md)
- [Password reset](../accounts-access/password-reset.md)
- [VPN](../networking/vpn.md)
- [No internet](../networking/no-internet.md)
- [Printers](printers.md)

## References

- [net use](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2008-R2-and-2008/gg651155%28v=ws.10%29)
- [New-SmbMapping](https://learn.microsoft.com/en-us/powershell/module/smbshare/new-smbmapping)
- [cmdkey](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/cmdkey)

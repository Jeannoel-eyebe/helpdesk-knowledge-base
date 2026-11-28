# Windows Update failures

| Field | Detail |
| --- | --- |
| Article ID | HD-WIN-003 |
| Product | Windows Update on Windows 10 and Windows 11 |
| Tier | 1 for troubleshooter, space, and one component reset. 2 for component-store failures |
| Last reviewed | 2026-11-28 |

## Summary

Record the error code and whether this is a monthly quality update or a feature update. Free space, a pending restart, time skew, and a proxy or VPN cause a large share of failures. Resetting the Windows Update download cache is a later step, not the opening move, and it is not a license to disable the service.

## Symptoms

- Settings shows "We couldn't install updates" and a code such as `0x80070002` or `0x8024402C`.
- The PC installs, reboots, and rolls the update back.
- Windows Update has said "pending restart" for days.
- A feature update downloads and then fails during setup.

## Likely causes

- Not enough free space. Feature updates commonly need on the order of 20 GB free. The setup error is the authority if it says the disk is full. Check Storage rather than trusting a fixed number for every model.
- The clock is wrong, so the PC cannot validate update connections.
- A VPN, proxy, or captive portal is intercepting the download. See [captive portal](../networking/captive-portal.md) and [VPN](../networking/vpn.md).
- A corrupted download in the SoftwareDistribution cache.
- A driver that blocks a feature update. Those failures often roll back with a code in the `0xC1900101` family. Treat that family as "setup failed, often a driver," and read the setup log rather than swapping random drivers.
- The Windows Update service or Background Intelligent Transfer Service is stopped or disabled by a management tool. Find out why before you force it on. A disabled service may be policy.

Do not publish a private list of "what every code means." Capture the hexadecimal code and look it up for that incident.

## Gather first

- The full error code and the update KB number if one is shown.
- Quality update versus feature update (for example a move to a new Windows 11 version).
- Free space on the system drive.
- Whether other PCs on the same network are updating today.
- Whether the organization uses WSUS, Intune, or Windows Autopatch. A PC that "sees no updates" may be healthy and deferred by policy. Do not override deferrals to clear a ticket.

## Resolution

### Correct the basics

1. Restart if a restart is pending. Updates cannot finish while one is waiting.
2. Set the time to automatic. A clock that is hours off will fail secure downloads.
3. Disconnect a VPN for one test download if policy allows the PC to reach Windows Update directly. Reconnect after the test.
4. If the browser cannot open normal sites, fix [no internet](../networking/no-internet.md) first.
5. Clear obvious low-disk conditions with [low disk space](low-disk-space.md). Do not delete `C:\Windows\WinSxS` by hand.

### Run the built-in troubleshooter

**Settings > System > Troubleshoot > Other troubleshooters > Windows Update > Run.** Let it finish. Retry the same update once. If it installs, you are done. Write down any code the troubleshooter reported.

### Repair the component store, then system files

When an update fails with a servicing error and the troubleshooter did not fix it, Microsoft’s documented order is DISM RestoreHealth and then System File Checker. The PC needs a working path to Windows Update, or DISM has nothing to repair from.

```powershell
DISM /Online /Cleanup-Image /RestoreHealth
sfc /scannow
```

Reboot and try the update once more.

### Reset the download cache once

Do this when the error points at a bad download or when the same package fails twice after the steps above. Stop the services, rename the cache folders, and start the services. Do not delete `catroot2` while Cryptographic Services is running. Renaming is the safer documented action.

From an elevated Command Prompt:

```cmd
net stop bits
net stop wuauserv
net stop cryptsvc
ren %systemroot%\SoftwareDistribution SoftwareDistribution.old
ren %systemroot%\System32\catroot2 catroot2.old
net start cryptsvc
net start bits
net start wuauserv
```

If a rename says the folder is in use, reboot and run the block once more. If `SoftwareDistribution.old` already exists from an earlier attempt, rename today's folder to a name that includes the date instead of overwriting the old backup. Windows rebuilds the original folder names on the next update scan.

Then check for updates in Settings. Do not run unofficial reset scripts.

### Produce a log only if you are escalating

`Get-WindowsUpdateLog` writes a readable `WindowsUpdate.log` on the desktop of the account that runs it. It can take several minutes. Component-Based Servicing detail is in `C:\Windows\Logs\CBS\CBS.log`. You do not need to read the entire CBS log on the call. Note the path and the timestamp of the failure for tier 2.

## Verify the fix

- **Settings > Windows Update > Update history** shows the KB as successfully installed, or the feature update completed and `winver` shows the expected version.
- You rebooted after the install.
- The user can open the application they actually needed. An update that installs and breaks a line-of-business app is a new incident, not a successful close.
- Services `wuauserv` and `bits` are running and were not left disabled.

## Escalation criteria

- DISM RestoreHealth fails, or SFC cannot repair files.
- The same feature update rolls back, especially with a `0xC1900101` code, after space and drivers from the vendor have been checked.
- Updates are managed and the PC is correctly deferred. Escalate to the team that owns the ring, with the hostname and the KB the user is waiting on.
- Many PCs fail the same KB on the same day. Stop one-by-one cache resets and raise one incident.
- The only copy of the user's files is on this PC and a feature update is about to reset the device. Confirm backup or known-folder move before you retry setup.

Include the KB, the hexadecimal code, free space, whether a VPN was in the path, and the result of DISM and the troubleshooter.

## What to tell the customer

"The update is failing with a specific code. I am going to check disk space and the network, run Microsoft's troubleshooter, and retry once. If it still fails I will collect the code for the next tier instead of running random repair tools."

## Related articles

- [Low disk space](low-disk-space.md)
- [No internet](../networking/no-internet.md)
- [VPN](../networking/vpn.md)
- [BSOD triage](bsod-triage.md)

## References

- [Additional resources for Windows Update](https://learn.microsoft.com/en-us/troubleshoot/windows-client/installing-updates-features-roles/additional-resources-for-windows-update)
- [DISM RestoreHealth](https://learn.microsoft.com/en-us/windows-hardware/manufacture/desktop/repair-a-windows-image)
- [Get-WindowsUpdateLog](https://learn.microsoft.com/en-us/powershell/module/windowsupdate/get-windowsupdatelog)

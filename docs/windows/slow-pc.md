# Slow PC

| Field | Detail |
| --- | --- |
| Article ID | HD-WIN-001 |
| Product | Windows 10 and Windows 11 |
| Tier | 1 for one PC. 2 if a login script or update is hitting a whole group |
| Last reviewed | 2026-11-28 |

## Summary

Find the resource that is actually saturated (CPU, memory, disk, or network) and the process or pending condition behind it. Do not install cleaner or registry utilities. Do not disable antivirus to make a PC feel faster.

## Symptoms

- Sign-in succeeds, then the desktop stays on the welcome screen or takes minutes to become usable.
- File Explorer, Outlook, or a browser freezes in bursts.
- The fan is loud, or Task Manager shows a resource near 100 percent while the user is idle.
- Only one application is slow. That is an application issue, not a "slow PC," once you have confirmed it.

## Likely causes

- Low free space on the system drive. Windows and Outlook both degrade when the disk is nearly full. See [low disk space](low-disk-space.md).
- A runaway process, a browser with many tabs, or a sync client (OneDrive, a large Outlook OST).
- Too many startup programs.
- A pending reboot after updates.
- Failing disk. Intermittent hangs plus rising disk queue time matter more than a generic "defrag" step. Solid-state drives are not fixed by defragmenting them.
- The PC is fine and the line or VPN is not. Test a local action (opening Notepad, a file on the desktop) before you blame the hardware.

## Gather first

- When it started, and what changed (update, new software, moved to VPN, dropped the laptop).
- One user or many. Many users at one site points at a server, a login script, or the network.
- Whether the slowness continues with the VPN disconnected and with the network unplugged. Do this only if the user can work offline for the test, and plug them back in.
- Approximate free space on `C:`.

## Resolution

### Look at the live bottleneck

Open Task Manager (**Ctrl+Shift+Esc**), then **Processes**. Sort by CPU, Memory, and Disk. Note the top process name and whether it is the user's app or something they do not recognize.

Resource Monitor (`resmon`) shows which files a process is hitting. Use it when disk stays busy and Task Manager only says "System" or "Antimalware Service Executable." A short Defender scan can peg the disk. Let a scan finish. Do not set real-time protection to off.

PowerShell equivalents you can paste into the ticket:

```powershell
Get-CimInstance Win32_OperatingSystem |
    Select-Object @{
        Name = "FreePhysicalMB"
        Expression = { [math]::Round($_.FreePhysicalMemory / 1024) }
    }, LastBootUpTime
Get-Process | Sort-Object CPU -Descending | Select-Object -First 8 Name, Id, CPU
Get-CimInstance Win32_LogicalDisk -Filter "DriveType=3" |
    Select-Object DeviceID,
        @{ Name = "FreeGB"; Expression = { [math]::Round($_.FreeSpace / 1GB, 1) } },
        @{ Name = "SizeGB"; Expression = { [math]::Round($_.Size / 1GB, 1) } }
```

If free space on the system drive is only a few gigabytes, switch to [low disk space](low-disk-space.md) before you edit startup items.

### Startup programs

In Task Manager, open **Startup apps** (Windows 11) or **Startup**. Disable only items the user recognizes as nonessential (chat clients, game launchers, vendor updaters they do not need at boot). Leave security software, VPN if they need it to work, and audio or dock software enabled until you know it is safe.

After a change, reboot once and judge the desktop they actually use. One change at a time.

### Pending reboot and update load

A PC that has not rebooted in weeks will look "slow" on the day updates finally apply. Check **Settings > Windows Update** for a pending restart. Schedule it with the user. Do not force a restart on a shared front-line workstation without the user's agreement.

If updates are failing and retrying, use [Windows Update failures](windows-update-failures.md) rather than killing the Windows Update service permanently.

### Disk health, not folklore

Run a quick SMART-style check where the drive reports it. Some USB disks and some RAID setups return blanks. Blanks are not a clean bill of health.

```powershell
Get-PhysicalDisk | Get-StorageReliabilityCounter |
    Select-Object DeviceId, Temperature, Wear, ReadErrorsTotal, WriteErrorsTotal
```

Rising read or write errors, or a drive that disappears from this list and from `Get-PhysicalDisk` as healthy, are escalation data. Do not "repair" that with a third-party cleaner.

`chkdsk /f` schedules a scan that delays the next boot and can take a long time. Use it when the file system is reporting errors, not as a routine response to slowness. Tell the user the next restart will wait.

### What you skip on purpose

- Registry cleaners, driver "updaters," and one-click optimizers.
- Disabling Superfetch, Windows Search, or Defender as a standard fix. Search indexing can be paused for a day if a user is in the middle of a known indexing storm, then turned back on. Record that you did it.
- BIOS updates during a slowness call. Firmware belongs in a planned change once you know the model needs it.

## Verify the fix

- The same action the user called about (opening Outlook, Explorer, their line-of-business app) finishes in a time they accept.
- Task Manager, while they do that action, no longer shows a saturated resource from the process you addressed.
- You rebooted if you changed startup items, and you recorded free space and the process name in the ticket.
- If you did not find a cause, say so. "Rebooted, user says it feels better" is a weak close. Note what you measured.

## Escalation criteria

- Disk reliability counters show errors, the drive is not detected, or you hear clicking from a mechanical drive. Stop heavy diagnostics and escalate for backup and replacement.
- High CPU or disk is a process nobody can identify, especially one that appeared with a security concern. Switch to [suspected malware first response](../security/suspected-malware-first-response.md). Do not keep killing it.
- Every PC at a site is slow at sign-in. Collect one hostname and one time, and escalate as a directory, profile, or network issue.
- The only slow application is hosted (a remote desktop or a web app) and the PC is idle in Task Manager. Escalate to that application's owner with a test from a second PC.

## What to tell the customer

"The computer is busy because of a specific program or because the disk is almost full. I am going to change one thing, restart if we need to, and have you try the same task again. I am not going to install a cleaner."

## Related articles

- [Low disk space](low-disk-space.md)
- [Windows Update failures](windows-update-failures.md)
- [Outlook cached mode and OST files](../email-office365/outlook-cached-mode.md)
- [BSOD triage](bsod-triage.md)
- [Troubleshooting methodology](../desk-templates/troubleshooting-methodology.md)

## References

- [Get-Process](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-process)
- [Get-StorageReliabilityCounter](https://learn.microsoft.com/en-us/powershell/module/storage/get-storagereliabilitycounter)

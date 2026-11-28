# BSOD triage

| Field | Detail |
| --- | --- |
| Article ID | HD-WIN-002 |
| Product | Windows 10 and Windows 11 stop codes (bug checks) |
| Tier | 1 to capture the code and recent changes. 2 or 3 to read a dump |
| Last reviewed | 2026-11-28 |

## Summary

Record the stop code and whether a driver, dock, or update changed just before the crash. Tier 1 does not need to debug a minidump. Reinstalling Windows is not the first response to one crash.

## Symptoms

- The screen shows a stop code such as `DRIVER_IRQL_NOT_LESS_OR_EQUAL` or `SYSTEM_SERVICE_EXCEPTION`, then restarts.
- The caller only saw a restart. Windows may still have written a bugcheck event.
- The PC crashes when a specific device is attached (dock, USB adapter, VPN client).
- It boots to a recovery screen and does not reach the desktop.

## Likely causes

- A driver, especially graphics, storage, network, VPN filter, or a dock chipset.
- A failing memory module or disk. Hardware faults often look like random codes.
- A recent cumulative update or BIOS change.
- Overheating, a loose memory module after a drop, or a dock that lost firmware compatibility.

The text on the screen is a clue, not a full diagnosis. Look up the code in Microsoft's bug check reference after you have written it down. Do not match a code from memory to a favorite fix.

## Gather first

- The stop code and any file name under "What failed," if the screen was visible. A photo from the user is enough.
- Whether Windows restarted on its own and whether they can sign in now.
- What changed: Windows Update, a new monitor or dock, a VPN install, a drop or liquid spill.
- One PC or many. Many PCs with the same code after the same update is an incident.

## Resolution

### If the PC is at a recovery screen and will not boot

Use the vendor's documented startup repair only after you have asked about unsaved work. **Shift** plus restart, or the recovery environment, leads to **Troubleshoot > Advanced options**. Startup Repair is the least destructive first try. System Restore is appropriate when a restore point exists and the user accepts rolling back recent installs. Do not choose Reset this PC, which removes apps and can remove files, during a first call.

Safe Mode is **Troubleshoot > Advanced options > Startup Settings > Restart**, then option **4** (Safe Mode) or **5** (Safe Mode with Networking). If it is stable only in Safe Mode, a third-party driver or startup app is more likely than a dead disk. Note that and escalate with the code if you are not sure which driver.

### If the PC boots, read the bugcheck

Event ID **1001** from `Microsoft-Windows-WER-SystemErrorReporting` in the System log contains the bugcheck code. Event ID **41** from Kernel-Power means the system rebooted without a clean shutdown. Event ID **6008** is the matching unexpected-shutdown message. ID 41 by itself does not prove a bugcheck. A held power button also produces it.

```powershell
Get-WinEvent -FilterHashtable @{ LogName = "System"; Id = 1001; StartTime = (Get-Date).AddDays(-14) } |
    Select-Object TimeCreated, @{ Name = "Message"; Expression = { $_.Message.Substring(0, [Math]::Min(400, $_.Message.Length)) } }
Get-WinEvent -FilterHashtable @{ LogName = "System"; Id = 41, 6008; StartTime = (Get-Date).AddDays(-14) } |
    Select-Object TimeCreated, Id, ProviderName
```

Small memory dumps, when they are enabled, land in `C:\Windows\Minidump`. Confirm the setting under **System > About > Advanced system settings > Startup and Recovery**. "Small memory dump" is the usual helpdesk setting. Do not upload a minidump to a random analyzer site. It can contain snippets of memory. Hand the file to your own tier 2 or security process if they ask.

Reliability Monitor (`perfmon /rel`) shows the crash next to installs and updates on a timeline. Use it to answer "what changed yesterday."

Recent updates:

```powershell
Get-HotFix | Sort-Object InstalledOn -Descending | Select-Object -First 10 HotFixID, Description, InstalledOn
```

`InstalledOn` is sometimes blank for components installed by other channels. Also look at **Settings > Windows Update > Update history**.

### Narrow it before you repair Windows

1. If a dock, dongle, or new peripheral was added, shut down, remove it, and boot on the laptop panel alone. One successful day without the device is evidence. See [docking stations and displays](../hardware/docking-and-displays.md).
2. If the code appeared immediately after a specific driver install, roll that driver back in Device Manager if Windows still has the previous package. Do not download a driver from a search result. Use the PC vendor's support page for that exact model, or the driver Windows already offered.
3. If the disk is reporting errors, stop and follow the disk section of [slow PC](slow-pc.md). Running repair loops on a dying disk wastes the chance to copy the user's local files.
4. Memory symptoms (random codes, crashes that move after the case is opened) can justify Windows Memory Diagnostic (`mdsched.exe`). It reboots and takes the PC away from the user. Schedule it. A pass does not prove the RAM is good. A fail is enough to escalate for hardware replacement.

### File repair is a later step

When the PC boots, the hardware path above found nothing, and system files are a plausible cause, Microsoft's order is DISM and then System File Checker. Both take a long time. Tell the user, and plug in a laptop.

```powershell
DISM /Online /Cleanup-Image /RestoreHealth
sfc /scannow
```

Read the SFC result. "Did not find any integrity violations" means you do not keep running it. "Found corrupt files and successfully repaired them" needs one more reboot and a retest. If DISM cannot reach Windows Update, the PC may need another source for component repair. That is tier 2.

## Verify the fix

- The user can do the task that preceded the crash (dock, VPN, a specific app) through at least one normal work cycle.
- You recorded the stop code, the time, the last updates, and what you removed or rolled back.
- If you changed nothing because it was a single isolated restart, say that. One Kernel-Power event after a forced shutdown is not a bad motherboard.

## Escalation criteria

- The PC will not boot, or it bugchecks in Safe Mode.
- The same code returns after the new device is removed and a driver rollback.
- Disk or memory tests fail, or the stop code is `CRITICAL_PROCESS_DIED` together with disk errors.
- Several computers share the code after the same update. Pull the update deployment. Do not repair each PC from scratch.
- You suspect the crash is covering tampering or unwanted remote-access software. Isolate using [suspected malware first response](../security/suspected-malware-first-response.md).

Give tier 2 the hostname, stop code, bugcheck parameters from event 1001, minidump path if one exists, recent hotfix IDs, and any device you already removed.

## What to tell the customer

"Windows hit a protected error and restarted. I need the code on the blue or black screen, or the one in the log. We will undo the last hardware or driver change before anyone reinstalls Windows. If it keeps happening I will hand this to the next tier with that code, not with a guess."

## Related articles

- [Slow PC](slow-pc.md)
- [Windows Update failures](windows-update-failures.md)
- [Docking stations and displays](../hardware/docking-and-displays.md)
- [Suspected malware first response](../security/suspected-malware-first-response.md)

## References

- [Bug check code reference](https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/bug-check-code-reference2)
- [DISM operating system servicing](https://learn.microsoft.com/en-us/windows-hardware/manufacture/desktop/dism-operating-system-package-servicing-command-line-options)
- [System File Checker](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/sfc)

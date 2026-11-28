# Low disk space

| Field | Detail |
| --- | --- |
| Article ID | HD-WIN-006 |
| Product | Windows 10 and Windows 11 storage |
| Tier | 1 for user files and temporary files. 2 before you remove apps the business owns |
| Last reviewed | 2026-11-28 |

## Summary

Free space on the system drive until Windows, Outlook, and updates have room to work. Delete temporary files and ask the user about their own downloads. Do not delete `C:\Windows\WinSxS`, do not empty the Recycle Bin without telling the user, and do not "clean" a profile by removing AppData folders you do not recognize.

## Symptoms

- A storage warning, or apps that will not save.
- Windows Update fails and the error mentions space. See [Windows Update failures](windows-update-failures.md).
- Outlook will not start or will not send, and the OST is many gigabytes. See [cached mode and OST files](../email-office365/outlook-cached-mode.md).
- The PC is suddenly slow. A full disk is one cause. See [slow PC](slow-pc.md).

## Likely causes

- Downloads, videos, or a mailbox archive (PST) stored on the desktop.
- Recycle Bin, Teams cache, or browser caches.
- A user profile that redirected badly and filled `C:`.
- Component-store or Windows Update leftovers. These are real, and they are cleaned with DISM, not by hand.
- OneDrive or another sync client keeping a full local copy. That may be what the user wants. Ask before you free files that are only cached.

## Gather first

```powershell
Get-CimInstance Win32_LogicalDisk -Filter "DriveType=3" |
    Select-Object DeviceID,
        @{ Name = "FreeGB"; Expression = { [math]::Round($_.FreeSpace / 1GB, 1) } },
        @{ Name = "SizeGB"; Expression = { [math]::Round($_.Size / 1GB, 1) } }
```

Also note whether the user stores the only copy of their files on this PC. If they do, copying those files off is more important than deleting caches. Follow the backup method your organization already uses. Do not upload their documents to a personal cloud to "save the ticket."

## Resolution

### Show the user where the space went

**Settings > System > Storage** breaks down apps, temporary files, and documents. Start there. It is harder to delete the wrong thing when both of you can see the categories.

Empty **Temporary files** that Windows lists (Windows Update cleanup, thumbnails, delivery optimization files) after you explain that Store apps may need to be downloaded again if you clear the delivery optimization cache.

Empty the Recycle Bin only with the user's yes. It is their undo button.

### User data

Sort **Downloads** and the desktop by size with the user watching. Move or delete what they choose. A PST file on the desktop is a mailbox-export decision, not something you delete. Point them at [mailbox full](../email-office365/mailbox-full.md) if the mail is the bulk of the disk.

Do not move a roaming profile or a known-folder location onto a USB stick as the fix. The stick will disappear.

### Component store

If Storage still shows Windows using a very large amount after temporary files are cleared, analyze the component store. This does not delete user files.

```cmd
Dism.exe /Online /Cleanup-Image /AnalyzeComponentStore
Dism.exe /Online /Cleanup-Image /StartComponentCleanup
```

Run the cleanup only after Analyze reports that cleanup is recommended. It can take a long time. Do not cancel it and do not delete the WinSxS folder in File Explorer. Windows will not boot reliably if that folder is removed by hand.

### What not to remove

- `C:\Windows\System32`
- User profiles that are not the caller's, including `C:\Users\Public`, until you know what is in them
- Hibernation or page file changes as a casual space trick. `powercfg /hibernate off` disables hibernation and removes `hiberfil.sys`. Only do that when the user does not need hibernate and your standard build allows it. Record it.
- Old Windows installations (`Windows.old`) can be large and are removed from Storage under temporary files when Windows still offers that choice. Removing `Windows.old` deletes the rollback to the previous version. Say that out loud before you click it.

## Verify the fix

- Free space is high enough for the task that failed. For a feature update, plan on roughly 20 GB free and then read the setup error if it still complains.
- The user opened the app or retried the update that triggered the call.
- You listed what was removed, in categories, not "cleaned the PC."

## Escalation criteria

- Free space drops again within a day. Something is writing. Find the growing folder before you delete more. A path that grows under a temp directory the user does not recognize is an escalation, and if the files look like they do not belong, use [suspected malware first response](../security/suspected-malware-first-response.md).
- The system drive is failing SMART or `Get-PhysicalDisk` shows an unhealthy disk. Stop filling and emptying it. Escalate for replacement and data protection.
- Mail is the bulk of the disk and the user cannot delete enough under policy. The mailbox owner or messaging team has to raise quota or turn on archive. Do not create a local PST as a silent workaround.
- BitLocker or encryption reports a problem while the disk is full. Free a little space with the user's files first, then escalate. Do not turn encryption off.

## What to tell the customer

"The system drive is too full for Windows to work normally. Storage settings will show the large folders. I will delete temporary files and only remove your documents if you point at them. I will not delete Windows folders by hand."

## Related articles

- [Slow PC](slow-pc.md)
- [Windows Update failures](windows-update-failures.md)
- [Mailbox full](../email-office365/mailbox-full.md)
- [Outlook cached mode and OST files](../email-office365/outlook-cached-mode.md)

## References

- [DISM component-store cleanup](https://learn.microsoft.com/en-us/windows-hardware/manufacture/desktop/clean-up-the-winsxs-folder)

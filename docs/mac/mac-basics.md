# Mac basics

| Field | Detail |
| --- | --- |
| Article ID | HD-MAC-001 |
| Product | macOS |
| Tier | 1 |
| Last reviewed | 2026-11-28 |

## Summary

Find the macOS version and the serial, decide whether you are looking at a user problem or a Mac problem, and use the built-in force-quit and update paths. Do not remove the user library, and do not create an admin account to get through a ticket.

## Symptoms

- An app is frozen, or the Mac is slow, and the caller is not sure of the version.
- Software Update is behind, or an app refuses to open because the OS is too old.
- The user cannot install something because they are not an administrator.
- You normally work on Windows and need the macOS equivalents of Task Manager, Settings, and a reboot.

## Likely causes

- One app is wedged. The rest of the Mac is fine.
- The disk is nearly full. macOS warns in System Settings and in the Apple menu's storage view.
- The account is a standard user and the action needs an administrator.
- The Mac has pending updates, including a Rapid Security Response or a full upgrade. Those are different sizes of change. Do not start a major upgrade on a call with no time and no power adapter.

## Gather first

- **Apple menu > About This Mac** shows the macOS version, the chip (Apple silicon or Intel), and the serial number. That serial is what you put in the ticket and in any asset system.
- Is the problem one app or the whole Mac? Ask what still works (a browser, the Apple menu).
- Free space: **Apple menu > System Settings > General > Storage**, on current macOS. If the disk is nearly full, stop installing anything and clear space with the user watching, the same judgment as [low disk space](../windows/low-disk-space.md).

## Resolution

### Force quit one app

Press **Option-Command-Escape**, select the app, and choose **Force Quit**. You can also use the Apple menu, **Force Quit**. Unsaved work in that app is lost. Force Quit is the Task Manager equivalent for a single process. If the app freezes again immediately, note the version and escalate. Do not delete the app's container on the first occurrence.

**Activity Monitor** (Applications > Utilities) is the closer equivalent when you need CPU or memory. Sort by CPU. A backup, an update, or a photo library process can pin the Mac for a while. Identify it before you kill it. Spotlight indexing and Time Machine are legitimate. Do not disable them to make a demo feel snappy.

### Restart

**Apple menu > Restart**. Offer the user a chance to save. If the Mac will not respond, hold the power button until it turns off, then press it again to start. On a laptop, plug in power first. Say in the ticket that you did a hard shutdown, because a file system check may run on the next boot.

### Updates

**System Settings > General > Software Update**. Install what is offered when the user has time and power. A major macOS upgrade is a planned change: confirm the apps they need still support it, and confirm your organization approves that version. You will not discover a line-of-business app is incompatible after the upgrade if you ask first.

If the organization manages the Mac (MDM), the update you see may be deferred on purpose. Do not work around management to reach a version number.

### Standard user versus administrator

A standard account cannot install software into `/Applications` or change some settings. That is correct. If the ticket says they need an app, an administrator can install it, or your MDM can push it. Do not give every caller admin rights because an installer asked. Record who approved an admin install.

### Sign-in items

**System Settings > General > Login Items** lists what opens at sign-in. Remove an item the user recognizes and does not want. Leave security and management agents. Sign out and back in to test. One change at a time.

### What you do not delete

- `~/Library` because a forum said it fixes slowness. That folder holds mail, keychains, and application support files.
- Time Machine backups as a "cache clear," unless the user is sure and has another backup. Time Machine is the backup.
- A firmware password or Activation Lock you do not understand. Escalate those to whoever manages the Apple IDs or the MDM.

## Verify the fix

- The app the user called about opens, or you have a serial, an OS version, and a next owner because it did not.
- If you restarted, they signed back in and opened that app once.
- You did not grant administrator as a side effect.

## Escalation criteria

- The Mac stops at a question mark, a lock, or a recovery screen you cannot get past.
- Disk Utility First Aid reports errors you cannot repair. Do not keep rewriting a failing disk. Ask about the last Time Machine or MDM backup and escalate.
- FileVault is on and the user forgot both the account password and the recovery key. That is identity and device management, not a force quit. You cannot "clear the password" locally without destroying data.
- The Mac is lost. Use [lost or stolen device](../security/lost-device.md).

## What to tell the customer

"I am going to note the macOS version and the serial, then quit only the app that is stuck. A restart is next if the whole Mac is wedged. I will not delete your Library folder or turn off your backup to speed it up."

## Related articles

- [Mac network](mac-network.md)
- [Keychain and saved passwords](mac-keychain.md)
- [Low disk space](../windows/low-disk-space.md)
- [Lost or stolen device](../security/lost-device.md)

## References

- [How to force an app to quit on Mac](https://support.apple.com/en-us/102586)
- [Keep your Mac up to date](https://support.apple.com/guide/mac-help/keep-your-mac-up-to-date-mchlpx1065/mac)
- [Get system information about your Mac](https://support.apple.com/guide/mac-help/get-system-information-about-your-mac-syspr35536/mac)

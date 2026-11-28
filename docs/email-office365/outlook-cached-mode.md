# Outlook cached mode and OST files

| Field | Detail |
| --- | --- |
| Article ID | HD-EXC-004 |
| Product | Classic Outlook cached Exchange mode |
| Tier | 1 |
| Last reviewed | 2026-11-28 |

## Summary

Cached mode keeps a local OST so Outlook works across a slow link. Search gaps, a mailbox that does not match the web, and a disk filling under `%localappdata%\Microsoft\Outlook` are cache problems. New Outlook does not use this OST model. If the user is on new Outlook, use [profile rebuild](outlook-profile-rebuild.md) and do not hunt for an OST that is not there.

## Symptoms

- Classic Outlook shows fewer messages than Outlook on the web, or folders update hours late.
- Search cannot find a message that is visible in the folder.
- The status bar stays on "Updating this folder" or "Trying to connect."
- `C:` is full and a `.ost` file is many gigabytes. See [low disk space](../windows/low-disk-space.md).

## Likely causes

- The cache window is shorter than the user expects (for example a year of mail, while they are looking for older mail).
- The OST is corrupt after a crash or a full disk.
- The PC is offline or on a VPN that cannot reach Exchange, so the cache cannot update. The web mailbox, if it opens, tells you the server is fine.
- An add-in or antivirus scanner is locking the OST.

## Gather first

- Classic versus new Outlook.
- Whether Outlook on the web shows the missing message.
- Free space on the drive that holds the OST. The default folder is `%localappdata%\Microsoft\Outlook`.
- The cached-mode slider: **File > Account Settings > Account Settings >** the account **> Change**. Look at "Use Cached Exchange Mode" and "Mail to keep offline."

## Resolution

### The message is older than the slider

If the slider is set to a limited window, Outlook is doing what it was told. Move it to **All** only if the disk can hold the mailbox and your standard build allows a full cache. A full cache of a large mailbox will recreate the disk problem. Prefer "the user opens that folder on the web" over "download ten years of mail onto a 128 GB laptop."

### Sync is stuck and the web is fine

1. Confirm the PC can reach the internet without a captive portal. See [no internet](../networking/no-internet.md).
2. In Outlook, **Send/Receive > Update Folder** on the folder they care about.
3. If the status never catches up and disk space is healthy, rename is safer than a delete you cannot undo in the same minute. Close Outlook, including the tray icon. Rename the OST for that mailbox to `.old`. Start Outlook and let it rebuild. The server refills the cache. This requires the mailbox to be Exchange or Microsoft 365, which you already checked on the web.
4. After the new OST is in use and a recent message is visible, delete the `.old` file if you need the space. If Outlook will not rebuild, rename `.old` back before you escalate so you have not stranded them.

Do not delete an OST for a POP account. This procedure is for a server mailbox.

### Search only

If the messages are visible and Search finds nothing, rebuild Windows Search for Outlook rather than the mailbox. In classic Outlook: **File > Options > Search > Indexing Options > Microsoft Outlook > Advanced > Rebuild**. Indexing can take hours. Tell the user Search will be incomplete until it finishes. Do not disable Windows Search permanently.

### Disk space and Send/Receive errors

If the disk is under a few gigabytes free, the OST may not grow or compact. Free space first using [low disk space](../windows/low-disk-space.md). Compacting an OST (**File > Account Settings > Account Settings > Data Files > Settings > Compact Now**) needs Outlook to be otherwise healthy and needs free workspace. It is optional, not the first step when the file is corrupt.

## Verify the fix

- A message you both can see on the web is visible in classic Outlook.
- Send a new message and watch it leave Outbox.
- If you rebuilt Search, say that results may lag and name one search you already retried.
- Record the OST path and whether you renamed the old file.

## Escalation criteria

- Outlook on the web is missing the same mail. That is not a local OST. Go to [mailbox full](mailbox-full.md) or the messaging team.
- Outlook rebuilds the OST and it corrupts again the same day, especially if the disk shows errors. Escalate for the disk, not a third rebuild.
- The user needs a shared mailbox cache and the mailbox is over the size your desktop standard can hold. Messaging should move them to online mode for that mailbox or reduce what is cached. Do not keep generating 50 GB files on a small SSD.
- New Outlook is the client and none of these menus exist. Do not install classic Outlook beside it unless your software team says that is the standard.

## What to tell the customer

"Outlook on this PC keeps a local copy so it can work on a slow connection. The web mailbox shows the server is fine, so I can rebuild that local copy. Older mail may be outside the range this PC downloads. I will not delete the copy until the new one shows a message we can both see."

## Related articles

- [Outlook profile rebuild](outlook-profile-rebuild.md)
- [Mailbox full](mailbox-full.md)
- [Low disk space](../windows/low-disk-space.md)
- [No internet](../networking/no-internet.md)

## References

- [Turn on Cached Exchange Mode](https://support.microsoft.com/en-us/outlook/turn-on-cached-exchange-mode)

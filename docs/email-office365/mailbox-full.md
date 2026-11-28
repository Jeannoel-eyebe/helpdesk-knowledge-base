# Mailbox full

| Field | Detail |
| --- | --- |
| Article ID | HD-EXC-002 |
| Product | Exchange Online and Outlook |
| Tier | 1 for cleanup the user can do. Messaging admin to change a quota or enable an archive |
| Last reviewed | 2026-11-28 |

## Summary

A full mailbox blocks send, and sometimes receive, until the stored mail is under the quota. The quota is a property of the mailbox and the license. Read it. Do not tell every user they have 50 GB or 100 GB. Those numbers depend on the plan and on any tenant policy, and they change.

## Symptoms

- Outlook or Outlook on the web says the mailbox is full, or send is disabled.
- The user can receive and cannot send. That often means they crossed the send quota and have not yet crossed the send-and-receive quota. Confirm the three quota values instead of assuming.
- Deleted Items is huge, or the user empties Deleted Items and is still over quota.

## Likely causes

- Deleted Items, Junk, or Sent Items were never cleared.
- A subscription or a busy shared mailbox.
- An Online Archive is not enabled, or the user does not know mail was moved there and is looking at the wrong folder.
- Recoverable Items (the dumpster behind "recover deleted items") is holding mail after a large delete. Emptying Deleted Items does not always shrink the mailbox on the same minute.

## Gather first

Have the user open Outlook on the web so you are looking at server size, not only the local cache. In classic Outlook, folder size is **right-click the mailbox root > Properties > Folder Size**, including server data if the dialog offers it.

An admin with the Exchange Online Management module and a recipient-read role can read the numbers. View-Only Recipients or a helpdesk role your tenant delegated is enough to read. Changing a quota needs whatever role your messaging team reserved. Do not grant yourself that role.

```powershell
Connect-ExchangeOnline
Get-Mailbox -Identity "user@contoso.com" |
    Format-List ProhibitSendQuota, ProhibitSendReceiveQuota, IssueWarningQuota, ArchiveStatus
Get-MailboxStatistics -Identity "user@contoso.com" |
    Format-List DisplayName, TotalItemSize, ItemCount
```

`ArchiveStatus` tells you whether an archive mailbox exists. `TotalItemSize` is the current store size. Compare it with `ProhibitSendQuota`.

## Resolution

### User cleanup, in this order

1. Sort Deleted Items by size and empty what the user agrees to drop. Explain that Recoverable Items may keep it for the retention period the tenant set. You cannot promise "purge bypasses legal hold." If the mailbox is on hold, mail may not leave. Say so and escalate to the compliance or messaging owner rather than running a purge.
2. Empty Junk Email the same way.
3. Sort Sent Items and Inbox by size. Large attachments and old sent mail are the usual wins. The user decides. You do not mass-delete their inbox to close a ticket.
4. Ask them to empty Deleted Items again after the large delete, then check Folder Size once more. Statistics can lag. `Start-ManagedFolderAssistant` exists for admins to nudge processing. Use it only if your role and your messaging team expect helpdesk to run it. It is not required for an ordinary empty-the-deleted-items call.

### Archive

If an archive is already enabled, show the user the Online Archive folder in Outlook. Mail that aged out by policy may already be there, which makes the primary mailbox look "missing mail" rather than full. If the primary is full and archive is `None`, you cannot invent an archive on the call unless your role includes that license and the action is in your process. Escalate with `TotalItemSize` and `ArchiveStatus`.

### What not to do

- Do not export a PST onto the desktop as the standard fix. A PST on a laptop is easy to lose, easy to miss in backup, and it fills the disk you just saved. If the organization truly wants a PST, the ticket should say so and name where it will live.
- Do not raise `ProhibitSendQuota` on one executive mailbox to quiet a repeat caller unless quota changes are in your job. Document the size and let messaging apply the standard.
- Do not delete a shared mailbox's mail because one delegate called. Confirm with the mailbox owner.

## Verify the fix

- `TotalItemSize` is under `ProhibitSendQuota`, or Outlook on the web no longer shows the quota banner.
- The user sends a short message to you and you receive it.
- You recorded the before and after size, and what was emptied (Deleted Items, Junk, specific large mail), not "cleaned mailbox."

## Escalation criteria

- The mailbox is on litigation or retention hold and size will not fall after a delete.
- The quota is already at the top of what the license allows and the mailbox is a business archive problem.
- `Get-Mailbox` fails or the user has no mailbox. That can be a missing license. Compare with a known-good user before you rebuild Outlook.
- Many mailboxes fill at once after a transport incident that delivered a flood of mail. Raise one messaging incident.
- Folder Size on the server is small and classic Outlook still says full. Then the client cache is wrong. See [cached mode and OST files](outlook-cached-mode.md).

## What to tell the customer

"The server is refusing to send because the mailbox is over its limit. I am going to show you the size and start with Deleted Items and Junk, which is the mail you already threw away. I will not delete the inbox without you, and I will not raise the limit myself if that is not something this desk is allowed to change."

## Related articles

- [Outlook profile rebuild](outlook-profile-rebuild.md)
- [Cached mode and OST files](outlook-cached-mode.md)
- [Low disk space](../windows/low-disk-space.md)

## References

- [Exchange Online mailbox storage limits](https://learn.microsoft.com/en-us/office365/servicedescriptions/exchange-online-service-description/exchange-online-limits)
- [Get-Mailbox](https://learn.microsoft.com/en-us/powershell/module/exchange/get-mailbox)
- [Get-MailboxStatistics](https://learn.microsoft.com/en-us/powershell/module/exchange/get-mailboxstatistics)

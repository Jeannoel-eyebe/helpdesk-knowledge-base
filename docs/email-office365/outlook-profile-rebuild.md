# Rebuild an Outlook profile

| Field | Detail |
| --- | --- |
| Article ID | HD-EXC-001 |
| Product | Classic Outlook for Microsoft 365, new Outlook for Windows |
| Tier | 1. Messaging team if the mailbox itself is unavailable in Outlook on the web |
| Last reviewed | 2026-11-28 |

## Summary

Repair or replace the Outlook profile on the PC after you know the mailbox is healthy on the server. Classic Outlook and the new Outlook for Windows do not share a profile dialog. Deleting an OST in classic Outlook deletes a cache, not the mailbox, but only if the mailbox is actually on the server. Confirm that in a browser first.

## Symptoms

- Classic Outlook hangs at "Loading profile" or crashes at startup.
- The user sees a disconnected mailbox, repeated password prompts, or "cannot start Microsoft Outlook."
- A new Windows profile fixed nothing because mail was never opened there, or the reverse: mail works in a browser and only Outlook fails.
- Search or folders are wrong. If the mailbox opens and only search is broken, start with [cached mode and OST files](outlook-cached-mode.md) before you rebuild the whole profile.

## Likely causes

- A damaged Outlook profile or navigation pane on this PC.
- Cached mode trying to open a huge or corrupt OST.
- The user signed in with a personal Microsoft account instead of the work account.
- The mailbox is full, so Outlook appears broken. Check [mailbox full](mailbox-full.md).
- The account password changed and Windows is offering the old one.
- New Outlook is installed and the user is following classic-only steps, or the reverse.

## Gather first

- Classic Outlook (a File menu and a profile) or new Outlook (simpler toggle, often labeled "New Outlook").
- Whether Outlook on the web (`https://outlook.office.com`) opens the same mailbox in a browser. If the browser cannot open it either, stop rebuilding the PC profile. The fault is the account, the license, or the service.
- Whether Safe Mode opens classic Outlook.

## Resolution

### Prove the mailbox on the web

Have the user sign in at `https://outlook.office.com` with the work address. If that fails, follow the error: password, MFA, or license. A profile rebuild will not add a missing Microsoft 365 license. Escalate license and mailbox-disabled errors to the team that assigns access.

If the web mailbox opens, the data is on the server and a local profile rebuild is safe to discuss. Say that out loud so nobody thinks you are about to delete their mail.

### Classic Outlook: Safe Mode

Close Outlook. Hold **Ctrl** while you start Outlook and accept Safe Mode when Windows asks. You can also run the Office Click-to-Run binary. The folder is usually `Office16` for current Microsoft 365. 64-bit Office and 32-bit Office live in different Program Files directories.

```cmd
"C:\Program Files\Microsoft Office\root\Office16\OUTLOOK.EXE" /safe
```

```cmd
"C:\Program Files (x86)\Microsoft Office\root\Office16\OUTLOOK.EXE" /safe
```

Use the path that exists on that PC. If Safe Mode opens and normal mode does not, disable COM add-ins (**File > Options > Add-ins > COM Add-ins**) one at a time. The usual offenders are extra archive, antivirus email, or CRM add-ins. Leave Microsoft's own required add-ins until you have evidence. Start Outlook normally after each change.

`/resetnavpane` rebuilds the navigation pane. Use it when folders or the folder list are the only fault:

```cmd
"C:\Program Files\Microsoft Office\root\Office16\OUTLOOK.EXE" /resetnavpane
```

### Classic Outlook: new profile

If Safe Mode is no healthier than normal mode, create a profile. **Control Panel > Mail (Microsoft Outlook) > Show Profiles > Add.** Name it something obvious, add the work account, and set it as the prompt or the default. Start Outlook, choose the new profile, and let it build a cache.

Do not delete the old profile until the new one has downloaded mail and the user sees a recent message they recognize. The OST for the old profile is under `%localappdata%\Microsoft\Outlook`. It is a copy. Removing it after a good new profile is fine. Removing it when Outlook on the web does not open can be the only local copy of a POP mailbox. This article assumes Microsoft 365 or Exchange. If the account is POP or IMAP, stop and confirm where mail is stored before you delete any PST or OST.

Online Repair is the next Microsoft-supported step when the program itself will not start. **Settings > Apps > Installed apps > Microsoft 365 > Modify > Online Repair.** It takes time and needs internet. Quick Repair is the shorter first pass. Do not uninstall Office as a shortcut unless Modify is missing.

### New Outlook for Windows

New Outlook does not use the Control Panel Mail profile or the `/safe` switch. In the app, use the account settings the toggle exposes, sign out of the work account, and sign back in. If the app will not open, repair it as an installed app: **Settings > Apps > Installed apps > Outlook (new) > Advanced options**, then Repair or Reset. Reset clears local app data for that client. Mail remains on the server if you already proved it in the browser.

Do not follow a blog that deletes an AppData folder you have not identified. Paths for new Outlook have changed between releases. The supported repair and reset actions survive those moves better than a memorized folder.

## Verify the fix

- Outlook opens in normal mode, not only Safe Mode.
- A recent inbox message matches what Outlook on the web shows.
- The user sends a message to you or to themselves and it arrives.
- Add-ins they still need are enabled. Name the add-in you left disabled.

## Escalation criteria

- Outlook on the web fails for this user and succeeds for a coworker, after password and MFA are ruled out. Include the exact portal error.
- Outlook on the web fails for many users. Check service health and open one incident.
- Online Repair fails or Office is deployed by a tool you are not allowed to fight with a local setup.
- The mailbox is a shared mailbox or a delegate scenario and a new profile did not restore Send As. That permission is on the server. Escalate to messaging with the mailbox address and the delegate.
- You discover the mail is POP stored only in a local PST. Stop and involve the user before any file is moved.

## What to tell the customer

"Your mail on the web is the copy that matters, and I am going to open that first. If the web mailbox is healthy, the broken part is Outlook on this PC. I will try safe mode, then a new profile. I will not delete the old profile until you can see a recent message in the new one."

## Related articles

- [Mailbox full](mailbox-full.md)
- [Cached mode and OST files](outlook-cached-mode.md)
- [Password reset](../accounts-access/password-reset.md)
- [MFA enrollment](../accounts-access/mfa-enrollment.md)

## References

- [Classic Outlook not responding, including Safe Mode](https://support.microsoft.com/en-us/outlook/getstarted/outlook-for-windows-not-responding-hangs-freezes-or-stops-working)
- [Repair an Office application](https://support.microsoft.com/en-us/office/lifecycle/repair-an-office-application)
- [Create a profile in classic Outlook](https://support.microsoft.com/en-us/outlook/create-an-outlook-profile)

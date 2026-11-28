# Imaging and hand-off checklist

| Field | Detail |
| --- | --- |
| Article ID | HD-HW-001 |
| Product | Windows PC deployment and hand-off |
| Tier | 1 or desktop support, whoever builds the PC |
| Last reviewed | 2026-11-28 |

## Summary

Use this list to confirm a rebuilt or newly assigned PC is safe to hand to a user. The imaging tool (Windows Autopilot, Microsoft Configuration Manager, MDT, or a vendor process) is whatever your organization already runs. This page does not replace that tool and it does not name an internal image. It is the verification layer before you close the request.

## Symptoms

This is a request, not an incident. The incoming ticket should name the user, the PC service tag or serial, and what "ready" means (new hire, replacement after a failure, or a reimage after a security hold).

## Likely causes

Not a fault list. The usual reasons a hand-off comes back the same day:

- The device never enrolled, so it has no policies or apps.
- BitLocker (or the encryption you use) is on and the recovery key was not escrowed.
- The user has no license, so Outlook cannot open.
- A local administrator password was left on a sticky note or a known default.
- The asset record still shows the previous user.

## Gather first

- Requester, the person who will use the PC, and the location.
- Serial or service tag, model, and hostname if one already exists.
- Whether the previous disk must be preserved for security or legal hold. If the ticket says hold, do not reimage. Escalate.
- Which apps and shared mailboxes the ticket actually requested. Do not install a personal set of tools to be helpful.

## Resolution

Work top to bottom. Record pass or fail in the ticket. Do not skip the encryption line.

### Identity of the hardware

- Confirm the serial on the chassis matches the ticket and the asset record.
- Set or confirm the hostname to your naming standard. If you do not know the standard, stop and ask. Do not invent a naming scheme on one PC.
- In firmware, leave Secure Boot enabled and confirm a TPM is present and ready when the build expects BitLocker. A TPM that is hidden or disabled in firmware will fail encryption later. Vendor firmware menus differ. Use that vendor's manual for the model.

### Operating system and enrollment

- Install or complete setup with the Windows edition your license allows. Do not activate with a key from a sticker you cannot trace, and do not use a personal Microsoft account to finish a work PC.
- If the organization uses Windows Autopilot, confirm the device is registered and let the user (or the technician process you were given) complete enrollment. Do not bypass enrollment to save time. A PC that missed enrollment will not get the policies you think it has.
- If the organization joins an on-premises domain instead, join that domain with an account that is allowed to join machines. Do not add the machine to a workgroup and call it done.
- Run Windows Update until no required updates remain, or until the PC is at the build your ring expects. Record `winver`.

### Accounts and admin rights

- The user signs in with their own account before you hand it over, or the ticket explains why a sealed hand-off is required (ship to a remote user).
- Local administrator rights for the user's daily account are not the default. If the ticket demands them, confirm that exception with the process you have. Do not quietly add the user to Administrators.
- Do not leave a shared technician password in place. If the site uses Windows LAPS or another local-admin vault, confirm this PC's local admin is in that vault before you finish. If you cannot check the vault, say so and escalate. Do not write the local admin password into the ticket.

### Encryption

- Turn on BitLocker (or FileVault, for a Mac hand-off) if that is the standard.
- Confirm the recovery key is escrowed where your team retrieves it (Entra ID, Active Directory, or the tool you use). On a Windows PC you can see whether protectors exist:

```cmd
manage-bde -status C:
```

Look for Protection On, and for a key protector that matches your escrow method. `manage-bde -protectors -get C:` shows protector IDs. Do not paste the full recovery key into the ticket, chat, or email. Record "recovery key escrowed" and where you verified it.

- If protection is off and the standard says it must be on, fix that before hand-off. A lost laptop without encryption is a security incident waiting.

### Apps and access the ticket named

- Mail opens and a test message sends. See [Outlook profile rebuild](../email-office365/outlook-profile-rebuild.md) only if it does not.
- The VPN client your site uses is installed and, if a remote user is about to leave with the PC, tested once. See [VPN](../networking/vpn.md).
- The softphone or headset works if the role needs a phone. See [softphone setup](../voip-softphones/softphone-setup.md).
- Required line-of-business apps launch. Sign in far enough to see they are licensed.
- A browser opens an internal site the user needs, on the network or on the VPN.

### Physical hand-off

- External damage, charger, dock, and the peripherals the ticket listed are present.
- The previous user's files are gone. If you are not sure the reimage removed them, do not hand the PC out. A domain profile left in `C:\Users` from a failed rebuild is still their data.
- Tell the user how to contact the service desk, how to report phishing, and to lock the screen with **Windows+L**.
- Update the asset record to the new user.

## Verify the fix

The request is verified when each line you were responsible for is marked pass in the ticket, the user (or the shipping process) has the serial number, and encryption escrow was checked. "Imaged" with no serial and no escrow check is not a completed hand-off.

## Escalation criteria

- The disk may be under legal hold or a malware investigation. Stop.
- Autopilot or domain join fails. Capture the enrollment error verbatim.
- TPM is missing or BitLocker will not turn on.
- You cannot confirm the recovery key landed in escrow.
- The model is not in your asset system, or the serial belongs to a different department than the requester.

## What to tell the customer

"Before you take this PC I am checking updates, your sign-in, encryption, and the apps on the request. I will not write down a recovery key or a local admin password in the ticket. If enrollment fails I will keep the PC and escalate rather than give you a machine that is not on the domain or device management."

## Related articles

- [New-hire IT checklist](../desk-templates/new-hire-it-checklist.md)
- [Lost or stolen device](../security/lost-device.md)
- [Peripherals](peripherals.md)
- [MFA enrollment](../accounts-access/mfa-enrollment.md)

## References

- [BitLocker operations](https://learn.microsoft.com/en-us/windows/security/operating-system-security/data-protection/bitlocker/)
- [manage-bde](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/manage-bde)
- [Windows Autopilot](https://learn.microsoft.com/en-us/autopilot/overview)

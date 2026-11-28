# Softphone setup

| Field | Detail |
| --- | --- |
| Article ID | HD-VOIP-001 |
| Product | Desktop softphone clients on Windows |
| Tier | 1 for the client and headset. Voice team for an extension that does not exist |
| Last reviewed | 2026-11-28 |

## Summary

Install the client your organization actually uses, sign in as the user, select the headset, and place a test call before you close a new-hire or replacement ticket. Do not copy a coworker’s profile to “save time.” Extensions, hunt groups, and emergency calling addresses are provisioned on the server.

## Symptoms

This article is the build path. Use it when the ticket is "needs a phone," not when a phone that worked yesterday will not register. For that, go to [registration and call failures](softphone-registration.md).

## Likely causes

A new setup fails for ordinary reasons:

- The extension or user license was never created.
- The client is the wrong product for the way that site places calls.
- Windows blocked the microphone.
- The headset is still the default for Teams and not for the softphone, or the reverse, and both apps are open.

## Gather first

- The user's extension or phone number as the voice team published it on the request. Do not guess an extension from a name.
- Which client the site uses. If the request does not say, ask the voice team. Installing two softphones "until one works" leaves both of them fighting for the headset.
- Headset model, USB or Bluetooth.
- Whether the PC is on the internal network or on VPN. Some call servers are not reachable off-net. Know which one you are on before you call the install broken.

## Resolution

### Install from a trusted source

Install from the vendor portal your software team already approved, or from the managed app catalog (Intune, Software Center, or the equivalent). Do not download a softphone from a search result. A fake softphone is a credential stealer with a keypad.

After install, sign in as the user. Your admin account's successful sign-in does not prove their account is licensed. If sign-in says the user is unknown or has no license, stop and send the request back to the voice or identity team with the username. Do not create an extension you are not the owner of.

### Headset and Windows privacy

Plug the headset into the laptop, not only the dock, for the first test. Set it as the default playback and recording device if this user mostly lives on the phone. Then set the same device inside the softphone's audio settings. The softphone often ignores the Windows default.

**Settings > Privacy & security > Microphone** must allow the softphone. Place the client's built-in echo test if it has one.

### One test call each way

Call a desk number you can answer, or call the user's mobile and have them answer on the mobile. Confirm:

- You heard them.
- They heard you.
- The extension that displayed is the extension on the request.

If your site uses emergency calling (E911 or the local equivalent), the address associated with the client has to be right. Helpdesk usually cannot see or set that address. Ask the voice team whether this user needs a service address checked before they work from home. Do not invent an address in the client.

### VPN and startup

If the user works remotely, connect the VPN the way they will work and place one more test call. A call that works only on the office LAN is not a finished remote setup. Document that limit if the voice team says remote calling is unsupported.

Set the client to start with Windows only if the user wants that and the PC is not shared. A shared front-desk PC should not auto-sign-in a personal extension.

## Verify the fix

- The client shows Registered, or the status word your client uses for a healthy sign-in.
- A two-way test call completed and you named the extension.
- The headset that will stay on the desk is the one you tested.
- The ticket records client name, extension, and whether VPN was part of the test.

## Escalation criteria

- The user has no extension or license.
- Registration fails with a server error after a correct install. Switch to [registration and call failures](softphone-registration.md) and escalate with the code.
- Audio is one way on a client that shows Registered. Use [softphone audio](softphone-audio.md).
- Emergency location cannot be confirmed for a remote worker and your process says it must be.

## What to tell the customer

"I am installing the company softphone, signing you in, and placing a test call on this headset. If the phone system does not have an extension for you yet, I will stop and send that back rather than guessing a number."

## Related articles

- [Softphone audio](softphone-audio.md)
- [Registration and call failures](softphone-registration.md)
- [New-hire IT checklist](../desk-templates/new-hire-it-checklist.md)
- [Peripherals](../hardware/peripherals.md)
- [VPN](../networking/vpn.md)

## References

- [Windows camera, microphone, and privacy](https://support.microsoft.com/en-us/windows/privacy/windows-camera-microphone-and-privacy)
- [Teams as a phone, only if that is the client you were issued](https://learn.microsoft.com/en-us/microsoftteams/calling-plan-overview)

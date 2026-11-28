# Peripherals

| Field | Detail |
| --- | --- |
| Article ID | HD-HW-002 |
| Product | USB and Bluetooth keyboards, mice, headsets, and webcams on Windows |
| Tier | 1 |
| Last reviewed | 2026-11-28 |

## Summary

Prove the port and the device before you reinstall Windows. A second port, a second cable, and the same device on a second PC separate a bad accessory from a bad motherboard. Drivers come from Windows Update or the device vendor.

## Symptoms

- A keyboard, mouse, headset, or webcam does nothing, or it drops every few minutes.
- The device works on the laptop screen and dies in a dock. Also read [docking stations and displays](docking-and-displays.md).
- Windows plays a connect sound and the device never appears, or it appears as Unknown device.
- A headset is visible and a call still has no audio. Also read [Teams audio](../email-office365/teams-audio.md) or [softphone audio](../voip-softphones/softphone-audio.md).

## Likely causes

- Cable, receiver, batteries, or the USB port itself (including a port that is unpowered when the laptop is on battery and USB selective suspend is aggressive).
- The device is paired to a different receiver, or Bluetooth is connected to the user's phone and not the PC.
- A driver failed after an update.
- The application does not have permission (microphone or camera privacy).
- The user is looking at the wrong input device in the app.

## Gather first

- Wired, wireless dongle, or Bluetooth.
- Whether it fails in the BIOS/firmware screen or only after Windows starts. A keyboard that fails in the firmware menu is hardware or power, not a Windows driver.
- Whether it works on another PC.

## Resolution

### Swap the simple parts

Try a second cable and a port directly on the laptop, not on the dock or a hub. If it works there, the dock or hub is the fault. If it fails on every port and works on a second PC, replace or reseat the peripheral. If it fails on a second PC too, replace the peripheral. You do not need a driver theory for a dead cable.

Replace batteries in a wireless mouse or keyboard before you pair anything. A low battery looks like a driver bug.

### What Windows sees

Open Device Manager (`devmgmt.msc`). Look for the device under Keyboards, Mice, Cameras, Sound, or Universal Serial Bus, and look for Unknown device. A yellow mark with a code is the clue:

- Code 43 or a device that appears and disappears is often the device, the cable, or power.
- Code 28 means no driver. Install it from Windows Update or the vendor.

Also open **Settings > Bluetooth & devices**. Remove a stale Bluetooth entry and pair again while the device is in pairing mode. Do not pair a random nearby headset that is not the user's.

### Privacy and the app

**Settings > Privacy & security > Microphone** and **Camera** must allow the desktop app that needs them. A webcam that shows in the Camera app and not in Teams is a Teams device choice or a Teams permission, not a dead camera. See [Teams audio](../email-office365/teams-audio.md).

### Drivers

Use **Settings > Windows Update > Advanced options > Optional updates** and the laptop or peripheral vendor's support page for that model. Do not use a third-party driver updater. For a headset or webcam, the inbox driver is often correct. Replacing it with an unsigned package is how you spend the afternoon.

USB selective suspend can drop a marginal device. For a test, set the active power plan's USB selective suspend setting to Disabled, retest, and leave it disabled only if that was the cause and the user accepts the small battery cost. Change it under the advanced power plan settings, and record the change. Do not edit the registry to do this.

## Verify the fix

- The user types, moves the pointer, or completes a test call with the device they will use tomorrow.
- You stated which port and which device succeeded.
- Device Manager does not show an unknown device for the thing you just fixed.

## Escalation criteria

- No USB port on the laptop enumerates any device, including a known-good mouse.
- The device fails in the firmware menu.
- A dock kills every peripheral and a direct connection works. Escalate the dock if firmware for that dock model is not something you are allowed to push.
- The peripheral is a medical or specialized device with its own validation. Do not install a generic driver over it. Escalate to the team that owns that device.
- You suspect the "driver download" the user already ran was untrusted. Use [suspected malware first response](../security/suspected-malware-first-response.md).

## What to tell the customer

"I am going to try another cable and a port on the laptop itself. If it works there, the dock or the cable is the problem. If it does not work on a second computer either, we replace the accessory instead of reinstalling Windows."

## Related articles

- [Docking stations and displays](docking-and-displays.md)
- [Teams audio](../email-office365/teams-audio.md)
- [Softphone audio](../voip-softphones/softphone-audio.md)
- [Printers](../windows/printers.md)

## References

- [Device Manager error codes](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/device-manager-error-messages)
- [USB selective suspend](https://learn.microsoft.com/en-us/windows-hardware/drivers/usbcon/usb-selective-suspend)

# Docking stations and displays

| Field | Detail |
| --- | --- |
| Article ID | HD-HW-003 |
| Product | USB-C and Thunderbolt docks, external monitors, Windows display settings |
| Tier | 1 for cable and single-display isolation. Desktop engineering for a fleet firmware push |
| Last reviewed | 2026-11-28 |

## Summary

Isolate the dock from the display and from the laptop. One monitor plugged straight into the laptop tells you which third of the chain failed. Update dock firmware from that dock vendor's page for that model, during a window the user accepts, not from a random file named "dock driver."

## Symptoms

- No external display, a flickering display, or a display that appears only after a replug.
- The laptop screen works and the dock's USB ports, network, or audio do not, or the reverse.
- Two monitors are detected and Windows mirrors them when the user wanted an extended desktop.
- Everything fails only when the lid is closed.

## Likely causes

- The cable is charge-only, or it is a USB-C cable that does not carry video. Swapping to the cable that shipped with the dock is a valid test.
- The dock has no power supply connected. Some docks will charge a laptop weakly and still refuse to drive two monitors.
- DisplayLink (a compressed USB graphics path used by some docks) needs its driver. A native USB-C alt-mode or Thunderbolt dock uses a different path. The label on the dock or the vendor page tells you which you have. Do not install DisplayLink "because other docks need it."
- The laptop's firmware or the dock's firmware is behind the pairing the vendor documented.
- Windows is outputting to a disconnected display. The picture is "missing" because it is on a monitor that is off.

## Gather first

- Laptop model, dock model, and how many monitors.
- Direct connection: does one monitor work on the laptop's own HDMI, USB-C, or other video port with the dock removed?
- Does the dock's USB port see a mouse when video is dead? Video dead and USB alive is a display-path problem. Both dead is power, cable, or the dock itself.

## Resolution

### Isolate

1. Shut the laptop down, connect one known-good monitor to the laptop's own video port, and start it. If that monitor works, the laptop can produce a picture.
2. Shut down again, move that same monitor and a known-good cable to the dock, with the dock's power connected. If it fails, the dock, the dock cable, or dock firmware is left.
3. Try a second dock port and a second monitor before you replace the dock. A single dead display input is common.

While Windows is running, **Settings > System > Display** shows detected screens. **Detect** forces another look. **Identify** puts a number on each panel so you are not configuring a monitor in the other room. Set **Extend these displays** when the user wants two desktops. Set the correct resolution and scale for that panel. A blurry picture on one panel is often scale or a low resolution mode, not a dying GPU.

**Windows+P** cycles PC screen only, duplicate, extend, and second screen only. Use it when the picture went to the closed lid.

### Lid closed

If the user docks and shuts the lid, the power plan must do nothing (or "do nothing" on lid close while plugged in) or the laptop sleeps and the monitors go black. Change **Lid close action** on the plugged-in plan only if that matches how they work. Tell them a laptop in a bag with "do nothing" will cook itself. This setting is for a docked, powered, lid-closed desk, not for travel.

### Firmware and drivers

Read the laptop vendor's support page for the laptop model and the dock model. Install the dock firmware package they list, on power, and do not interrupt it. A failed dock firmware update can leave the dock dark. If you have never updated that model, and the vendor page warns about a power requirement, escalate to whoever owns desktop engineering rather than learning on a user's only dock five minutes before their shift.

Graphics drivers, when they are actually out of date, come from the same laptop vendor page or from Windows Update. Do not mix a generic GPU package over a vendor-customized laptop driver unless that vendor told you to.

### Network and audio on the dock

If only the dock NIC fails, compare `Get-NetAdapter` on and off the dock. A missing dock NIC with working video still needs the vendor's dock Ethernet driver. If only audio fails, set the default device. See [Teams audio](../email-office365/teams-audio.md). Do not conflate a display fix with a headset fix.

## Verify the fix

- The user has the number of screens they need, extended or duplicated as they asked, at a readable scale.
- A USB device on the dock enumerates, if they use the dock for that.
- You recorded dock model, cable swap result, and whether firmware was updated.

## Escalation criteria

- The laptop's own video port cannot drive a known-good monitor. The laptop needs hardware service.
- Two docks fail the same laptop, and the laptop's own port works. The laptop's USB-C or Thunderbolt port is suspect.
- Dock firmware fails mid-update.
- Every dock of one model failed after the same laptop update. Stop replacing docks one by one and raise it with the model and the update KB.
- The user needs a color-managed or diagnostic display. Do not "fix" that by forcing a random resolution.

## What to tell the customer

"I am going to connect one monitor straight to the laptop so we know the laptop can show a picture. Then we put the dock back in the middle. If a charge-only cable was in the path, we will swap in the dock cable. I will not update dock firmware unless we have power and time to finish it."

## Related articles

- [Peripherals](peripherals.md)
- [No internet](../networking/no-internet.md)
- [Teams audio](../email-office365/teams-audio.md)
- [BSOD triage](../windows/bsod-triage.md)

## References

Multiple monitors are configured in **Settings > System > Display**. **Windows+P** switches among PC screen only, duplicate, extend, and second screen only. Vendor dock firmware is model-specific, so use the support page for that dock rather than a generic download.

# Teams meeting audio

| Field | Detail |
| --- | --- |
| Article ID | HD-EXC-003 |
| Product | Microsoft Teams on Windows, new Teams and classic Teams |
| Tier | 1 for the device and the client. Network team if every user in a site sounds broken |
| Last reviewed | 2026-11-28 |

## Summary

Pick the correct speaker and microphone, allow the microphone in Windows, and prove it with a Teams test call. Clearing the Teams cache is a narrow later step. Microsoft’s own guidance says a cache clear does not fix missing chats or wrong unread counts, and it deletes logs you might need. Do not start there for a mute button.

## Symptoms

- Other people cannot hear the user, or the user cannot hear them.
- Teams shows the wrong headset, or "no microphone."
- Audio worked until the laptop was docked or a Bluetooth headset connected.
- The user hears themselves (echo), usually because two devices in the room are both live.

## Likely causes

- Windows default device and the Teams device are not the same, or Teams is still using a disconnected dock headset.
- Microphone privacy denied Teams.
- A Bluetooth headset connected as a hands-free device and switched to the low-quality call profile, or it is connected and the laptop speakers are still selected.
- The user is muted, or Windows communications policy ducked the volume.
- For a whole site: bandwidth, VPN, or a proxy. One bad headset does not explain a floor of people.

## Gather first

- New Teams or classic Teams. New Teams is the current desktop client. Classic still appears on PCs that have not moved.
- One user or everyone in the meeting. If everyone is remote from different networks and only one person fails, it is that person's device.
- Headset model, USB or Bluetooth, and whether sound works in another app.

## Resolution

### Device choice and a test call

In Teams, open **Settings > Devices**. Set Speaker and Microphone to the headset the user is holding. Use the **Make a test call** button on that page. Do not skip this and jump to reinstalling Teams.

If the test call is silent, check Windows:

- **Settings > System > Sound**. Set the output and input to the same headset. Speak and watch the input meter move. If the meter does not move, Teams is not the fault.
- **Settings > Privacy & security > Microphone**. Allow microphone access, and allow it for Teams (listed as Microsoft Teams).
- Unmute in the Teams meeting window. The mute state is per meeting.
- If two PCs or a PC and a room system are in the same room, leave one microphone live. Echo is physics, not a bad install.

Close other apps that take exclusive control of the headset. In the sound device properties, on the Advanced tab, "Allow applications to take exclusive control" can block Teams. Clear that box for a test, then put it back if some other app required it. Record the change.

### Dock and Bluetooth

Undock once. If audio returns, the dock headset or the dock audio driver is the path. Install dock and audio drivers from the laptop vendor for that model, not from a search ad. See [docking stations and displays](../hardware/docking-and-displays.md) and [peripherals](../hardware/peripherals.md).

For Bluetooth, disconnect, reboot the headset, and pair again. Prefer the stereo or headset endpoint that still shows an input meter. Some headsets expose two Windows devices. The one with a live meter is the one Teams needs.

### Cache and reset, only for a broken client

Use this when Devices is empty, Teams will not stay open, or the test-call page itself crashes. It is not the fix for a muted microphone you have not checked.

Quit Teams completely (**Quit**, not only closing the window).

New Teams cache, as documented by Microsoft:

`%userprofile%\AppData\Local\Packages\MSTeams_8wekyb3d8bbwe\LocalCache\Microsoft\MSTeams`

Delete the contents of that folder, not the WindowsApps package. You can also reset the app under **Settings > Apps > Installed apps > Microsoft Teams > Advanced options > Reset**. Reset removes local app data and personalization. Tell the user their theme and notification choices may revert. Mail, chats, and files are in the service and come back when the client signs in. The first launch is slower.

Classic Teams, if it is still what they run, stores cache under `%appdata%\Microsoft\Teams`. Quit Teams, delete the contents, and start it again. Do not delete both trees blindly on a PC you have not identified. Deleting the wrong profile data does not help.

Microsoft documents that you should not clear the cache for missing chat history, a missing channel, or bad unread counts. Those symptoms need a support case, and the logs you would have deleted are the evidence. Follow that limit.

### Reinstall

If reset does not restore a client that will not open, remove Teams and install it again from the Microsoft 365 app portal or the Company Portal your organization uses. A setup executable from an unofficial site is not acceptable.

## Verify the fix

- The test call plays back the user's voice.
- They join or start one real call and the other party confirms audio both ways.
- You named the device that was wrong, or you said you reset the client and why.

## Escalation criteria

- The input meter in Windows never moves for any microphone, including the laptop's built-in mic. That is hardware or a driver. See [peripherals](../hardware/peripherals.md).
- Every user at one office has robotic or one-way meeting audio. Collect one time and one meeting and escalate to the network owner. Do not reset twenty caches.
- The user needs a certified room device or a Live event, not a desktop headset. Hand that to the collaboration owner.
- Audio fails only on VPN and the test call works when disconnected. Treat it as [VPN](../networking/vpn.md) quality, and say so.

## What to tell the customer

"Teams is using the wrong speaker or microphone more often than it is 'broken.' I am going to select the headset in Teams and place the built-in test call. We only clear the Teams cache if the app itself will not open or will not list any devices."

## Related articles

- [Softphone audio](../voip-softphones/softphone-audio.md)
- [Peripherals](../hardware/peripherals.md)
- [Docking stations and displays](../hardware/docking-and-displays.md)
- [VPN](../networking/vpn.md)

## References

- [Clear the Teams client cache](https://learn.microsoft.com/en-us/troubleshoot/microsoftteams/teams-administration/clear-teams-cache)

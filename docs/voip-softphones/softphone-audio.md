# Softphone audio

| Field | Detail |
| --- | --- |
| Article ID | HD-VOIP-002 |
| Product | Desktop softphones and Windows audio devices |
| Tier | 1 for the headset and client device. Voice or network team for one-way audio that survives a direct headset |
| Last reviewed | 2026-11-28 |

## Summary

Decide who cannot hear whom, then prove the headset in Windows before you blame the call server. One-way audio that remains after the headset tests clean is usually the media path (NAT, VPN, or a firewall), not a volume slider.

## Symptoms

- The other party cannot hear the user, and the user can hear the other party. Or the reverse.
- Both sides hear a clip, an echo, or a robot voice.
- The call looks connected and there is silence.
- Audio is fine on the office LAN and bad on VPN or from home.

## Likely causes

- The softphone is using the dock speaker or the laptop mic while the user is wearing a headset.
- Windows microphone privacy, or another app holding the device in exclusive mode.
- Two microphones are live in one room (the softphone and a mobile on speaker).
- The signaling path works (the call connects) and RTP media is blocked one way. Home routers and some guest networks do this. The client being "Registered" does not prove media can flow.
- CPU saturation or a full VPN tunnel makes audio late and choppy. See [slow PC](../windows/slow-pc.md) and [VPN](../networking/vpn.md).

## Gather first

- Who cannot hear whom. Write it in the ticket in that form.
- Headset versus speakerphone, USB versus Bluetooth.
- Office, home, or VPN.
- Whether a mobile call on the cell network, not the softphone, sounds normal. That separates "the world cannot call this person" from "this PC's softphone."

## Resolution

### Local device

Open the softphone's audio settings and select the headset for both input and output. Watch the input meter while the user speaks. No meter means the softphone is not receiving samples.

Then open **Settings > System > Sound** and confirm the same device's input meter moves there. If it does not move in Windows either:

- Try the headset on a USB port on the laptop.
- Try the built-in microphone once, with the user warned they will be on the laptop mic. If the built-in meter moves and the headset meter does not, replace or reseat the headset. See [peripherals](../hardware/peripherals.md).
- Allow microphone access for the softphone under **Privacy & security**.

If the meter moves in Windows and not in the softphone, the app has the wrong device or was started before the headset was plugged in. Quit the softphone completely and reopen it. Restarting only the call is not always enough.

Bluetooth headsets often show two playback devices. Pick the one that stays in sync with the input meter. A hands-free profile can sound like a phone in a tunnel. Re-pair once before you replace hardware.

### One-way audio after the meter works

If both meters are sane, a local test call (the client's echo test, or a call to your own handset in the same building) works, and a call across VPN or from home is one-way, stop swapping headsets. The media path is the suspect.

Capture:

- Office or remote, and whether VPN is connected.
- The direction (they cannot hear us, or we cannot hear them).
- The time and the other party's number, without a recording of the conversation.
- Whether a second PC on the same network has the same one-way symptom.

Escalate that bundle to the voice team. Do not disable the client firewall as a test on a managed PC. If the voice team asks for a specific allowed port, they can say so under their change process. Turning the firewall off "to see" is not a close.

### Quality, echo, and clipping

- Echo: two mics in the room. Mute the mobile or the second PC.
- Clipping and drops for one user on a busy VPN: try one call with the VPN disconnected only if the call server is reachable that way and policy allows it. If quality returns, the ticket is the VPN path. See [VPN](../networking/vpn.md).
- A user who sounds loud and distorted: move the headset mic away from the mouth and check the softphone's microphone boost. Do not install an equalizer utility.

## Verify the fix

- A live call in the direction that was broken is now two-way, and the other person confirmed it.
- You named the device that was selected.
- If you escalated a media-path issue, the local echo test was already good. Say that so the next tier does not repeat the headset work.

## Escalation criteria

- No input device shows a meter, including the built-in mic.
- Local echo is good, remote calls are one-way, especially for every remote user.
- Audio fails only when a specific VPN is up.
- The softphone never reaches Registered. That is [registration](softphone-registration.md), and audio settings will not fix it.

## What to tell the customer

"I need to know whether they cannot hear you, or you cannot hear them. Then I will watch the microphone meter in Windows. If the meter moves and people outside the building still cannot hear you, I will escalate it as a call-path problem instead of replacing the headset again."

## Related articles

- [Softphone setup](softphone-setup.md)
- [Registration and call failures](softphone-registration.md)
- [Teams audio](../email-office365/teams-audio.md)
- [Peripherals](../hardware/peripherals.md)
- [VPN](../networking/vpn.md)

## References

- [Windows camera, microphone, and privacy](https://support.microsoft.com/en-us/windows/privacy/windows-camera-microphone-and-privacy)
- [Clear the Teams cache only when Teams is the client](https://learn.microsoft.com/en-us/troubleshoot/microsoftteams/teams-administration/clear-teams-cache)

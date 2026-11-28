# Captive portal

| Field | Detail |
| --- | --- |
| Article ID | HD-NET-005 |
| Product | Guest and hospitality Wi-Fi, Windows network connectivity status |
| Tier | 1 |
| Last reviewed | 2026-11-28 |

## Summary

A captive portal lets the device associate to Wi-Fi and then blocks normal traffic until a browser signs in, accepts terms, or enters a code. The VPN and a stale DNS cache make the sign-in page fail. Finish the portal with the VPN off, then connect the VPN.

## Symptoms

- Wi-Fi says Connected, and every site redirects or times out.
- A small browser or a "Sign in to the network" notice appears and then disappears.
- The VPN client tries to connect and fails, and the portal page never loads.
- The laptop fails on guest Wi-Fi and a phone on the same SSID can browse after that phone signed in. Each device signs in separately. The phone's success does not sign in the laptop.

## Likely causes

- The portal was never completed on this device.
- The VPN or a proxy is trying to send the portal page through a tunnel that is not up yet.
- The PC thinks it already has internet because of a cached result, or it thinks it does not, and the sign-in window will not reopen.
- HTTPS-only browsing cannot show a portal that still intercepts plain HTTP. Windows tries its own connectivity check over HTTP for this reason.
- The system clock is wrong and the portal's certificate looks invalid.

## Gather first

- The SSID and whether this is a hotel, guest, or coffee-shop network. Office networks that suddenly look like portals can be a rogue access point. If the SSID is your corporate name and it asks for a strange portal, stop and call the network or security team. Do not type a work password into that page.
- Whether the VPN is on.
- Whether any other device, signed in on its own, can use the same SSID.

## Resolution

### Drop the tunnel and open the portal

1. Disconnect and quit the VPN client.
2. Set the proxy to the organization's normal setting for guest use. A hard-coded internal proxy will not be reachable on a hotel network. If the user needs that proxy only at the office, turn the manual proxy off for this network and say so in the ticket so you can put it back.
3. Open a plain page that is willing to be redirected. Windows' own check is `http://www.msftconnecttest.com/connecttest.txt`. On an open network the body is the text `Microsoft Connect Test`. On a captive portal you get a redirect or a different page instead. Typing that address into a browser is a reasonable way to provoke the sign-in page.
4. Complete the portal. Close the window. Try an ordinary `https://` site that is not your VPN.

If the sign-in window never appears, forget the SSID and join it again so Windows repeats the captive check. See [Wi-Fi](wifi.md).

### Clock and DNS

Set the time automatically. If the portal certificate is untrusted and the name on the certificate does not match the network the user thinks they joined, do not click through it. Leave the network and use a phone hotspot you trust, or ask the venue. Clicking through a bad certificate on a portal is how passwords get collected.

If the portal completed and one site still shows the old "sign in" error, flush DNS once. See [DNS flush and name resolution](dns-flush.md).

### Then the VPN

Connect the VPN only after a normal site loads. If the VPN connects and the internet dies, you are in the full-tunnel case in [VPN](vpn.md). Disconnect, and escalate if the user must have both the portal network and the VPN.

Some guest networks block VPN protocols entirely. The evidence is: the portal is done, public HTTPS works, and the VPN times out. That is a property of the guest network. A hotspot or another network is the workaround. Do not promise you can punch the VPN through it.

## Verify the fix

- With the VPN still off, one normal HTTPS site loads and does not bounce back to the portal.
- If the user needs the VPN, it connects after that, and one internal resource opens.
- You did not save a work password into the guest portal.

## Escalation criteria

- The SSID is supposed to be the corporate network and a portal you do not recognize is intercepting it.
- The portal completes and the PC still has an APIPA address or no gateway. Then this is not only a portal. Use [no internet](no-internet.md).
- Every company laptop at a conference fails the VPN after a successful portal. Escalate one incident to remote access with the venue name and the VPN error, instead of rebuilding each PC.
- The user must put a corporate username into a third-party portal. That is a security decision. Do not invent an exception.

## What to tell the customer

"This Wi-Fi connects, then it wants a sign-in page before it will pass traffic. I am going to turn the VPN off, open that page, and only then start the VPN. Do not enter your work password into a hotel page."

## Related articles

- [Wi-Fi](wifi.md)
- [VPN](vpn.md)
- [No internet](no-internet.md)
- [DNS flush and name resolution](dns-flush.md)

## References

- [Windows network connectivity status indicator](https://learn.microsoft.com/en-us/windows-server/networking/ncsi/ncsi-frequently-asked-questions)

# Mac network

| Field | Detail |
| --- | --- |
| Article ID | HD-MAC-002 |
| Product | macOS Wi-Fi and DNS |
| Tier | 1 |
| Last reviewed | 2026-11-28 |

## Summary

Use the same layers as [no internet](../networking/no-internet.md): link, address, gateway, a public site, then a name. The commands and menus are the macOS ones. A DNS flush is the step you take after an address works and a name does not.

## Symptoms

- The Wi-Fi menu shows connected and Safari does not load pages.
- Only this Mac fails. Phones on the same network work.
- A name resolves to an old address after a cutover.
- The Mac works in the office and not on guest Wi-Fi, or it is stuck on a sign-in page. See [captive portal](../networking/captive-portal.md) for the idea. The portal still has to be completed in Safari with any VPN off.

## Likely causes

- Wrong network, weak signal, or a saved network with an old passphrase.
- A manual DNS server or a manual proxy left over from a test.
- A VPN client that is connected and taking all traffic.
- Stale DNS cache. Less often, a wrong entry in `/etc/hosts`.

## Gather first

Hold **Option** and click the Wi-Fi icon in the menu bar. macOS shows the SSID, channel, signal, and the IP address if it has one. A `169.254` address means DHCP did not answer, same as Windows.

**System Settings > Network > Wi-Fi > Details** (wording varies slightly by release) shows IP, router, and DNS.

Ask whether other devices at the same desk work. If they do not, stop reconfiguring the Mac.

## Resolution

### Forget and rejoin

In Wi-Fi settings, forget the network, then join it again and enter the current passphrase. Do this when the password changed or the Mac insists it is connected and has no route. Do not forget the corporate network until the user can reach someone who knows the passphrase or the certificate method. Certificate-based Wi-Fi that fails on a Mac with the clock wrong is the same fault as on Windows: set date and time to automatic.

### Address and path

In Terminal, which is under Applications > Utilities:

```bash
networksetup -listallnetworkservices
ipconfig getifaddr en0
route -n get default
```

`en0` is often Wi-Fi on a MacBook and not always. If `getifaddr` prints nothing, try the service that `listallnetworkservices` marks as Wi-Fi, or read the address from the Option-click menu instead of guessing interfaces. `route -n get default` shows the gateway.

Open one site by name in Safari. If you need a name-versus-address split, `ping` may be blocked, so a failed ping is not proof. `nc -vz 1.1.1.1 443` tests a TCP connection to port 443 on a public resolver and is a fair "can we leave the network" check. Some networks block that host. Also try the site the user actually needs.

### DNS

If an IP path works and names fail, or a name is stale:

```bash
sudo dscacheutil -flushcache; sudo killall -HUP mDNSResponder
```

This is the flush for current macOS, including Sonoma and Sequoia. It prints nothing on success. `sudo` asks for the Mac account password and hides the typing.

Then look up the name:

```bash
dig +short example.com
```

Replace `example.com` with the failing name. If `dig` is wrong on this Mac and right on a phone that uses the same Wi-Fi, compare DNS servers in the Wi-Fi details. A manual DNS server of `8.8.8.8` or `1.1.1.1` that your organization did not ask for can bypass filtering and also break internal names. Put DNS back to DHCP (automatic) unless a written standard says otherwise.

Check `/etc/hosts` only when one name is wrong and DNS servers look normal. Leave localhost lines. Unexpected names are a security escalation, the same as on Windows.

### Proxy and VPN

**System Settings > Network > Wi-Fi > Details > Proxies.** If a proxy is set and this network should not use one, record the values and clear them. If a VPN menu item shows connected, disconnect it and retest once. Then decide whether the VPN is required for the actual application, using the same judgment as [VPN](../networking/vpn.md).

## Verify the fix

- The user opens the site or app they named.
- Option-click on Wi-Fi shows the right SSID and an address that is not `169.254`.
- You can say whether the fix was the passphrase, DNS, a proxy, or the VPN.

## Escalation criteria

- Every device on the SSID fails. The access point or the uplink is the ticket.
- The Mac has no address after a forget-and-rejoin and other devices get an address. The Mac's Wi-Fi hardware or its configuration profile is next. If an MDM profile sets Wi-Fi, do not delete profiles to test. Escalate to whoever manages them.
- Internal names fail only on VPN and the flush did not change the answer. Send the DNS servers the VPN pushed.
- You are about to change a certificate trust setting. Stop. A prompt to trust a new root is a security call.

## What to tell the customer

"I am checking the Wi-Fi name and the address first. If the address looks fine and one website is stuck on an old copy, I will clear the Mac's DNS cache. That step prints nothing when it works. If every device is down, I will escalate the network instead of resetting this Mac."

## Related articles

- [Mac basics](mac-basics.md)
- [No internet](../networking/no-internet.md)
- [DNS flush and name resolution](../networking/dns-flush.md)
- [Captive portal](../networking/captive-portal.md)
- [Wi-Fi](../networking/wifi.md)

## References

- [Change Wi-Fi settings on Mac](https://support.apple.com/guide/mac-help/wi-fi-settings-on-mac-mh11935/mac)

# No internet

| Field | Detail |
| --- | --- |
| Article ID | HD-NET-001 |
| Product | Windows 10 and Windows 11 network stack |
| Tier | 1 for one PC. Network team when a site or VLAN is down |
| Last reviewed | 2026-11-28 |

## Summary

Find the first layer that fails: link, IP address, default gateway, a public IP, a name, or a proxy. Fix that layer. Flushing DNS on a PC that has no IP address does nothing useful.

## Symptoms

- The browser says you are not connected, or pages time out.
- A yellow mark on the network icon, or "No internet" while Wi-Fi still shows connected.
- One application cannot reach its server and the browser works, or the reverse.
- The user can reach internal sites and not the public web, or the reverse.

## Likely causes

- Wi-Fi associated to the wrong network, a captive portal, or a dead access point. See [Wi-Fi](wifi.md) and [captive portal](captive-portal.md).
- Ethernet unplugged, a bad dock NIC, or a disabled adapter.
- An APIPA address (`169.254.x.x`), which means DHCP did not answer.
- A VPN that is half connected and has taken the default route. See [VPN](vpn.md).
- DNS is failing while IP connectivity is fine. See [DNS flush and name resolution](dns-flush.md).
- A proxy is set and the proxy is unreachable.

## Gather first

- One user, one floor, or the whole site. Ask one coworker before you rebuild a TCP/IP stack.
- Wired or wireless, and whether a dock is in the path. A laptop that works off the dock and fails on it is a dock issue. See [docking stations and displays](../hardware/docking-and-displays.md).
- Whether a VPN client is connected.
- The exact application they need. "Internet" sometimes means one line-of-business system. Ask for the name of the site or app.

## Resolution

### Link and address

Confirm the adapter is enabled and has a media state of connected.

```powershell
Get-NetAdapter | Select-Object Name, Status, MacAddress, LinkSpeed
Get-NetIPConfiguration | Select-Object InterfaceAlias, IPv4Address, IPv4DefaultGateway, DNSServer
```

Read the IPv4 address:

- `169.254.x.x` means no DHCP lease. Try `ipconfig /renew` after you know a cable or a known-good SSID is connected. If renew fails and other people on the same jack or SSID are fine, the NIC or that port is suspect. If everyone is `169.254`, escalate to the network team. Do not keep renewing.
- An address in the range your site normally uses, plus a gateway, means you can test routing.
- No gateway means you will not leave the local subnet even if the address looks valid.

```cmd
ipconfig /all
ipconfig /renew
```

Release (`ipconfig /release`) drops the address. Do not release on a machine you are managing remotely. You will disconnect yourself.

### Gateway, then a public IP, then a name

```powershell
Test-NetConnection -ComputerName 1.1.1.1
Test-NetConnection -ComputerName 1.1.1.1 -Port 443
Resolve-DnsName outlook.office365.com
```

`1.1.1.1` is a public DNS resolver operated by Cloudflare. `8.8.8.8` (Google) is an alternate. Some networks block both. A failure to those addresses is not, by itself, a failure of the user's real application. Test the gateway first (its address is in `Get-NetIPConfiguration`), then port 443 to a host the user actually needs.

ICMP ping is often blocked. `Test-NetConnection` without `-Port` uses ping and can fail on a network that is otherwise fine. The `-Port 443` test is the more honest "can we open a session" check.

Interpret the split:

| Result | Where to go next |
| --- | --- |
| No link, or APIPA | Cable, Wi-Fi, DHCP, or the local switch. Do not flush DNS yet |
| Gateway fails for one PC only | NIC, dock, VLAN on that port, or a static address that is wrong |
| Gateway works, public IP fails, other users are fine | This PC's route or VPN. Other users failing too is the network team |
| Public IP works, names fail | [DNS](dns-flush.md) |
| Names work in `Resolve-DnsName` and the browser still fails | Proxy, captive portal, or that one application |

### Proxy

Windows can have a user proxy and a WinHTTP proxy. Both matter. Some management agents set only WinHTTP.

```cmd
netsh winhttp show proxy
```

Also look at **Settings > Network & internet > Proxy**. If a manual proxy is set and your organization does not use one, record what it was, set it back to none, and retest. If a proxy is required, do not clear it. A proxy that points at `127.0.0.1` on a PC that does not run an approved local proxy is suspicious. Note it and consider [suspected malware first response](../security/suspected-malware-first-response.md) before you "just turn it off" and walk away. Turning it off may restore browsing and hide the thing that set it. Escalate if you did not set it and the user did not either.

### Reset the stack only after the tests

`netsh winsock reset` and `netsh int ip reset` are real repair commands. They need a restart, and they are the wrong tool for a bad password on Wi-Fi or an unplugged cable. Use them when the adapter looks configured, other PCs work, and name and route tests still make no sense after a reboot. Record that you used them.

Do not run them as a scripted first step on every "no internet" ticket.

## Verify the fix

- The user opens the site or application they named at the start, not only a generic search page.
- You can say which layer was broken.
- If a VPN should be up for that application, retest with the VPN in the state they will use for the rest of the day.

## Escalation criteria

- More than one user on the same jack, SSID, or site fails the same layer.
- DHCP renew fails for everyone, or the gateway is down.
- A required corporate proxy is down.
- The route table or a filter driver looks altered and the user did not install a VPN you recognize.
- Wired works and the dock's NIC does not, and a cable swap did not help. Hardware replacement or a dock firmware pass goes to the device owner.

Include adapter status, the IPv4 address and gateway, whether `169.254` was present, the result of the port 443 test, and whether a VPN or proxy was set.

## What to tell the customer

"I am checking the connection in order: cable or Wi-Fi, an IP address, the gateway, then a website. A reboot is useful after we know which step fails. I will not reset the whole network stack before those checks."

## Related articles

- [Wi-Fi](wifi.md)
- [DNS flush and name resolution](dns-flush.md)
- [VPN](vpn.md)
- [Captive portal](captive-portal.md)
- [Docking stations and displays](../hardware/docking-and-displays.md)

## References

- [ipconfig](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/ipconfig)
- [Test-NetConnection](https://learn.microsoft.com/en-us/powershell/module/nettcpip/test-netconnection)
- [Resolve-DnsName](https://learn.microsoft.com/en-us/powershell/module/dnsclient/resolve-dnsname)

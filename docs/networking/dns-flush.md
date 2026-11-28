# DNS flush and name resolution

| Field | Detail |
| --- | --- |
| Article ID | HD-NET-004 |
| Product | Windows DNS client, macOS mDNSResponder |
| Tier | 1 |
| Last reviewed | 2026-11-28 |

## Summary

Flush the DNS cache when a name resolves to an old address, or when names fail and IP connectivity still works. Flushing DNS does not repair a disconnected adapter, a bad gateway, or a down application server. Confirm the split before you clear anything.

## Symptoms

- A site loads on another device and not on this one, or it loads the old server after a change.
- `ping 1.1.1.1` or a port test to an IP works, and the same test by name fails.
- `nslookup` returns a different address than the browser.
- After a VPN connect or disconnect, internal names or public names stick to the previous DNS servers.

## Likely causes

- A stale resolver cache on the PC.
- The PC is using the wrong DNS server (home router, VPN, or a static address someone typed).
- A hosts-file override in `C:\Windows\System32\drivers\etc\hosts`.
- The browser has its own cache. Chrome keeps one that an OS flush does not clear.
- The name is wrong, or the server's DNS record is wrong. Flushing the client will not fix an authoritative record. You will get the same answer again, faster.

## Gather first

Prove IP connectivity using [no internet](no-internet.md). Then compare a name with an address.

```powershell
Get-NetIPConfiguration | Select-Object InterfaceAlias, DNSServer
Resolve-DnsName "outlook.office365.com"
Clear-DnsClientCache
Resolve-DnsName "outlook.office365.com"
```

Run `Resolve-DnsName` before and after the clear so you can see whether the answer changed. Replace the name with the one that is failing. `Clear-DnsClientCache` is the PowerShell form of the flush. It needs a local admin on some builds only when the execution policy or the session is restricted. The classic command is:

```cmd
ipconfig /flushdns
ipconfig /displaydns
```

`ipconfig /displaydns` prints the cache. It can be long. Use it when you are looking for one name, or skip it and use `Resolve-DnsName`.

`ipconfig /registerdns` asks the PC to re-register its own name with the DNS server it is configured to use. It is for "others cannot find this PC by name," not for "this PC cannot browse." Do not registerdns as a substitute for a flush.

## Resolution

### Windows

1. Note the DNS servers on the adapter that is actually in use. A VPN adapter and a Wi-Fi adapter can list different servers. The one with the default route is the one that matters for most lookups.
2. Flush with `ipconfig /flushdns` or `Clear-DnsClientCache`.
3. Resolve the failing name again. If the answer is now correct, have the user retry the application once.
4. If the answer is still wrong, check the hosts file. A line that maps a name to an IP overrides DNS. Open `C:\Windows\System32\drivers\etc\hosts` in Notepad as administrator. Default contents are comments and possibly a localhost line. If you find a product name you did not put there, copy the line into the ticket, comment it only if you know it is leftover from a project, and ask why it was added. Unexpected hosts entries are a security escalation, not a cosmetic edit. See [suspected malware first response](../security/suspected-malware-first-response.md).
5. If every PC gets the same wrong address, stop flushing clients. The DNS zone or a proxy is wrong. Escalate with the name, the address you received, and the DNS server IP.

`nslookup` queries a DNS server more directly and can ignore the hosts file. If `nslookup` is right and the browser is wrong, think hosts file or browser cache, not the server.

### Browser cache

For Chrome or Edge (Chromium), the internal page `chrome://net-internals/#dns` or `edge://net-internals/#dns` has a clear-host-cache button. Use it when the OS resolve is already correct and that browser is still wrong. Firefox has its own DNS-over-HTTPS setting, which can ignore the corporate DNS servers. If a managed PC should use corporate DNS, do not turn on a public DNS-over-HTTPS provider to finish one ticket. Escalate the browser policy instead.

### macOS

On current macOS (Big Sur and later, including Sonoma and Sequoia), flush from Terminal:

```bash
sudo dscacheutil -flushcache; sudo killall -HUP mDNSResponder
```

The command prints nothing when it succeeds. A new prompt and no error is the success message. `sudo` asks for the Mac password and does not echo keystrokes. See [Mac network](../mac/mac-network.md).

### What a flush will not do

- It will not create a DHCP address.
- It will not fix an application that is hard-coded to an old IP.
- It will not make an offline file server boot.
- `ipconfig /flushdns` on Windows does not flush a Mac, a phone, or the DNS server.

## Verify the fix

- `Resolve-DnsName` (or `dscacheutil` / `dig` on a Mac) returns the address your documentation or a known-good PC returns.
- The user's application opens that name once after the flush.
- You wrote down the DNS server that gave the answer, especially if you are escalating a bad zone.

## Escalation criteria

- All clients receive the same wrong answer from the same DNS server.
- The VPN connects and internal DNS servers are missing on the adapter.
- The hosts file contains entries nobody can explain.
- A name inside your organization does not exist in DNS and the user says it used to. That is a DNS record or a decommission, not a flush.
- You would need to change the DNS servers on the adapter away from what DHCP or the VPN handed out. That is a design change. Escalate.

## What to tell the customer

"The PC still has a path to the network. It is remembering an old address for this name, or it is asking the wrong directory. I will clear the local list and look the name up again. If the directory itself has the wrong address, clearing it on this PC will not help and I will escalate."

## Related articles

- [No internet](no-internet.md)
- [VPN](vpn.md)
- [Wi-Fi](wifi.md)
- [Mac network](../mac/mac-network.md)

## References

- [ipconfig](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/ipconfig)
- [Clear-DnsClientCache](https://learn.microsoft.com/en-us/powershell/module/dnsclient/clear-dnsclientcache)
- [Resolve-DnsName](https://learn.microsoft.com/en-us/powershell/module/dnsclient/resolve-dnsname)

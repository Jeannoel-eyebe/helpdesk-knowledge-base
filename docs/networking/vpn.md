# VPN

| Field | Detail |
| --- | --- |
| Article ID | HD-NET-003 |
| Product | Windows built-in VPN and typical third-party VPN clients |
| Tier | 1 for the client. The remote-access owner for concentrator and certificate faults |
| Last reviewed | 2026-11-28 |

## Summary

Prove the PC has ordinary internet before you troubleshoot the tunnel. Then record the client name, the exact error, and whether internal DNS works after connect. Do not collect the user's password, and do not disable the firewall to "let the VPN through."

## Symptoms

- The client says it cannot connect, the password is wrong, or the connection timed out.
- The client says Connected, and internal sites still fail.
- Public websites fail only while the VPN is connected.
- The VPN connected yesterday and fails today from a hotel or guest network.

## Likely causes

- No underlying internet, or a [captive portal](captive-portal.md) that has not been completed. Many VPN clients cannot finish a portal handshake.
- The account password changed and the client stored the old one. That can lock the account. See [account lockout](../accounts-access/account-lockout.md).
- The PC clock is skewed. Some VPN authentication, and later Kerberos to internal servers, fails when the clock is off by more than about five minutes.
- A virtual adapter is stuck and needs one reboot.
- Split tunnel versus full tunnel. In a full tunnel, all traffic goes to the concentrator. If that path is impaired, the internet looks down only while "Connected" is true. In a split tunnel, internal names can fail because DNS servers for the internal domain were not applied, while public sites still work.
- An expired user or machine certificate. The client usually says so. Replacing a machine certificate is often tier 2.

Vendor clients (Cisco AnyConnect, GlobalProtect, FortiClient, Windows built-in, and others) do not share one menu. Use the error text from the client in front of you. This article does not try to replace that vendor's admin guide.

## Gather first

- Client product name and whether it shows Connected.
- Can the user open a public site with the VPN disconnected?
- The exact error, in the client's words.
- Whether anyone else on the same remote network can connect.
- Whether they changed their password recently.

## Resolution

### Internet first

Disconnect the VPN. Open one public site. If that fails, stop and use [no internet](no-internet.md) or [captive portal](captive-portal.md). A VPN will not create a path where there is no path.

Complete any guest-network sign-in page, then try the VPN again.

### Clock and password

Set date and time to automatic. If the client stores a password, clear that entry and type the current password once. If the account locks, stop. Unlock only after the client will no longer retry the old secret.

### One clean reconnect

Disconnect, quit the VPN client from the tray so it is not still running, and connect once. If the virtual adapter is missing or stuck, reboot the PC once with the client set not to connect in the middle of shutdown, then try a single connect. Do not loop connect attempts. Some gateways rate-limit the account.

For a Windows built-in VPN you can see the profile with:

```powershell
Get-VpnConnection | Select-Object Name, ServerAddress, ConnectionStatus, AuthenticationMethod
```

`rasdial` can start a classic dial-up style or Windows VPN connection by name. Only use it when the connection name is a Windows VPN profile the user already has. Do not invent a server address.

```cmd
rasdial "Work VPN"
```

Third-party clients ignore `rasdial`. Do not fight a vendor client with random `rasdial` names.

### Connected, but the user cannot work

Decide which failure you have:

- Internal name does not resolve. `Resolve-DnsName` against an internal host fails, and a public name succeeds. That is DNS on the tunnel, not "the VPN is down." See [DNS flush and name resolution](dns-flush.md). Note the DNS servers on the VPN adapter from `Get-NetIPConfiguration`. Escalating with those addresses is more useful than another reconnect.
- Internal name resolves and the port still fails. The application server or a rule on the tunnel is the suspect. Escalate with the name, the port, and a `Test-NetConnection` result.
- Nothing works, including public sites, only while connected. Disconnect. If public sites return, the tunnel is taking the default route and the concentrator path is bad, or a proxy is applied only on connect. Escalate to the remote-access owner. Do not delete the VPN profile as the first fix if other users on that concentrator are fine.

### Certificates and tokens

If the client says the certificate is invalid or expired, confirm the PC clock, then escalate with the certificate's subject and expiry as shown in the client. Do not export a private key to email. Do not click through a thumbprint mismatch to finish the call.

## Verify the fix

- With the VPN in the state the user needs for work, they open one internal resource they named.
- If public access is supposed to remain, open one public site while connected and confirm it matches your site's split-tunnel design. You learn that design from your network team, not from this page.
- The account is not locked after the test.

## Escalation criteria

- Ordinary internet works, the password is current, the clock is right, and the client still fails. Send the product name, version, exact error, and public-versus-guest network type. Do not send the password.
- The client connects for some users and not others with the same error. That is the concentrator or the account, not a lineup of reboots.
- A certificate or MFA prompt inside the VPN client fails after a normal [MFA enrollment](../accounts-access/mfa-enrollment.md) check.
- Internal DNS servers on the adapter are blank or unexpected.
- The user needs a new VPN profile or a new gateway address. Deploy that through the tool your organization uses. Do not hand-build a profile from memory on one laptop and call it the standard.

## What to tell the customer

"The VPN needs a normal internet connection first, so I will test a website with the VPN off. Then we will connect once. If it says you are connected and the internal site still fails, I will write down the error and the DNS result for the remote-access team."

## Related articles

- [No internet](no-internet.md)
- [Captive portal](captive-portal.md)
- [DNS flush and name resolution](dns-flush.md)
- [Account lockout](../accounts-access/account-lockout.md)
- [Mapped drives](../windows/mapped-drives.md)

## References

- [Get-VpnConnection](https://learn.microsoft.com/en-us/powershell/module/vpnclient/get-vpnconnection)
- [rasdial](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2012-r2-and-2012/ff859533%28v=ws.11%29)
- [Test-NetConnection](https://learn.microsoft.com/en-us/powershell/module/nettcpip/test-netconnection)

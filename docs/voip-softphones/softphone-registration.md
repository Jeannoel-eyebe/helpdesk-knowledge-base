# Softphone registration and call failures

| Field | Detail |
| --- | --- |
| Article ID | HD-VOIP-003 |
| Product | SIP and proprietary desktop softphones |
| Tier | 1 to capture status and one retest. Voice team for server-side rejects |
| Last reviewed | 2026-11-28 |

## Summary

Registration means the client has authenticated to the call server and can be invited to calls. A client that is not registered will not behave better because you changed the ringtone. Record the status and any SIP response the client shows. Do not guess a server address and do not share the user's password with the voice team in the ticket.

## Symptoms

- The status is something other than Registered (or the healthy word for that client): Registering, Failed, Unauthorized, No service.
- Calls fail immediately with a busy tone, a fast busy, or an on-screen error, and the client looks signed in.
- The client was fine in the office and will not register on VPN or from home.
- One user fails and the rest of the hunt group is fine, or the whole group fails.

## Likely causes

- Wrong account, expired password, or MFA the client cannot prompt for.
- No network path to the call server. VPN down, captive portal unfinished, or DNS for the server name is wrong.
- The extension was disabled, moved, or never built.
- A second client is registered with the same extension and the server is rejecting or stealing the registration. The user signed in at home and on the office PC.
- The server is rate-limiting or returning a SIP error. Typical meanings, when the client actually displays a SIP code: **401** or **407** the server challenged authentication, **403** the server refused the credentials or the account, **408** the request timed out, **503** the server was unavailable. A code is a clue to send upstairs. It is not a license to reconfigure the PBX.

Some clients never show a SIP code. Record the sentence they do show.

## Gather first

- Client name and version, extension, and the status word.
- Office, VPN, or home with no VPN.
- Whether a coworker using the same server can place a call right now.
- Whether the user changed their password today. See [account lockout](../accounts-access/account-lockout.md) if you might be about to lock them with retries.

## Resolution

### Network path before password roulette

Confirm ordinary internet using [no internet](../networking/no-internet.md). Finish any [captive portal](../networking/captive-portal.md). Connect the VPN if this client requires it, and confirm the VPN itself is healthy using [VPN](../networking/vpn.md).

Resolve the call server by the name already configured in the client. Do not type a new server name because a forum listed one.

```powershell
Resolve-DnsName "pbx.contoso.com"
Test-NetConnection -ComputerName "pbx.contoso.com" -Port 443
```

Use the hostname from the client, not the example. The port may be 443, 5061, or something the vendor uses. Test the port your voice team documents. If you do not know the port, do not scan a range of ports from the user's PC. Escalate with "DNS name in the client" and the result of a single documented port, or with no port test at all if you were not given one.

If the name does not resolve on VPN and does resolve in the office, that is DNS on the tunnel. See [DNS flush and name resolution](../networking/dns-flush.md).

### One clean sign-in

Sign out of other devices that might hold the same extension. Ask the user about a home PC or a phone app. Then sign out of this client, quit it, and sign in once.

If the password was just changed, clear the client's saved password and type the new one once. Stop after one authentication failure and check lockout. A softphone that retries in the background will lock the account while you are still talking.

Time skew breaks some sign-ins. Set the PC clock to automatic before the second attempt.

### Calls fail although status is Registered

Registration succeeded, so authentication and the basic path worked at least once. Immediate call failure is then the dial plan, the destination, permissions (international, or a class of service), or a media problem.

- Confirm the number they dialed, including an outside-line prefix if your site uses one. You learn the prefix from the voice team, not by trying prefixes until one works.
- Try one internal extension you know answers. If internal works and external fails, say that in the escalation. It is a permission or trunk issue.
- If the call connects and then has no audio, switch to [softphone audio](softphone-audio.md).

Do not change the user's class of service, voicemail PIN, or call forwarding to close the ticket unless that action is explicitly yours. Forwarding a desk phone to a personal mobile without a request from the user is a privacy problem. If they ask for a forward, record the destination number they gave you and follow the voice team's method.

## Verify the fix

- The client shows Registered and stays there for a minute without flapping.
- One test call completes to an internal extension, and to an external number if the user is allowed to place one.
- If you only proved registration and a call still fails, the ticket stays open and the escalation says so.

## Escalation criteria

- DNS or the documented port to the call server fails for this user and succeeds for others, after VPN and DNS checks.
- The server returns 403, 408, 503, or a vendor error you cannot map to a bad password.
- Everyone is unregistered. That is an incident for the voice team, not a line of password resets.
- The user needs a new extension, a new device license, or a change to emergency calling location.
- Registration flaps every few minutes. Capture the time and stop reinstalling. Flapping is often two clients or a network path.

Include client version, extension, network location, status text, SIP code if any, and the result of the name lookup. Omit the password.

## What to tell the customer

"The softphone has to sign in to the call server before it can ring. I am checking the network path and then we will sign in once. If the server refuses the account I will send the exact error to the phone team instead of trying the password over and over."

## Related articles

- [Softphone setup](softphone-setup.md)
- [Softphone audio](softphone-audio.md)
- [VPN](../networking/vpn.md)
- [DNS flush and name resolution](../networking/dns-flush.md)
- [Account lockout](../accounts-access/account-lockout.md)

## References

- [SIP response codes overview](https://datatracker.ietf.org/doc/html/rfc3261)
- [Test-NetConnection](https://learn.microsoft.com/en-us/powershell/module/nettcpip/test-netconnection)

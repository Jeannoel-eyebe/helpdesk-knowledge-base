# Wi-Fi

| Field | Detail |
| --- | --- |
| Article ID | HD-NET-002 |
| Product | Windows WLAN AutoConfig |
| Tier | 1 for a client profile. Network team for the access point or RADIUS |
| Last reviewed | 2026-11-28 |

## Summary

Separate "not associated," "associated but no IP," and "associated and stuck on a sign-in page." Forgetting a network and joining it again fixes a bad saved password or a broken profile. It does not fix an access point that is down for the whole floor.

## Symptoms

- The SSID is missing, or the PC will not connect.
- The PC connects and immediately disconnects.
- Other devices on the same SSID work and this one does not.
- Enterprise Wi-Fi (username and certificate) prompts over and over.
- The menu shows Connected and the browser shows a sign-in page. Use [captive portal](captive-portal.md).

## Likely causes

- Airplane mode, a disabled radio, or the WLAN AutoConfig service stopped.
- Wrong passphrase, or a saved profile from a replaced access point.
- The laptop is out of range or stuck on a weak band. Ask where they are sitting before you reinstall a driver.
- Date and time are wrong, so a certificate-based network rejects the PC.
- A driver or filter after a Windows update. Roll back only to the vendor package for that model.

## Gather first

- The SSID they should be on, and whether a coworker next to them is online.
- Home, office, or guest. Guest networks with a browser prompt are captive portals.
- Whether this is a passphrase network or a work network that uses their account.

```cmd
netsh wlan show interfaces
netsh wlan show networks mode=bssid
netsh wlan show profiles
```

`show interfaces` tells you the radio state, the SSID if associated, the signal, and the receive rate. `show networks` lists what this radio can hear right now. If the office SSID is absent and a phone next to the laptop can hear it, the radio or its driver is the suspect. If the phone cannot hear it either, call the network team.

## Resolution

### Radio and service

Turn off airplane mode. Confirm the wireless adapter is enabled in **Settings > Network & internet > Advanced network settings**. The service name is `WlanSvc`:

```powershell
Get-Service WlanSvc | Select-Object Status, StartType
```

If it is stopped and the start type is Manual or Automatic, start it. If the start type is Disabled, find out what disabled it before you override a management policy.

### Forget and rejoin a passphrase network

When the profile is wrong, delete that profile and join again. Replace `Office-SSID` with the real name.

```cmd
netsh wlan delete profile name="Office-SSID"
netsh wlan connect name="Office-SSID"
```

`connect` only works if a profile still exists. After a delete, have the user pick the SSID in the Wi-Fi menu and type the current passphrase. Do not type their password into your own notes.

Deleting a profile also drops a saved username for that SSID. That is what you want when the saved secret is the problem.

### Enterprise and certificate networks

If the network uses RADIUS (the prompt is for a work username, or it uses a machine certificate):

- Set the PC clock to automatic. Certificate checks fail when the clock is far off.
- Confirm they are using the work username format your site expects.
- One failed password too many becomes an [account lockout](../accounts-access/account-lockout.md). Stop retrying and check lockout.
- Do not install a random root certificate to "make the prompt go away." A certificate warning on enterprise Wi-Fi is a reason to escalate, not to click through.

### Driver

Update or roll back the Wi-Fi driver from the laptop vendor's support page for that exact model, or from the driver Windows Update already has. Do this after the SSID test above, not before. A report you can attach to the ticket is:

```cmd
netsh wlan show wlanreport
```

Windows writes `C:\ProgramData\Microsoft\Windows\WlanReport\wlan-report-latest.html`. It is useful for tier 2. You do not need to interpret every session on the call.

## Verify the fix

- `netsh wlan show interfaces` shows the expected SSID and a signal that is not at the bottom of the scale.
- The address is not `169.254.x.x`. If it is, association worked and DHCP did not. Switch to [no internet](no-internet.md) and then the network team if other clients on that SSID also have no lease.
- The user opens the application they called about.

## Escalation criteria

- The SSID is missing for every device in the area.
- Only certificate or RADIUS clients fail, and the clock and username are correct.
- The adapter is missing from `Get-NetAdapter` after a reboot and a reseat of any USB radio.
- Association succeeds and DHCP fails for many clients.
- The user is being asked to trust a new server certificate you cannot match to the network owner's documentation.

## What to tell the customer

"I am checking whether this laptop can see the Wi-Fi name at all. If it can, we will forget the saved network and join it once with the current password. If nobody's device can see that network, the access point is the problem and I will escalate."

## Related articles

- [No internet](no-internet.md)
- [Captive portal](captive-portal.md)
- [Account lockout](../accounts-access/account-lockout.md)
- [DNS flush and name resolution](dns-flush.md)

## References

- [netsh wlan](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/netsh-wlan)

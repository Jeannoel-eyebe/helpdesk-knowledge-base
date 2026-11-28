# Printers

| Field | Detail |
| --- | --- |
| Article ID | HD-WIN-004 |
| Product | Windows print spooler, local USB printers, shared queues |
| Tier | 1 for a client queue. The print-server owner when the queue is down for many people |
| Last reviewed | 2026-11-28 |

## Summary

Decide whether the fault is the application, this PC's queue, the network path, or the printer itself. Restarting the Print Spooler on the user's PC cancels jobs on that PC. It does not fix a shared queue that is down for the whole floor, and you should not delete spool files on a print server during a tier 1 call.

## Symptoms

- A document stays in "Printing" or "Error" and nothing comes out.
- The printer shows Offline in Settings.
- Only one application fails to print. Others succeed.
- A test page from Windows fails.
- Several people using the same shared printer fail at once.

## Likely causes

- A stuck job at the head of the queue.
- The wrong printer is the default, or "Let Windows manage my default printer" switched it.
- The USB cable, the power, or a wireless printer that joined a different network.
- A shared queue the PC cannot reach because the VPN is down or the print server is offline.
- A driver mismatch after a Windows update. Prefer the driver already offered by Windows Update or the printer vendor's package for that model. Do not install a driver from an unrelated download site.

## Gather first

- Printer name as Windows shows it, and whether it is USB, a network device, or a `\\server\queue` share.
- Whether a Windows test page fails or only one app fails.
- Whether the printer's panel shows ready, a jam, or an empty tray.
- Whether anyone else can print to it right now.

## Resolution

### Separate the app from the printer

Print a one-line note from Notepad. If Notepad prints and the line-of-business app does not, the queue is fine. Change the app's selected printer and paper size. Stop there.

If Notepad does not print, continue.

### Clear a stuck client queue

Open **Settings > Bluetooth & devices > Printers & scanners**, select the printer, and open the queue. Cancel the stuck documents. If a document will not cancel, restart the spooler on the user's PC.

```powershell
Get-Service Spooler
Restart-Service Spooler
Get-Printer | Select-Object Name, DriverName, PortName, PrinterStatus
```

Restarting the service removes jobs that were spooled on this PC. Tell the user before you do it.

When the queue is still jammed after a service restart, stop the spooler and clear only this PC's spool folder, then start the service:

```cmd
net stop spooler
del /q /f %systemroot%\System32\spool\PRINTERS\*.*
net start spooler
```

That folder is the local spool. Do not run those commands against a print server unless you are the server owner and you have accepted that every job on that server will be deleted.

### Default printer

In **Printers & scanners**, turn off **Let Windows manage my default printer** when it keeps selecting the wrong device, and set the default the user actually needs. Confirm the app's print dialog matches that choice. Some apps remember their own printer and ignore the Windows default.

### USB printers

Check power and a known-good cable and port. In Device Manager, look for the printer under **Printers** or for an unknown device. If Windows does not see the hardware at all, the queue is not the problem. See [peripherals](../hardware/peripherals.md).

### Network and shared printers

From the port tab or `Get-Printer`, note the IP or the UNC path. If the path is a server share, confirm the user can open `\\server\queue` in File Explorer. A failure there is authentication, VPN, or the server, not the driver.

```powershell
Test-NetConnection -ComputerName "print-server" -Port 445
```

Replace `print-server` with the real host from the port. Port 445 is SMB for a classic shared queue. A printer that is a direct TCP/IP device is often reached on port 9100 instead. Test the port that the printer port is configured to use, not a port you hope is open.

Ping can be blocked on a healthy printer. A failed ping is not proof the printer is down. A successful Test Page from the printer's own panel, together with a failed Windows test page, points back at the PC or the queue.

If the printer is offline for everyone, stop repairing the workstation and contact the team that owns the print server or the device. Record who else is affected.

### Driver

Reinstall only after the tests above fail and Device Manager or the queue reports a driver fault. Remove the queue, reinstall from **Settings > Printers & scanners > Add device** or from the vendor package for that model, and print a Windows test page before you declare it fixed. Match x64 Windows. Do not stack a second full driver package on top of a working queue "just in case."

## Verify the fix

- A Windows test page printed, or Notepad printed, and the user printed one real document of the type they called about.
- The queue is empty of the stuck job.
- You named the printer and said whether the fix was local, the share, or the device.

## Escalation criteria

- The printer panel shows a hardware error, a jam you cannot clear, or no power.
- Everyone on a shared queue is failing.
- The spooler service will not stay started. Look in the System log for PrintService errors and escalate with that event.
- Printing works and then the spooler stops after one specific document. Quarantine that document. It can be a bad job rather than a bad printer. Do not forward a suspicious attachment to "test" it.
- Access is denied to a share the user should have. That is group membership or share permission, not a spooler restart.

## What to tell the customer

"I am going to cancel the stuck job and print a one-line test from Windows. If that test prints and your application still does not, we will fix the application's printer choice. If nobody on this printer can print, I will escalate it as the printer or the server, not your PC."

## Related articles

- [Mapped drives](mapped-drives.md)
- [Peripherals](../hardware/peripherals.md)
- [VPN](../networking/vpn.md)
- [No internet](../networking/no-internet.md)

## References

- [Get-Printer](https://learn.microsoft.com/en-us/powershell/module/printmanagement/get-printer)
- [Restart-Service](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/restart-service)

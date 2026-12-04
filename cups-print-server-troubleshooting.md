# CUPS Print Server Troubleshooting — print-server-rpi-kabaad-room

**Host:** Raspberry Pi, static IP `192.168.24.12`, FQDN `print-server-rpi-kabaad-room.lan`
**Printer:** HP LaserJet 1320 (USB-attached to the Pi, shared over the network via CUPS/IPP for clients that don't natively support it — e.g. Windows)

## Symptom

Print jobs submitted from Windows clients got accepted by CUPS (job shows up in the queue, state "pending") but never reached the printer — no motor start, no mechanism activity. Job sat in "pending" indefinitely. `/var/log/cups/error_log` was showing repeated:

```
Unable to encrypt connection: A TLS fatal alert has been received.
```

## Root cause (actual)

**The USB connection between the Pi and the printer had dropped.** CUPS correctly accepted the IPP job over the network (TLS handshake succeeded, job queued fine), but had no working path to the printer itself, so the job sat pending forever with no specific error surfaced to the user.

Confirmed via:
```bash
lpstat -p -d
```
This showed the printer in a disconnected/disabled state.

**Fix:** physically unplug and replug the USB cable between the Pi and the LaserJet. Printer reconnected, queue resumed processing immediately.

## Red herring: TLS cert sprawl

Along the way, we found and fixed a real (but unrelated) issue: CUPS was auto-generating a **separate self-signed cert per hostname/interface** it was addressed by:

- `fe80::feac:c508:cd46:4091%wlan0` (IPv6 link-local)
- `print-server-rpi-kabaad-room.lan`
- `raspberrypi`

This is default CUPS behavior and can cause TLS fatal alerts under some conditions, so it's good hygiene to fix even though it wasn't the actual cause here. The TLS alerts in the log turned out to be unrelated noise (likely another device on the LAN probing port 631) — not what was blocking this particular job.

### Fix applied — pin one server identity

Added to `/etc/cups/cupsd.conf` (right after `Listen /run/cups/cups.sock`):
```
ServerName print-server-rpi-kabaad-room.lan
ServerAlias raspberrypi
ServerAlias *
```

Then wiped the existing multi-cert sprawl and let CUPS regenerate a single clean cert:
```bash
sudo systemctl stop cups
sudo mv /etc/cups/ssl /etc/cups/ssl.bak
sudo mkdir /etc/cups/ssl
sudo chown root:lp /etc/cups/ssl
sudo chmod 700 /etc/cups/ssl
sudo systemctl start cups
```

Verified a single cert now serves connections regardless of hostname, alias, or raw IP:
```bash
curl -vk https://print-server-rpi-kabaad-room.lan:631/
curl -vk https://raspberrypi:631/
curl -vk https://192.168.24.12:631/
```
All three reused the same cert (`print-server-rpi-kabaad-room.lan.crt`) rather than spawning new ones.

**Cert validity:** 10-year self-signed cert, issued Jan 2025, expires **Jan 2035**. No renewal action needed until then. If you ever wipe `/etc/cups/ssl/` again, a fresh 10-year cert gets auto-generated on next connection.

## Diagnostic checklist for next time this happens

1. Check `/var/log/cups/error_log` for errors — but don't assume TLS lines are the real cause; confirm they correlate with the actual failing job's timestamp.
2. Check job state in the CUPS web UI (`https://print-server-rpi-kabaad-room.lan:631/jobs`) — if it's stuck "pending" with no specific error, suspect the printer connection, not the network/TLS layer.
3. **Check printer status directly:**
   ```bash
   lpstat -p -d
   ```
   Look for "disabled" or "not connected."
4. **Check USB is actually alive:**
   ```bash
   lsusb | grep -i hewlett
   ```
   If missing, the Pi has lost the USB link — reseat the cable.
5. If printer shows disabled after a dead job, re-enable and clear:
   ```bash
   sudo cupsenable HP_LaserJet_1320_series
   sudo cupsaccept HP_LaserJet_1320_series
   sudo cancel HP_LaserJet_1320_series-<job-id>
   ```
6. Only dig into TLS/cert config if `lpstat -p -d` shows the printer healthy *and* the job still won't submit from a client.

## Known deprecation note

CUPS error log also flagged:
> Printer drivers are deprecated and will stop working in a future version of CUPS.
> https://github.com/OpenPrinting/cups/issues/103

Not urgent, but worth checking `lpinfo -v` at some point to see if the HP_LaserJet_1320_series queue is on a legacy driver vs. IPP Everywhere/driverless, and migrating proactively before it's forced.

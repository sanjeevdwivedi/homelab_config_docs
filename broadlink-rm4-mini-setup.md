# Broadlink RM4 Mini — IR Remote Setup for Home Assistant

## Background

Originally tried a Seeed XIAO Smart IR Mate reflashed with ESPHome (custom YAML with
generic `send_raw`/`send_pronto`/`send_nec` actions, codes stored as HA scripts instead
of on-device). Captured codes were clean and correctly decoded (verified via NEC/Panasonic
protocol checksums), but transmit range topped out at 3-5 ft regardless of firmware
(same result on Seeed's own stock firmware), pointing to a hardware limitation — the
IR Mate drives its 3 LEDs straight off GPIO with no transistor stage, so there's no
real current behind them. $10 AliExpress unit, not worth returning.

Replaced with a Broadlink RM4 Mini (~$15-18). No transistor-circuit guesswork needed —
known-good range, native HA integration, no custom firmware.

## Hardware notes

- RM4 Mini is IR-only (no RF) — fine for this use case (Panasonic TV, Yamaha receiver,
  both IR; Roku/NVIDIA Shield are better handled via their own network integrations,
  not IR — see note at bottom).
- RM4 Pro adds 433/315MHz RF + optional temp/humidity sensor — not needed here.
- "RM Mini 3" vs "RM4 Mini" naming is inconsistent across retailers; current-production
  units sold as either name typically use the same RM4-era protocol internally. Buy
  whichever is cheaper/in-stock; don't weight the "3" vs "4" label.
- Avoid "used" listings if possible — may still be tied to a previous owner's Broadlink
  account and need a factory reset before use (hold reset ~5-10s until LED pattern changes).
- A dark/unresponsive LED on first power-up is usually a power delivery issue, not a dead
  unit — try a plain wall charger + known-good cable before writing it off. Confirmed
  working once it had a genuine 5V source.

## Provisioning onto Wi-Fi (no Broadlink account)

Skipped the official Broadlink app entirely. The "device locked to cloud-only" behavior
is something the app actively sets on a device once bound to an account — it is not a
factory-default state. Bypassing the app avoids this.

Used a manual reimplementation of `python-broadlink`'s `setup()` provisioning packet,
run from Termux on Android:

```python
python -c '
import socket
ssid, pwd, sec = "YOUR_SSID", "YOUR_PASSWORD", 3
pkt = bytearray(136)
pkt[0x26] = 0x14
pkt[68:68+len(ssid)] = ssid.encode()
pkt[100:100+len(pwd)] = pwd.encode()
pkt[132], pkt[133], pkt[134] = len(ssid), len(pwd), sec
csum = (0xbeaf + sum(pkt)) & 0xffff
pkt[0x20], pkt[0x21] = csum & 0xff, csum >> 8
s = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
s.setsockopt(socket.SOL_SOCKET, socket.SO_BROADCAST, 1)
s.sendto(pkt, ("255.255.255.255", 80))
'
```

Steps:

1. Factory reset the device (hold reset until LED blinks fast, then again until it
   blinks slow) — puts it into its own `BroadlinkProv` AP.
2. Connect the phone (running Termux) to the `BroadlinkProv` Wi-Fi network — **not**
   home Wi-Fi. The script broadcasts to `255.255.255.255`, which only reaches devices
   on the sender's own subnet.
3. Fill in the SSID/password for the target network (used the dedicated IoT SSID — see
   `/topics/home-automation.md` for VLAN migration plan) and run the script.
4. Device joins that network; its own `BroadlinkProv` AP disappears.
5. Reconnect phone to normal Wi-Fi.

Result: device joined Wi-Fi with local LAN access working immediately — no account,
no app, no lock/unlock step needed.

(Fallback if this doesn't work on a given firmware batch: add to the Broadlink app once,
find the device's settings, toggle "Lock Device" off, then never add it to the app again —
re-adding an RM4-series device re-locks it.)

## Networking

- DHCP/DNS managed by OpenWrt (dnsmasq) — device resolves locally by hostname,
  e.g. `broadlink-ir-remote-01-9b-2e.lan`, no static DHCP lease needed since dnsmasq
  ties DNS to the lease and hostname resolution has been reliable.
- Static lease only worth adding if something later references the device by raw IP
  (e.g. an IP-scoped firewall rule) rather than hostname.

## Adding to Home Assistant

- Settings → Devices & Services → should appear under **Discovered** once on the
  network; if not, **+ Add Integration** → search "Broadlink" → enter IP manually.
- Named it `Living Room Remote` → entity `remote.broadlink_ir_remote`.
- A companion `infrared.broadlink_ir_remote_ir_emitter` entity also appears (HA's newer
  generic IR entity type, exposed alongside the classic `remote` entity) — not used
  directly; the `remote.learn_command` / `remote.send_command` workflow below is
  unaffected by it.

## Learning commands

Developer Tools → Actions → `remote.learn_command`, YAML mode:

```yaml
action: remote.learn_command
target:
  entity_id: remote.broadlink_ir_remote
data:
  device: yamaha_receiver
  command: volume_up
```

Run it, then within ~20 seconds point the real remote at the unit and press the button.
A successful run (checkmark, no error) means a signal was captured — but the only real
confirmation is testing playback:

```yaml
action: remote.send_command
target:
  entity_id: remote.broadlink_ir_remote
data:
  device: yamaha_receiver
  command: volume_up
```

Repeat per button, reusing the same `device:` value to group commands logically
(`panasonic_tv`, `yamaha_receiver`, `roku`), varying `command:`.

Learned codes are stored by the integration at
`/config/.storage/broadlink_remote_<MAC_ADDRESS>_codes` (JSON) — not something normally
edited directly.

**Note:** codes captured earlier by the XIAO IR Mate (Pronto hex / NEC address-command
pairs) are **not directly reusable** with Broadlink's `remote.send_command` — Broadlink
uses its own proprietary packet encoding wrapped in base64 (`b64:...`), not Pronto or
raw ESPHome timing arrays. Re-learned each command from the physical remotes rather than
attempting a format conversion.

## Scripts created

Each learned command wrapped in a script (`scripts.yaml` or Settings → Scripts):

```yaml
yamaha_volume_up:
  alias: Yamaha Volume Up
  sequence:
    - action: remote.send_command
      target:
        entity_id: remote.broadlink_ir_remote
      data:
        device: yamaha_receiver
        command: volume_up
```

Scripts created so far:

- Panasonic Power toggle
- Roku Power toggle
- Yamaha Receiver Power toggle
- Yamaha Receiver HDMI 1
- Yamaha Receiver HDMI 4
- Yamaha Volume Up
- Yamaha Volume Down

## Dashboard

Built a sections-based Lovelace view (stock cards, no HACS) with one grid section per
device (Panasonic TV / Roku / Yamaha Receiver), each with a heading card and button
cards calling `script.turn_on` against the relevant script entity. Buttons use
`tap_action.haptic` (`medium` for power, `light` for volume, `selection` for input
switching) — haptic feedback only fires in the Companion App on a phone, not a browser.

mdi icons used as generic stand-ins for TV/remote/AV-receiver — mdi doesn't carry actual
brand logos; would need a custom icon pack (e.g. Simple Icons via HACS) for literal
Panasonic/Roku/Yamaha branding.

## Known limitations / out of scope

- **Roku**: physical IR remotes vary — basic streaming-stick remotes may be genuine IR
  (learnable); the Voice/Enhanced remotes shipped with most current Rokus are RF, not
  IR, and won't be seen by this device at all. HA's native Roku integration (local
  network, ECP protocol) is the more reliable route for navigation regardless.
- **NVIDIA Shield**: has no IR receiver at all — its remote talks to it over Bluetooth.
  Only the Shield remote's own TV-volume IR blaster is relevant here (same as the
  Panasonic codes above). Shield itself should be controlled via HA's Android TV (ADB)
  integration over the network, not IR.
- Old XIAO IR Mate is still physically present/powered but unused — could be
  repurposed for something else later.

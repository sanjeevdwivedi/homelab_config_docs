# reTerminal E1002 Photo Frame Fleet

Four Seeed Studio reTerminal E1002 color e-paper frames (Spectra-6, 800×480), each
running third-party **esp32-photoframe** firmware instead of stock SenseCraft, pulling
random landscape-only photos from a Proxmox LXC image server fed by a NAS SMB share.
Battery level is visible via a Home Assistant integration. All image serving is
independent of Home Assistant — HA is used only for battery visibility.

## Architecture

```
NAS (SMB share: TruenasMedia/photo_frame)
   │  cifs mount
   ▼
Proxmox LXC "epaper-server-lxc" (192.168.24.65)
   │  /mnt/photos/photos        ← raw SMB mount, all photos
   │  /mnt/photos-landscape     ← curated symlinks, landscape only (cron-maintained)
   │  photoframe-process --serve (systemd service, port 9000)
   ▼
4× reTerminal E1002 frames, WiFi "chamiya"
   - rotation_mode = url, image_url = http://192.168.24.65:9000/image
   - wake on cron schedule, fetch, display, deep sleep
   - battery polled by Home Assistant (local_polling, catches readings on wake)
```

Frame 1 (reference/working): `color-epaper-1`, device_id `b81f3fd08c68`, IP `192.168.24.64`.
Frames 2–4: configured identically — *(record their IPs/hostnames here once assigned)*.

---

## 1. Firmware

We intentionally **replaced stock firmware** with [esp32-photoframe](https://github.com/aitjcize/esp32-photoframe)
for its calibrated-palette dithering and deep-sleep battery management. This is not
ESPHome — it's standalone firmware with its own REST API and web UI.

### Flashing a new frame

1. Browser flasher (Chrome/Edge/Opera, no toolchain needed):
   **https://aitjcize.github.io/esp32-photoframe/#flash**
2. Board: `seeedstudio_reterminal_e1002`
3. Connect via USB-C. If not auto-detected: hold BOOT, press PWR, to force download mode.

### WiFi provisioning (pick one)

- **SD card** (fastest if you have a card handy): create `wifi.txt` on the SD card
  before boot:
  ```
  YourWiFiSSID
  YourWiFiPassword
  device-name-here
  ```
  Line 3 sets the mDNS hostname (`http://device-name-here.local`).
- **Captive portal / AP mode**: boot with no `wifi.txt` present; the device broadcasts
  its own setup AP (check its screen for the exact AP name), join from phone/laptop,
  it serves a config page to hand over real WiFi credentials.

### Confirm it's alive

```bash
curl http://<device-ip-or-name.local>/api/system-info
```

### Point it at the image server

Either via the frame's own web UI (Settings), or directly:
```bash
curl -X POST http://<frame-ip>/api/config \
  -H "Content-Type: application/json" \
  -d '{"rotation_mode": "url", "image_url": "http://192.168.24.65:9000/image"}'
```

That's the entire per-frame setup — the one server already serves random images
per-request, so any number of frames can point at the same URL with no server-side
per-device config.

---

## 2. Proxmox LXC — `epaper-server-lxc`

- **Privileged** LXC (simplifies CIFS mount capability for a personal-project scope).
- Debian/Ubuntu, Node.js + npm installed.

### AppArmor: allow CIFS mounts

Proxmox blocks CIFS mounts inside LXCs by default even when privileged. On the
**Proxmox host** (not inside the container):
```bash
pct set <vmid> --features mount=cifs
pct stop <vmid> && pct start <vmid>     # required for the feature to take effect
```

### SMB mount

```bash
apt install cifs-utils

cat > /etc/samba/photos-creds <<EOF
username=youruser
password=yourpass
EOF
chmod 600 /etc/samba/photos-creds
```

`/etc/fstab` — **use systemd automount**, not a plain static mount, so a slow-booting
NAS after a power event doesn't leave the share (and everything depending on it)
permanently failed:
```
//192.168.24.45/TruenasMedia/photo_frame /mnt/photos cifs credentials=/etc/samba/photos-creds,iocharset=utf8,vers=3.0,uid=1000,gid=1000,_netdev,x-systemd.automount,x-systemd.mount-timeout=30,noauto 0 0
```
(`uid=1000,gid=1000` matches our convention of mounting shares as UID/GID 1000 rather
than root.)

```bash
mkdir -p /mnt/photos
systemctl daemon-reload
mount -a
```

---

## 3. Landscape-only filter

`process-cli` has no orientation filter, so a cron job maintains a folder of
**symlinks** (zero extra storage) into only the landscape photos, preserving the
original subfolder structure (required — `--serve` expects album subdirectories,
not a flat file dump; a flat dump produces `Error: No images found in album directory`
and crash-loops the service).

`/usr/local/bin/filter-landscape.sh`:
```bash
#!/bin/bash
SRC=/mnt/photos/photos
DST=/mnt/photos-landscape

if ! mountpoint -q /mnt/photos; then
  echo "SRC not mounted, skipping run" | logger -t filter-landscape
  exit 1
fi

mkdir -p "$DST"
find "$DST" -xtype l -delete   # prune dangling symlinks (originals renamed/removed)

find "$SRC" -type f \( -iname '*.jpg' -o -iname '*.jpeg' -o -iname '*.png' -o -iname '*.heic' \) | while read -r f; do
  rel="${f#$SRC/}"
  link="$DST/$rel"
  mkdir -p "$(dirname "$link")"

  read -r w h o <<< "$(exiftool -T -n -ImageWidth -ImageHeight -Orientation "$f" 2>/dev/null)"
  [ -z "$w" ] && continue
  [ "$o" = "-" ] && o=1
  case "$o" in 5|6|7|8) tmp=$w; w=$h; h=$tmp ;; esac   # EXIF-rotated: dims are swapped

  [ "$w" -ge "$h" ] && ln -sfn "$f" "$link"
done
```
```bash
apt install libimage-exiftool-perl
chmod +x /usr/local/bin/filter-landscape.sh
echo "*/15 * * * * root /usr/local/bin/filter-landscape.sh" > /etc/cron.d/filter-landscape
```

**Notes:**
- `-sfn` on the final `ln` (force + no-dereference) avoids "File exists" errors on
  re-runs against dangling symlinks.
- `-xtype l` treats an unreachable mount as "every symlink is broken" — the
  `mountpoint -q` guard at the top prevents a NAS outage from wiping the whole
  landscape folder for nothing.
- Deleting symlinks from `/mnt/photos-landscape` **never deletes the originals** on
  the NAS — only the pointer.

---

## 4. Image server (`process-cli`)

```bash
git clone https://github.com/aitjcize/esp32-photoframe.git ~/esp32-photoframe
cd ~/esp32-photoframe/process-cli
npm install && npm link
which photoframe-process     # confirm actual install path for the systemd unit below
```

`/etc/systemd/system/photoframe-server.service`:
```ini
[Unit]
Description=ESP32 PhotoFrame image server
After=network-online.target mnt-photos.mount
Wants=network-online.target
Requires=mnt-photos.mount

[Service]
Type=simple
ExecStart=/usr/local/bin/photoframe-process --serve /mnt/photos-landscape --serve-port 9000
Restart=on-failure
RestartSec=5
User=root

[Install]
WantedBy=multi-user.target
```

```bash
systemctl daemon-reload
systemctl enable --now photoframe-server
systemctl status photoframe-server
```

**Important:** we deliberately do **not** use `--device-parameters --host <frame>`.
That flag requires a live, awake device to fetch palette/processing settings at
*every* service start — fatal for an all-battery fleet (frame asleep at boot = service
crash-loops). Dropping it relies on the CLI's built-in defaults, which we verified
visually produce correct output for this board. There is no supported way to cache a
fetched device profile to a local file — it's live-fetch-or-nothing.

**Default output format is `epdgz`** (gzip-compressed 4-bit-per-pixel, device-native —
`file` will correctly report it as "gzip compressed data", this is normal, not
corruption). To eyeball an image for debugging:
```bash
# temporarily, in the unit's ExecStart:
--serve-format png
# daemon-reload + restart, curl, view the png, then revert and restart again
```
**Do not leave `--serve-format png` running** — real frames only understand epdgz.

---

## 5. Rotation schedule

Default: `rotate_cron: ["0 */12 *"]` — twice daily (00:00/12:00 device-local time).
Cron format here is simplified 3-field: `minute hour day-of-week` (no day-of-month/month).
Up to 7 rules can be combined. Set via frame web UI or:
```bash
curl -X PATCH http://<frame-ip>/api/config -d '{"rotate_cron": ["0 */12 *"]}'
```
Manual refresh any time (works even while otherwise on schedule):
```bash
curl -X POST http://<frame-ip>/api/rotate
```
or the physical "Green Refresh Button" while the frame is awake.

---

## 6. Battery visibility (Home Assistant)

Install [ha-esp32-photoframe](https://github.com/aitjcize/ha-esp32-photoframe) via
HACS (custom repository, Integration type), restart HA, then **Settings → Devices &
Services → Add Integration → ESP32 PhotoFrame**, once per frame, using each frame's
IP/hostname.

**Known limitation:** this integration is `iot_class: local_polling`, *not* push.
It polls each frame's `/api/battery` on its own schedule; most polls fail silently
since frames are asleep ~99% of the time, and the sensor just shows "last known value"
whenever a poll happens to land during a wake window (roughly twice a day, matching
the rotation schedule). This is expected, not a misconfiguration — don't be alarmed by
repeated connection-timeout log lines for these devices. The `ha_url` config field on
the frame itself is unrelated to this — it's for a *different* feature (skip rotation
if an HA sensor is off), not telemetry push.

`/api/battery` requires the board's PMIC to support it (reTerminal E1002 confirmed
working).

---

## 7. Uptime Kuma monitors

Two monitors against the LXC, independent of Home Assistant:
- **HTTP(s) monitor**, status-code only (not keyword — response body is binary):
  `http://192.168.24.65:9000/image`, check interval ~15–30 min.
- **TCP monitor**: `192.168.24.65:9000` — distinguishes "app wedged" from
  "container/network down" in history.

These confirm the server is serving *something* successfully; they do **not** verify
content correctness (right folder, right orientation, decent dithering) — that still
needs an eyeball check after any config change.

---

## 8. Useful API endpoints (troubleshooting)

All against a frame's IP (device must be awake/reachable):

| Endpoint | Purpose |
|---|---|
| `GET /api/system-info` | board/version/storage info |
| `GET /api/config` | full config incl. `last_fetch_error`, `image_url`, `rotate_cron` |
| `PATCH /api/config` | update config fields (JSON body) |
| `GET /api/battery` | battery_level / voltage / charging state |
| `GET /api/current_image` | thumbnail of last successfully displayed image |
| `POST /api/rotate` | force an immediate wake + fetch + display cycle |
| `POST /api/keep_alive` | reset the auto-sleep timer (device must already be awake) |

Against the server:
```bash
curl -v http://192.168.24.65:9000/image -o /tmp/test.jpg   # should be gzip/epdgz data
journalctl -u photoframe-server -n 50 --no-pager            # real errors, not just status
```

---

## 9. Troubleshooting playbook (issues actually hit)

- **`mount error(13): Permission denied`, `AppArmor DENIED ... fstype=cifs` in `dmesg`**
  → `pct set <vmid> --features mount=cifs` on the Proxmox host, then stop/start the LXC.
- **`Error: No images found in album directory`, service crash-loops** → the served
  folder is flat; `--serve` requires album subdirectories. Rebuild the symlink tree
  preserving subfolders (see §3).
- **`ln -s` says "File exists" repeatedly on re-runs** → dangling symlinks from a prior
  outage; use `ln -sfn` and the `mountpoint -q` guard.
- **Frame shows blank screen on refresh** → check server health first
  (`systemctl status photoframe-server`, `journalctl`), then `curl` the server
  directly, then `GET /api/config` on the frame for `last_fetch_error`. Note: this
  field has **no timestamp** — a stale error from a since-fixed server problem will
  keep showing until the next real fetch attempt overwrites it. Force one with
  `POST /api/rotate` before concluding anything is still broken.
- **`ESP_ERR_HTTP_CONNECT` in `last_fetch_error`** → TCP-level failure reaching the
  server. Check the server is actually running, then suspect WiFi client isolation on
  the frame's SSID if the server is confirmed healthy and reachable from other devices.
- **systemd unit fails with `code=exited, status=203/EXEC`** → wrong path in
  `ExecStart`; `npm link` often installs outside `/usr/bin`. Confirm with
  `which photoframe-process`.
- **`identify: unrecognized option '-auto-orient'`** → that flag belongs to
  `convert`/`mogrify`, not `identify`. Use `exiftool` instead (see §3 script).
- **Curled image is "gzip compressed data" per `file`** → correct, expected (`epdgz`
  format). Not corruption. Use `--serve-format png` temporarily to actually view one.

---

## 10. Recovery checklist (rebuild from scratch)

1. Reflash frame(s) via browser flasher (§1).
2. Re-provision WiFi (§1) — SSID `chamiya`.
3. Confirm LXC `epaper-server-lxc` (192.168.24.65) is up; if rebuilding the LXC:
   `pct set --features mount=cifs` **before** first boot, then §2–§4 in order.
4. Confirm `/mnt/photos` is mounted (`mountpoint /mnt/photos`) before trusting the
   landscape filter or the server.
5. `systemctl status photoframe-server` → should be `active (running)`; if not,
   `journalctl -u photoframe-server -n 50` for the real error.
6. Set each frame's `image_url` to `http://192.168.24.65:9000/image` (§1).
7. Re-add to Home Assistant if battery visibility is wanted (§6) — optional, unrelated
   to image serving.
8. Re-add the two Uptime Kuma monitors (§7) — optional.

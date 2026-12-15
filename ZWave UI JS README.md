# Z-Wave JS UI — rpi4-dietpi

Z-Wave JS UI running in Docker on the DietPi Raspberry Pi 4 (`rpi4-dietpi`, `192.168.24.57`, static IP on `eth0`). Controls the home's Z-Wave network via a USB Z-Wave stick plugged into the Pi.

## History

- Originally run via a plain `docker run` command (no compose).
- Migrated to Docker Compose on 2026-12-15 for easier updates. The existing named volume (`zwave-config`) was reused as-is, so no data was lost in the migration — same paired devices, same network.
- Planned: migrate this whole service to a Proxmox VM/LXC later. When that happens, the thing to carry over is the `zwave-config` volume (see Backup section) and a way to pass the Z-Wave USB stick through to the new host.

## Current setup

| Item | Value |
|---|---|
| Host | `rpi4-dietpi` (DietPi on Raspberry Pi 4), static IP `192.168.24.57` |
| Image | `zwavejs/zwave-js-ui:latest` |
| Container name | `zwave-js-ui` |
| Web UI port | `8091` → http://192.168.24.57:8091 |
| Z-Wave JS server/websocket port | `3000` |
| USB device | `/dev/ttyACM0` (Z-Wave controller stick) |
| Config volume | Docker named volume `zwave-config` → `/usr/src/app/store` in container |
| Restart policy | `unless-stopped` |
| Compose file location | `/mnt/dietpi_userdata/docker-data/zwave-js-ui/docker-compose.yml` |

### `docker-compose.yml`

```yaml
services:
  zwave-js-ui:
    container_name: zwave-js-ui
    image: zwavejs/zwave-js-ui:latest
    restart: unless-stopped
    ports:
      - "3000:3000"
      - "8091:8091"
    devices:
      - /dev/ttyACM0:/dev/ttyACM0
    volumes:
      - zwave-config:/usr/src/app/store

volumes:
  zwave-config:
    external: true
```

`external: true` means compose will use the existing `zwave-config` volume rather than create a new one. This matters if you ever recreate this stack from scratch (see Disaster Recovery below) — the volume must already exist, or be restored, before `docker compose up` is run.

## Day-to-day operations

All commands run from the compose file's directory:

```bash
cd /mnt/dietpi_userdata/docker-data/zwave-js-ui
```

**Update to latest version:**
```bash
sudo docker compose pull
sudo docker compose up -d
```

**Check status / logs:**
```bash
sudo docker ps | grep zwave
sudo docker logs zwave-js-ui --tail 50
```

**Check installed version:**
```bash
sudo docker inspect zwave-js-ui --format '{{index .Config.Labels "org.opencontainers.image.version"}}'
```

**Restart without updating:**
```bash
sudo docker compose restart
```

**Stop / start:**
```bash
sudo docker compose stop
sudo docker compose start
```

## What to back up

The only thing that matters for disaster recovery is the **`zwave-config` named volume**. It contains the Z-Wave network database — all paired devices, their configuration, scenes, and the network security keys (S0/S2). Losing it means re-pairing every Z-Wave device in the house.

On-disk location of the volume's data:
```
/mnt/dietpi_userdata/docker-data/volumes/zwave-config/_data
```

### Backup command

```bash
sudo tar -czf zwave-config-backup-$(date +%Y%m%d).tar.gz \
  -C /mnt/dietpi_userdata/docker-data/volumes/zwave-config/_data .
```

Copy the resulting `.tar.gz` off the Pi (to the git repo's backup location, NAS, or wherever other homelab backups go — don't rely on this Pi's own disk as the only copy).

**Do this before:**
- Any `docker compose pull` / update (in case a new version breaks something)
- Any migration to Proxmox
- Any Pi OS reinstall or SD card swap

### Restore command (on a fresh install)

```bash
# create the empty named volume first
sudo docker volume create zwave-config

# extract the backup into it
sudo tar -xzf zwave-config-backup-YYYYMMDD.tar.gz \
  -C /mnt/dietpi_userdata/docker-data/volumes/zwave-config/_data

# then bring up the stack as normal
cd /mnt/dietpi_userdata/docker-data/zwave-js-ui
sudo docker compose up -d
```

## Recreating from scratch (disaster recovery)

1. Install Docker on the target host.
2. Restore the `zwave-config` volume from backup (see above), **or** if migrating from a live system, use `docker run --rm -v zwave-config:/from -v /path/to/new/location:/to alpine cp -a /from/. /to/` to copy the volume directly between hosts instead of going through a tar backup.
3. Confirm the Z-Wave USB stick's device path on the new host (`ls /dev/serial/by-id/` or `/dev/ttyACM*` / `/dev/ttyUSB*`) — it may differ from `/dev/ttyACM0` depending on the host. Update the `devices:` line in `docker-compose.yml` if so.
4. Copy `docker-compose.yml` to the new host.
5. `sudo docker compose up -d`
6. Check the web UI at `<new-host-ip>:8091` and confirm all devices show as connected.

## Notes for the Proxmox migration (future)

- If running as an LXC: USB passthrough needs to be configured for the Z-Wave stick's device path, since LXC device passthrough differs from a plain Docker `--device` flag on bare metal.
- If running as a VM: the stick needs full USB passthrough to the VM (or a USB-over-IP solution if the stick must stay physically near the Pi).
- Either way, copy over the `zwave-config` volume using the backup/restore steps above — this preserves all paired devices without needing to re-pair anything.

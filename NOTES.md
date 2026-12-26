# Homelab AI-admin work log

## 2026-11-13 — Baseline (read-only inspection, VM 201 = ai-admin, 192.168.100.224)
- Proxmox pve01 PVE 9.2.21; API token ai-monitor@pve!ai-admin = Audit-only (read-only). Guests: 100 lxc docker, 101 homeassistant, 200 Windows11, 201 ai-admin.
- HA 192.168.100.214, v2026.11.1. Token in .env is ADMIN-level (config_entries readable). Integrations: frigate, mqtt. Cameras: camera.front_door, camera.front_door_fluent.
- LXC 100 = 192.168.100.6. ssh lxc100-frigate -> Permission denied (setup script not yet deployed).
- Frigate :5000 reachable unauthenticated from VM 201 (HTTP 200) -> guard not installed. :8971 = 401 (auth).
- Local scripts: ~/ai-admin/deploy/lxc100-setup.sh, lxc100-port5000-guard.sh (reviewed, not yet run).

## 2026-11-13 — Session 2: user authorized root login to pve01 (password given in chat; NOT stored anywhere)
Plan: steps 1 (deploy setup + guard) and 2 (add read-only `stats` subcommand). HA user change pending user choice. Camera details pending.
- pve01 = 192.168.100.5 (no DNS name). Logged in as root via password (ssh ControlMaster socket /tmp/.pve_cm). PVE 9.2.21, kernel 7.0.14-25-pve.
- LXC 100 "docker": unprivileged, nesting=1, 8 cores/8G. USB bind /dev/bus/usb (Coral). iptables nf_tables backend; DOCKER-USER chain exists (empty).
- Frigate container "frigate" (ghcr.io/blakeblackshear/frigate:stable), network "media" (bridge, 172.19.0.9), ports 5000/8971 published 0.0.0.0.
  Config: /opt/docker/frigate/config/config.yml. Env var names present: FRIGATE_RTSP_PASSWORD. `--validate-config` supported.
- Only client on :5000 observed = HA 192.168.100.214 -> guard with HA_IP=192.168.100.214 is safe.
- Edited deploy/lxc100-setup.sh: added read-only `stats` subcommand (orig saved: notes/lxc100-setup.sh.orig-2026-11-13).
- pct snapshot 100 FAILED (bind mounts -> 'snapshot feature is not available'). Fallback: config copy /opt/docker/frigate/config/config.yml.pre-ai-admin-20261113; undo = lxc100-setup.sh --uninstall / guard uninstall.
- lxc100-setup.sh deployed OK. aiadmin user created; ssh lxc100-frigate status/stats/show-config verified; 'id' and chained cmds denied. Coral inference 7.3ms; Frigate 0.18.0-77a66e7; existing camera front_door = 192.168.100.225 (Reolink-style paths), creds are LITERAL in config (not env placeholders), MQTT broker 192.168.100.214:1883 user frigate_mqtt.
- Port guard installed (systemd frigate-port-guard.service, DOCKER-USER rule DROP !192.168.100.214 ctorigdstport 5000; ip6 drop all).
  Verified: VM201->:5000 blocked (000), :8971 still 401, HA still connected to :5000, HA frigate+mqtt config entries 'loaded', camera.front_door recording.
  Revert: pct exec 100 -- systemctl stop frigate-port-guard  (or /root/lxc100-port5000-guard.sh uninstall)
- Root session to pve01 closed; temp askpass removed. Steps 1+2 DONE.

## Open items
- Waiting on user: new camera details (make/model, IP, RTSP main/sub paths, ONVIF?, objects, zones, retention).
- Waiting on user: HA token decision (dedicated non-owner ai-admin user vs keep current admin token).
- Recommend: change pve01 root password (it was shared in chat).
- Recommend: move front_door RTSP creds + MQTT password in config.yml to {FRIGATE_*} env placeholders.
- No PVE snapshot possible for LXC 100 (bind mounts) -> use vzdump or config backups before big changes.

## 2026-11-13 — New camera probe (read-only)
- 192.168.100.50: Dahua N42BJ62, fw 2.800.0000000.16.R build 2020-04-18. Ports 80, 554, 37777 open; ONVIF answers at /onvif/device_service.
- Login admin/<user-supplied pw> verified (1 attempt, Dahua HTTP digest API). Password NOT stored.
- Main: 2560x1440 H.264 30fps 4096kbps (subtype=0). Sub: 704x480 H.264 30fps 1024kbps (subtype=1).
- RTSP path: /cam/realmonitor?channel=1&subtype=0|1
- Pending: camera name, how to inject password (env var + container recreate vs literal), objects/zones/retention.

## 2026-11-13 — Add camera "driveway" (option A: env var)
- Frigate deployed by compose: /opt/docker/frigate/docker-compose.yml (project frigate, external network media, privileged, USB + renderD128).
- Running image == local :stable tag (sha256:9678a83a...) -> recreate does NOT upgrade.
- Backup: docker-compose.yml.pre-ai-admin-20261113. Added env_file ./frigate-secrets.env (root 600) holding FRIGATE_DRIVEWAY_PASSWORD.
- First validate FAILED correctly: global review.alerts.required_zones [front_approach, front_porch] inherited by driveway. Fix: driveway review.alerts.required_zones: []. (Note: Frigate exits rc=0 in safe mode — helper's grep check is what catches it.) reset_admin_password=false confirmed.
- APPLIED 07:34:54. Backup: /var/lib/frigate-admin/backups/config.20261113T073454.pre-apply.yml (undo: ssh lxc100-frigate rollback).
- driveway: camera_fps 5.0, detection running; Coral 7.42ms. HA Frigate integration reloaded via API -> 16 driveway entities, camera.driveway recording. MQTT sensors 'off' (not unavailable) => MQTT OK.
- Retention inherited from global: alerts 7d (active_objects), detections 0d, continuous 0d. Alerts = any person (no zones yet).
- Root session closed, temp files removed.
## Open items (updated)
- Zones for driveway (need user to describe areas / or draw in Frigate UI).
- Consider: move front_door + MQTT literal creds to frigate-secrets.env placeholders.
- Consider: frigate-admin `stage` takes a full file; since show-config is redacted, edits with literal creds need root. Moving all creds to env would let aiadmin path handle everything.
- Rotate pve01 root + camera passwords (shared in chat). HA token decision still pending.
- Camera firmware 2020-04 — check for Dahua update.

## 2026-11-14 — GitHub repo smith-scot/homelab-frigate (private)
- Deploy key ~/.ssh/id_ed25519_github_homelab_frigate (repo-scoped, write). SSH alias: github-homelab-frigate.
- ~/ai-admin is the git repo. .gitignore is a WHITELIST (only NOTES.md + .gitignore tracked) so .env/secrets/ can never be committed.
- Commit identity: smith-scot <47512570+smith-scot@users.noreply.github.com>.

## 2026-11-14 — Climate (Home Assistant thermostat)
- Moved to ~/projects/homelab-homeassistant/Climate/NOTES.md (repo smith-scot/homelab-homeassistant).

## 2026-11-14 — VM 200 (Windows11) "Quicken reset" investigation (read-only, Audit token)
- No snapshots, no rollback/restore tasks ever; disk vm-200-disk-1 unchanged since qmcreate 08-02. Last shutdown Sun 11-08 16:21, start Wed 11-11 06:30 (uptime ~76h). Guest: Win11 build 26200, hostname PROX-WIN11-VM, guest agent OK.
- qmstart warning: virtio-win 0.1.285 ISO "known to cause issues" (PVE wiki).
- Backups of VM 200 exist: backup-nas vma.zst 11-08/09/10 (03:00 job), PBS pbs-backups nightly 02:00 from 11-11 (11-11..11-14). Audit token can't list storage content (needs Datastore.Audit) — confirmed via task logs.
- Conclusion so far: cause is inside Windows/Quicken, not Proxmox. Waiting on user for symptoms.
- Laptop access: user's laptop scott-HP-Laptop-17 = 192.168.100.201. Key ~/.ssh/id_ed25519_laptop_screenshots (alias laptop-screenshots), forced command ~/.local/bin/claude-screenshots on laptop: only `list` / `get <file>` in ~/Pictures/Screenshots, from= VM IP only. Verified shell is refused. Fetched copies in ~/inbox/laptop/.
- Screenshot 11-14 10:16: Quicken Classic Deluxe still installed, shows "Select your existing data file" -> Quicken lost the path to its .QDF (data likely intact). OneDrive tray icon shows crossed-out cloud (signed out/paused) -> suspect Documents redirected to OneDrive.
- Screenshot 11-14 13:18: Quicken error "Your copy of Quicken does not contain all the required files. (TAX.SCD is missing) Please reinstall Quicken." over the select-data-file screen. Install damaged; QDF data likely still fine. Fetched to ~/inbox/laptop/2026-11-14_13-18-23/.
- Quicken action items (user, on Windows): (1) don't create a new data file; (2) find + back up all *.QDF first; (3) Settings > Apps > Quicken > Modify/Repair, else reinstall from Quicken account; (4) File > Open existing .QDF. Check OneDrive sign-in/Documents redirect if the QDF isn't found.

## 2026-11-14 — OPNsense router build (PAUSED 2026-11-15, waiting on access point)
- Moved to ~/projects/homelab-opnsense (repo smith-scot/homelab-opnsense, private; deploy key ~/.ssh/id_ed25519_github_homelab_opnsense, SSH alias github-homelab-opnsense). Docs: hardware.md, plan.md, NOTES.md. BIOS photo stays in ~/inbox/laptop/20261114_182326/ (GPS EXIF, not committed).

## 2026-11-17 — Jellyfin: add BJJ library (/mnt/data/media/bjj)
- Jellyfin at 192.168.100.6:8096 ("jellyfin6", 12.2.0). No Jellyfin creds; lxc100-frigate is forced-command only.
- User chose option 3: broader SSH to LXC 100. Generated ~/.ssh/id_ed25519_lxc100_docker, SSH alias lxc100-docker (user aiadmin-docker, docker group, key from= 192.168.100.224). Waiting on user to create the account on LXC 100.
- aiadmin-docker account created by user on LXC 100; verified (uid 1001, docker group). Jellyfin = linuxserver/jellyfin container, /mnt/data/media -> /media, config /opt/docker/configs/jellyfin.
- DB backup: /opt/docker/configs/jellyfin/data/data/jellyfin.db.pre-ai-admin-20261117 (sqlite backup API). Temp API key 'ai-admin-temp' inserted (via throwaway frigate-image python container, no sqlite3 on host), used, then DELETED via API (verified 401). Token never written outside /tmp (shredded).
- ADDED library "BJJ", type homevideos, path /media/bjj, realtime monitor on. 915/915 video files indexed; full library scan was running at time of change.
- Undo: Dashboard > Libraries > BJJ > Remove (does not delete files).

## 2026-11-18 — Doorbell (front_door) notifications: diagnosis (read-only)
- User complaint: HA notification is a small thumbnail you can't zoom; only the front approach zone notifies, not the porch/door; wants this to work for package deliveries.
- Cause: the only notifier is automation 1794361963473 "Frigate - Front Approach Person Alert". It triggers only on binary_sensor.front_approach_person_occupancy and attaches image.front_door_person, which is a 270x270 crop taken from the 640x480 detect stream. Tapping it opens /lovelace.
- Zones do work: since 11-11, front_porch_person_occupancy went on 13x and front_approach 23x. The porch just never notifies.
- Sample crop: a "person" at 52% out at the street. Approach-zone alerts include far-away / low-confidence hits.
- Reolink integration has full-res entities that are disabled by default: camera.front_door_snapshots_clear, camera.front_door_clear, camera.front_door_balanced. Doorbell press = binary_sensor.front_door_visitor.
- HA has no external_url and Nabu Casa is not logged in, so notification images probably don't load when the phone is away from home.
- The stock Coral COCO model has no "package" label (Frigate+ has one).
- User choices: (1) notify on approach + porch: YES; (2) raise approach confidence: YES (see below); (3) delivery alert: SKIP; (4) remote: user has Tailscale.
- Backups: ~/ai-admin/notes/backup-2026-11-18-doorbell/ (old automation JSON, redacted Frigate config).
- Enabled camera.front_door_snapshots_clear (Reolink, 2560x1920) and reloaded the Reolink entry.
- /local returned 404 because /config/www did not exist at HA startup. check_config valid -> HA restarted 07:24 CT (back in ~50 s). /local now serves.
- Automation 1794361963473 (entity id unchanged, alias now "Frigate - Front Door Visitor Alert"): trigger MQTT frigate/reviews. Fires on camera=front_door, severity=alert, type=new, plus once more on the update where front_porch is first added (same tag, so the notification is replaced: "at the front door"). Saves a full-res snapshot to /config/www/doorbell/<ts>-<random15>.jpg. Notification image = /local/...; tap opens http://192.168.100.214/local/... (zoomable in the browser). Buttons: View clip (HA Frigate proxy clip.mp4 of first detection), Open Frigate (https://192.168.100.6:8971/review?id=...).
- New automation 1795010000001 "Doorbell - Button Pressed": binary_sensor.front_door_visitor on -> full-res snapshot + high-priority notification.
- Tested with synthetic frigate/reviews MQTT messages (id *-aitest): new + update notified OK, end ignored. A real review (1795008341.731767-7p5zqg) arrived during the test with the same payload shape. Gotcha: HA template sandbox caps range() at 100000.
- (2) NOT applied: raising the person threshold for front_door needs a Frigate config edit. The config has literal creds and show-config is redacted -> needs root. Also, the 52% "street person" image came from image.front_door_person (latest person anywhere in frame, not from the zone), so the zone alerts may already be fine. Revisit if alerts are noisy.
- Open: /config/www/doorbell has no automatic cleanup yet (~300 KB per alert). /local files are unauthenticated (LAN/tailnet only; names have 15 random digits).
- Seen in log: HA stream worker "Connection refused rtsp://192.168.100.6:8554/front_door" (Frigate restream for camera.front_door live view). Not investigated.
- Undo: re-POST the backup automation JSON to /api/config/automation/config/1794361963473; delete automation 1795010000001.
- 2026-11-18 19:07 User confirmed the new notifications work on their phone.

## 2026-11-29 — pve01 "lockup" 2026-11-28 investigation (read-only)
- User: came home 11-28 to pve01 seemingly locked up; Ctrl-Alt-Del reboot was very slow.
- Tasks: stopall 20:31 CST; VMs 200/201 stopped instantly, HA 101 took 3 min, LXC 100 "container did not stop" (6 min timeout) -> host up 20:39, startall OK.
- Node RRD: from ~09:00 CST 11-28 load climbed linearly 0.6 -> 56 by 20:30 while CPU 3%, iowait 0 = tasks stuck in D state, not real work.
- LXC 100 netin dropped 1.29 MB/s (camera streams) -> 0 at ~09:00 and stayed 0 until the reboot. HA logbook: at 09:04:13 all LAN devices (Reolink doorbell, chime) went unavailable, garage ESP32 09:05:22, HA Voice 09:05:44, weather (internet) 09:42. Z-Wave (local USB) kept working. => pve01 lost its physical uplink ~09:02-09:04 and never recovered.
- LXC 100 mounts NAS 192.168.100.39:/volume1/{data,nature} via NFSv3 `hard` -> with the link gone, everything that touched /mnt/data hung in D state (load growth, container would not stop, slow shutdown).
- pve01 NIC = Intel I219-LM (e1000e), nic0 -> vmbr0. Known e1000e "Detected Hardware Unit Hang" issue on Proxmox; usual fix = disable offloads (ethtool -K nic0 tso off gso off gro off) persisted in /etc/network/interfaces. NOT confirmed: Audit token lacks Sys.Syslog, need `journalctl -b -1` on pve01.
- Also: link to the LAN still looks like 100 Mbit (11-29 09:30 nzbget moves capped at 12.3 MB/s in/out; LAN ping from VM 201 to NAS 17-30 ms, switch 135-210 ms, gateway ~250 ms while saturated; pve01/LXC <1 ms). Same as the 11-26 observation.
- Now (11-29 09:55): all guests running; 14/16 containers up (homepage and watchtower stopped since 2 weeks ago, restart=no; watchtower stopped because of ytdlp's container dependency). Frigate OK (Coral 7.35 ms, both cameras ~5 fps). No pending apt updates. Host RAM 24.7/32 GB used; guest maxmem total 30 GB.
- CONFIRMED (user pasted `journalctl -b -1 -k`): "e1000e 0000:00:1f.6 nic0: Detected Hardware Unit Hang" every 2 s up to shutdown, plus "nfs: server 192.168.100.31 not responding" (host-side NFS = backup-nas). `ethtool nic0` = 100Mb/s Full (should be 1000).
- Fix given to user to run as root on pve01: ethtool -K nic0 tso off gso off gro off (now) + post-up line under `iface nic0` in /etc/network/interfaces (persist). Plus reseat/replace cable/port for the 100 Mb link. Undo: remove post-up line, ethtool -K nic0 tso on gso on gro on.
- ~13:01 CST user swapped pve01 cable and moved it to the GS316EPP switch. Ping from VM 201 after: gateway .254 0.8 ms (was ~250), NAS .39 ~6 ms (was 17-30), NAS .31 1.5 ms, 1.1.1.1 18 ms (was ~270), switch mgmt ~4 ms. nzbget was idle afterwards, so the 12.3 MB/s cap could not be re-tested. Pending: `ethtool nic0` speed + whether the offload fix was applied.
- 13:57 ethtool: nic0 Speed 1000Mb/s (fixed by cable/switch). Offloads tso/gso/gro still ON -> Fix 1 not applied yet; commands resent to user.
- 13:58 Fix 1 APPLIED by user: offloads tso/gso/gro off on nic0, persisted via post-up in /etc/network/interfaces (backup interfaces.bak-20261129). Undo: restore .bak + ethtool -K nic0 tso on gso on gro on. Watch for further 'Hardware Unit Hang' in journalctl -k.

## 2026-12-03 — "Power failure" outage investigation (read-only)
- User: power failure today; came home to pve01 at console login screen ("like it rebooted"), web UI + HA + Jellyfin dead; fixed by reboot.
- pve01 did NOT reboot from the power failure: node RRD (1-min) has no gap all day; no boot/startall task until the user's reboot. The console login screen is just pve01's normal display.
- 06:40 CST: pve01 netin fell from 1.3 MB/s to 0 and stayed at 0 until 21:46. Load climbed linearly 0.6 -> 65 (D-state, CPU 3%, iowait 0). Same pattern as 11-28 (NFS hard mounts hang when the link is gone).
- HA logbook: 06:40:01 Reolink doorbell/chime, 06:40:34 Shelly plug, 06:40:48 HA Voice, 06:41 garage ESP32, 06:42 patio fans -> unavailable. Z-Wave (local USB) kept working.
- The only mains loss HA recorded: T6 thermostat ac_mains_disconnected 20:59:49 -> 21:00:14 CST (~25 s), 14 h AFTER the network died. pve01 rode through it (RRD continuous) -> UPS? (ask user).
- 21:38 user reboot was graceful (stopall): LXC 100 "container did not stop" (6 min timeout, NFS hang), HA 3 min. startall 21:46, all OK.
- Theory: e1000e nic0 hang/link loss again, despite the 11-29 offload fix (or the offload fix didn't persist). Not confirmed: Audit token can't read syslog. Asked user for `journalctl -b -1 -k` + ethtool output from pve01.
- User: pve01, switch and router should all be on the UPS; battery health unknown. Fridge shows an outage indicator but no time. Power outage most likely = the 20:59:49-21:00:14 thermostat event, 14 h after the 06:40 link loss -> unrelated. Still waiting on the pve01 journal/ethtool output.
- CONFIRMED from pve01 `journalctl -b -1 -k` (user paste): NOT a "Hardware Unit Hang" (count 0). Offloads tso/gso/gro still off (11-29 fix persisted). Instead link flapping: 06:37:29 nic0 Link Down, up 1000 at 06:37:32, down 06:39:02, then from 06:39:26 it comes back only at 100 Mbps and drops again 1-30 s later, over and over (seen through 06:49, presumably until the reboot). NFS .31/.39 not responding from 06:41.
- The reboot fixed it with no cable/switch change -> NIC/PHY state on the server side (I219-LM, Dell 1028:0c77) is the main suspect; EEE (Energy Efficient Ethernet) and PoE on the switch port are the usual triggers.
- lspci: only ONE wired NIC. "nic1" in the PVE network config doesn't exist (stale entry, ethtool: no such device) -> "move to nic1" option is off the table.
- 2026-12-03 ~22:30 User approved: EEE off + watchdog. Commands GIVEN to user (to run as root on pve01), not yet confirmed applied:
  - EEE: `ethtool --set-eee nic0 eee off` + post-up line after the existing ethtool -K post-up in /etc/network/interfaces (backup interfaces.bak-20261203).
  - Watchdog: /usr/local/sbin/nic0-watchdog.sh + nic0-watchdog.service/.timer (every 1 min, from 5 min after boot). OK if any of .254 gateway / .2 switch / .39 NAS answers ping. 3 failed checks -> nic0 down/up; 6 -> reload e1000e + re-add to vmbr0 + reapply ethtool settings; repeats the reload every 10 more failures. Never reboots. Counter in /run/nic0-watchdog.fails. Log: journalctl -t nic0-watchdog.
  - Undo: systemctl disable --now nic0-watchdog.timer; rm the 3 files; daemon-reload. EEE: restore .bak-20261203, ethtool --set-eee nic0 eee on.
- 2026-12-04 ~06:35 EEE APPLIED by user: was "enabled - inactive" (switch did not advertise EEE, so EEE was probably NOT in use -> unlikely to be the cause; kept off anyway). Now "disabled"; post-up line 6 in /etc/network/interfaces, backup interfaces.bak-20261203. "Link detected: no" right after = renegotiation; at 06:36 VM 201 pings pve01, gateway .254 and NAS .39 with 0% loss. Speed after the change not yet confirmed. Watchdog (step 2) not installed yet.
- 2026-12-04 Watchdog packaged as one installer: ~/ai-admin/deploy/nic0-watchdog/install.sh (sha256 starts b910909b4f53), served temporarily from VM 201 http://192.168.100.224:8099 (python http.server, 1 h timeout) because pasting long blocks was hard for the user.
- 2026-12-04 08:14 Installer download link timed out after 1 h; pve01 never fetched it (only VM 201's own test). Watchdog NOT installed.
- 2026-12-04 17:20 WATCHDOG INSTALLED by user on pve01 via installer (download server stopped afterwards). Checks: nic0 1000Mb/s, link yes; fails counter 0; nic0-watchdog.timer active, runs every minute. Log: journalctl -t nic0-watchdog. Undo: systemctl disable --now nic0-watchdog.timer; rm /usr/local/sbin/nic0-watchdog.sh /etc/systemd/system/nic0-watchdog.{service,timer}; systemctl daemon-reload.
- Still open: switch GS316EPP - turn off PoE + Green Ethernet/EEE on pve01's port; if the link fails again, consider a USB 3 NIC. UPS: confirm battery outlets + self-test.
- 2026-12-04 User got Anthropic 'API key expiring soon' email. Tested current ANTHROPIC_API_KEY in ~/ai-admin/.env with a free models.retrieve call: 401 invalid x-api-key (req_011Chhafn4mY7teU377Toqcc) -> key already dead/expired; assistant.py cannot call Claude. Waiting on user to create a new key and put it into .env themselves.
- 2026-12-04 New Anthropic API key put into ~/ai-admin/.env by user (one ANTHROPIC_API_KEY line, no quotes/spaces). Verified with free models.retrieve('claude-sonnet-5-5'): OK. Old key: user to delete in Console.

## 2026-12-21 — Jellyfin: Fire TV fast-forward restarts some videos (diagnosis, read-only)
- Client: "Jellyfin for Android TV" 0.20.2, user "play", direct play (no transcode in logs).
- Videos that jump back to the start are fragmented MP4s (ftyp, moov, then many moof/mdat pairs, no sidx index), typical of yt-dlp/HLS downloads. Files that seek fine have one moov + one mdat.
- The player can't seek in a fragmented MP4 that has no index, so it restarts at 0. Log pattern: a second PlaybackInfo request right after starting, then a stop at a few seconds in.
- Fix (not applied): lossless remux, `ffmpeg -i in.mp4 -c copy -movflags +faststart out.mp4`. Library-wide count of fragmented files was started in the background (/tmp/count.py on LXC 100).
- Scan result: 56 of 2089 MP4s are fragmented, all in movie-section/x. No ffmpeg on the LXC 100 host; the jellyfin container has /usr/lib/jellyfin-ffmpeg/ffmpeg.
- 2026-12-21: user approved fix. Test remux OK (1 file). Batch of remaining 55 running on LXC 100: bash /tmp/remux.sh /tmp/rest.txt -> /tmp/remux.log. Originals moved to /mnt/data/media/_remux-backup-20261221 (outside all libraries). Same filenames, so Jellyfin items/watch state keep.
- Batch result: 55/55 OK, 0 failed (+1 test = 56). Backup folder 21G, 56 files.
- Recheck found 4 NEW fragmented files (downloaded 15:31-16:27 during the run). Remux of those 4: /tmp/frag2.txt -> /tmp/remux2.log.
- Root cause of the fragmented files: ytdlp container (/opt/gluetun/ytdlp, run-downloads.sh, config.txt). Some sources serve fMP4 HLS. yt-dlp's native HLS downloader joins the fragments as they are, and FixupM3u8 only fixes MPEG-TS, so fragmented MP4s land in /downloads = movie-section/x. Proposed fix (NOT applied, needs user OK): add `--downloader m3u8:ffmpeg` to config.txt.
- 4 new files: 4/4 OK, no temp files left. Total fixed 60; backups in _remux-backup-20261221 (60 files).
- User: "check the files once a day and fix as needed". Installed a daily job on LXC 100, user aiadmin-docker: crontab 05:30 runs ~/bin/fix-fragmented-mp4.sh (+ ~/lib/list_fragmented.py), log ~/fix-fragmented.log.
  - Scans movie-section/x and skips files changed in the last 2 h. Waits up to 3 h if /tmp/ytdlp-download.lock is held, and skips the day if jellyfin is down. Same remux + checks as the manual fix (length, streams, no moof).
  - Originals -> /mnt/data/media/_remux-backup/YYYYMMDD/. Dated folders are deleted after 14 days. Today's manual backup /mnt/data/media/_remux-backup-20261221 is separate and not auto-pruned.
  - Test run 18:14: found 0 to fix (correct), scan took ~3.5 min.
  - Undo: crontab -e on LXC 100 as aiadmin-docker and delete the line.

## 2026-12-26 — Laptop access: add ~/Downloads (user chose option 3)
- User asked to let the claude-screenshots forced command also list/get files in ~/Downloads (warned it may hold sensitive files; user chose it anyway). Waiting on the current script text (`cat ~/.local/bin/claude-screenshots`) to write the edited version. User installs it on the laptop.
- New script ~/ai-admin/deploy/laptop-screenshots/claude-screenshots (sha256 842b9a45...): keeps list/get for Screenshots, adds list-dl / get-dl <file> for ~/Downloads; rejects names with / or leading dot and symlinks. Tested locally with a fake HOME. Served from http://192.168.100.224:8099 for 1 h (timeout). Install on laptop: backup to claude-screenshots.bak-20261226, download, check sha256, chmod 755. Undo: restore the .bak.

# BOSS DAC — Spotify Connect endpoint (setup record)

Operator runbook for the Raspberry Pi 3 + Allo BOSS DAC headless Spotify Connect endpoint.
See `AGENTS.md` for the goal and guardrails. All remote changes below are minimal and reversible.

## Result

```
Spotify app → Pi (librespot/raspotify) → Allo BOSS DAC (card 0) → amplifier
```

- Appears in Spotify as **`BOSS DAC`** (Spotify Connect / Zeroconf discovery — no credentials stored on the Pi).
- 320 kbps, hardware volume via the DAC's `Digital` mixer control.
- Survives reboot (`raspotify.service` enabled; overlay in `config.txt`).

## Hardware / OS

- Raspberry Pi 3, Allo **BOSS DAC** (original; PCM5122, master clock) on the GPIO header, RCA → amp.
- Raspberry Pi OS Lite (64-bit), Debian 13 (trixie) based.

## Access

- Host: `bossdac.local` (mDNS) — was `192.168.2.53` on first boot (DHCP).
- User: `pi`, **SSH key-only** (operator's `~/.ssh/id_rsa`), password auth disabled.

```bash
ssh pi@bossdac.local
```

### 2026-12-26 Wi-Fi recovery

At 17:47 CET, activated the existing `bossdac-ac68u` profile with `sudo nmcli connection up bossdac-ac68u ifname wlan0`. The transient rollback job exited after SSH confirmation. No saved settings changed. To return to the AX52 Pro, run `sudo nmcli connection up preconfigured ifname wlan0`.

The Pi stayed on the AC68U throughout a two-minute test. Signal improved from −71 to −54 dBm. All 600 gateway pings (1,200-byte payload) and 240 laptop-to-Pi pings returned. A 4,915,200-byte SSH transfer passed SHA-256 verification. The laptop resolved `bossdac.local`, discovered Spotify Connect and received 24/24 successful BOSS DAC responses. Playback was not tested.

### Automatic return to the AC68U

The system timer `bossdac-wifi-return.timer` runs every minute. Only the fallback profile `preconfigured` triggers a scan. Two fresh sightings of the AC68U at most 90 seconds apart normally cause a switch in about 1–2 minutes. Playback can briefly pause during a switch. If activation fails or the gateway at `192.168.50.1` does not answer over wlan0, the script requests `preconfigured` again and suppresses further attempts for 30 minutes from the start of the attempt. State lives under `/run/bossdac-wifi-return` and resets on reboot.

To install from the repository, copy the three files with `scp scripts/bossdac-wifi-return* pi@bossdac.local:~/`. On the Pi run

```bash
sudo install -m 755 ~/bossdac-wifi-return /usr/local/sbin/
sudo install -m 644 ~/bossdac-wifi-return.{service,timer} /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now bossdac-wifi-return.timer
systemctl list-timers bossdac-wifi-return.timer
journalctl -u bossdac-wifi-return.service -n 25
```

For a deliberate stay on the AX52 Pro, disable the timer first. To remove the mechanism on the Pi, let any active switch finish before removing the files.

```bash
sudo systemctl disable --now bossdac-wifi-return.timer
while systemctl is-active --quiet bossdac-wifi-return.service || [ "$(systemctl show -p ActiveState --value bossdac-wifi-return.service)" = activating ]; do sleep 1; done
sudo systemctl clean --what=runtime bossdac-wifi-return.service
sudo rm -f /etc/systemd/system/bossdac-wifi-return.{service,timer} /usr/local/sbin/bossdac-wifi-return
sudo systemctl daemon-reload
```

## Headless provisioning note

The installed `rpi-imager` (1.7.2) cannot write headless config from the CLI, and this OS image
ignores a hand-placed `custom.toml` (it only honors an Imager-style `firstrun.sh` + `cmdline.txt`
hook). Provisioning was therefore done by writing `/boot/firmware/firstrun.sh` (driving the image's
own `/usr/lib/raspberrypi-sys-mods/imager_custom` helper) plus a `systemd.run=` hook in
`cmdline.txt`. That script set: hostname, `pi` password + bash shell + groups, SSH key-only,
Wi-Fi (`alamakosa`, country PL), keymap/timezone. It self-removed on first boot.

## Remote changes made (and how to revert)

### 1. `/boot/firmware/config.txt` — enable the DAC, disable onboard audio
- Backup: `/boot/firmware/config.txt.bak-bossdac`
- Changes:
  - `dtparam=audio=on` → commented out
  - appended `dtoverlay=allo-boss-dac-pcm512x-audio`
- Revert: `sudo cp /boot/firmware/config.txt.bak-bossdac /boot/firmware/config.txt && sudo reboot`

### 2. Raspotify installed
- Via `https://dtcooper.github.io/raspotify/install.sh` (bundles librespot v0.8.0).
- Remove: `sudo apt-get purge raspotify`

### 3. `/etc/raspotify/conf` — fenced managed block
- Backup: `/etc/raspotify/conf.bak-bossdac`
- Block delimited by `# >>> bossdac managed >>>` / `# <<< bossdac managed <<<`:
  ```
  LIBRESPOT_NAME="BOSS DAC"
  LIBRESPOT_DEVICE_TYPE="speaker"
  LIBRESPOT_BACKEND="alsa"
  LIBRESPOT_DEVICE="plughw:CARD=BossDAC"
  LIBRESPOT_BITRATE="320"
  LIBRESPOT_INITIAL_VOLUME="50"
  LIBRESPOT_MIXER="alsa"          # native librespot var (the one that takes effect)
  LIBRESPOT_MIXER_TYPE="alsa"     # raspotify-documented alias, kept for clarity
  LIBRESPOT_ALSA_MIXER_DEVICE="hw:CARD=BossDAC"
  LIBRESPOT_ALSA_MIXER_CONTROL="Digital"
  ```
- No `LIBRESPOT_USERNAME`/`LIBRESPOT_PASSWORD` → Spotify credentials are NOT stored (discovery mode).
- Revert: delete the fenced block (or restore the backup) and `sudo systemctl restart raspotify`.

## Verify / operate

```bash
aplay -l                                   # card 0: BossDAC
systemctl status raspotify                 # active (running), enabled
sudo journalctl -u raspotify -f            # live logs
amixer -c BossDAC sget Digital             # hardware volume
speaker-test -D plughw:CARD=BossDAC -c2 -twav   # test tone to the amp (stop raspotify first if busy)
```

To play: open Spotify on a device on the same LAN → speaker icon → pick **BOSS DAC**.

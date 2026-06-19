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
